# 05 · 语音采集与 ADPCM 编码

> 对应源码：`main/pet_voice.c`、`main/pet_voice.h`、`components/bsp/src/bsp_audio.c`、`components/bsp/include/bsp_audio.h`，服务端 `../asr-deploy/asr_server.py`。
> 注意：`pet_voice.h` 顶部注释仍写着“录音 3 s / 上传原始 PCM / 48KB 堆缓冲 / 补静音”，这是早期版本；**当前实现是按住 UP 说话、松开结束、上限 6 s、IMA ADPCM 4:1、原始 socket + chunked 上传、不补静音**，以 `pet_voice.c` 为准。

## 本文覆盖

- 采集链路：I2S0 全双工 + ES8311，8 kHz / 16 bit / 单声道，DMA 分块读取。
- 为什么选 8 kHz，以及 8 kHz + 4 bit 的码率/音质权衡。
- IMA ADPCM 的查表、编码公式、解码公式、预测器与 index 的更新。
- 设备端 4096 B PCM → 1024 B ADPCM 的分块编码函数 `adpcm_encode_chunk()`。
- 原始 BSD socket 上传：非阻塞 connect + select、`EAGAIN` 停滞重试、`Transfer-Encoding: chunked` 报文、为什么放弃 `esp_http_client`。
- PTT 手势：按住 UP 开始、松开 UP 置位 → 当前分块结束 → 发送 `0\r\n\r\n` → 读响应；不补静音。
- 服务端 `asr_server.py`：同时支持 chunked 与 `Content-Length`、`X-Codec: adpcm` 解码、并发许可、腾讯云一句话识别、`/health`。
- 完整时序图与故障对照。

---

## 1. 端到端流程（按时间线）

```mermaid
sequenceDiagram
    participant K as 按键 (UP)
    participant V as pet_voice 任务
    participant A as bsp_audio I2S/ES8311
    participant S as ASR 服务
    participant M as main 回调

    K->>V: 长按 UP → pet_voice_ptt_start() (kick=2)
    V->>A: bsp_audio_set_format(8000,16,1)（失败则 sleep+wake 重试一次）
    V->>S: TCP connect + POST 头(Transfer-Encoding: chunked)
    loop 每 4096B PCM（最多 6s）
        A-->>V: bsp_audio_read() 阻塞取块
        V->>V: adpcm_encode_chunk() → 1024B
        V->>S: send("400\r\n" + 1024B + "\r\n")（边录边发）
    end
    K->>V: 松开 UP → pet_voice_ptt_stop() 置 s_ptt_stop
    V->>V: 当前分块结束后立即 break（不补静音）
    V->>S: send("0\r\n\r\n") 结束 chunked 报文
    S->>S: 解码 ADPCM → PCM → 腾讯云识别
    S-->>V: HTTP 200 {"text":"..."}（读到 EOF）
    V->>M: s_cb(text)
```

关键常量（`pet_voice.c` 顶部）：

| 宏 | 值 | 含义 |
| --- | --- | --- |
| `VOICE_HZ` | 8000 | 采样率（8 kHz / 16 bit / 单声道） |
| `VOICE_PTT_MS` | 6000 | 按住说话上限 |
| `VOICE_PTT_PCM_MAX` | 96000 B | `8000*2*6000/1000`，16 bit 单声道 PCM |
| `VOICE_PCM_CHUNK` | 4096 | 每次从 I2S 读取的 PCM 字节数 |
| `VOICE_ENC_CHUNK` | 1024 | `VOICE_PCM_CHUNK/4`，压缩块大小（4:1） |
| `VOICE_TASK_STACK` | 6144 | voice 任务栈 |
| `VOICE_CONNECT_MS` | 8000 | TCP 建连上限 |
| `VOICE_IO_SEC` | 10 | 单次 send/recv 超时 |

当前实现**没有** `VOICE_ADPCM_MAX`：上传长度由实际录音决定，chunked 不预声明总长。96000 B PCM 压缩后上限 24000 B ADPCM，但只有说满 6 s 才会达到。

任务模型：`pet_voice_init()` 创建一个 `voice_task`，通过 `s_queue`（深度 2）接收 `kick`：`1` 为普通提交（仍保留，当前 `main` 只用 PTT），`2` 为按住说话（松手即结束）；`s_busy` 保证同一时刻只有一轮录音/上传。`pet_voice_ptt_stop()` 只由 `main` 的 RELEASE 事件调用，置 `volatile bool s_ptt_stop`，不做任何 I/O。

---

## 2. 采集链路：I2S + ES8311

硬件连接以 `bsp_pins.h` 为准：

| 信号 | GPIO | 方向 |
| --- | ---: | --- |
| `BSP_I2S_MCLK` | 6 | MCU → codec 主时钟 |
| `BSP_I2S_BCLK` | 5 | 位时钟 |
| `BSP_I2S_WS` | 3 | 帧同步 |
| `BSP_I2S_DOUT` | 2 | MCU → codec（播放） |
| `BSP_I2S_DIN` | 4 | codec → MCU（录音） |
| I2C SCL / SDA | 7 / 10 | ES8311 控制口（7 位地址 `0x18`，共用 I2C0） |

`bsp_audio_init()` 创建 **I2S0 全双工主模式**：`dma_desc_num = 6`、`dma_frame_num = 240`，共 1440 帧硬件缓冲（8 kHz 约 180 ms，16 kHz 约 90 ms），用于吸收任务调度抖动。`bsp_audio_read()` 内部 `esp_codec_dev_read()` 阻塞，直到请求字节数被填满（或超时/出错）。

录音前调用 `bsp_audio_set_format(VOICE_HZ, 16, 1)`。该函数的要点：

- 同格式重复调用直接复用已打开的 codec；
- 格式变化时先 `audio_delete_codec()` 再重建，因为 `esp_codec_dev_open()` 在 codec 已打开时会直接返回 OK 且**不重新配置采样率**——16 kHz 播完再录 8 kHz 会以 16k 时钟采样，音调/速度全错；
- `esp_codec_dev_set_in_gain(s_dev, 30.0f)`：麦克风 PGA 固定 30 dB；
- ES8311 配置 `no_dac_ref = true`，单声道采集走 ADC，不依赖 DAC 参考。

TTS 播报（16 kHz）结束后切回 8 kHz 录音时，`bsp_audio_set_format()` 偶发失败。`do_voice_once()` 的兜底是：

```c
if (bsp_audio_set_format(VOICE_HZ, 16, 1) != ESP_OK) {
    (void)bsp_audio_sleep();
    (void)bsp_audio_wake();                 /* 释放并重建 codec */
    if (bsp_audio_set_format(VOICE_HZ, 16, 1) != ESP_OK) { ...失败... }
}
```

`sleep()` 会关闭 codec、强制 ES8311 低功耗并停 I2S；`wake()` 再按原格式重开。这样把“16k→8k 切换偶发失败”变成可恢复的一次重试，而不是直接报“麦克风初始化失败”。

### 为什么是 8 kHz

| 维度 | 8 kHz | 16 kHz |
| --- | --- | --- |
| 奈奎斯特上限 | 4 kHz | 8 kHz |
| 人声可懂度 | 足够（电话带宽 300–3400 Hz） | 更完整 |
| PCM 码率 | 16 KB/s | 32 KB/s |
| ADPCM 码率 | 4 KB/s | 8 KB/s |
| 6 s 上限 ADPCM | 24000 B | 48000 B |
| 常见 2 s 短句 ADPCM | 约 4000 B | 约 8000 B |
| 弱网上行 | chunked 分块逐步发送，不一次性压满窗口 | 同左但数据量翻倍 |

设备端选择 8 kHz 是端到端约束：腾讯云一句话识别默认引擎就是 `8k_zh`，8 kHz 原生匹配；同时 ADPCM 4:1 后常见短句只有几 KB，配合 chunked 边录边发可在弱网单连接内完成。代价是 4 kHz 以上高频丢失，但对短句识别影响有限。

> 待确认：30 dB 是代码常量，不同外壳/麦克风开孔的实际信噪比可能不同；若要调整，应同时验证削顶与远场识别率。

---

## 3. IMA ADPCM 算法原理

IMA ADPCM（DVI4）把每个 16 bit PCM 采样压成 **4 bit**，固定 **4:1**。它不是简单丢低位，而是用**自适应步长 + 线性预测**跟踪波形：维护预测值 `pred` 与步长索引 `index`（0..88），每个采样只编码“与预测值之差”落在哪个量化区间。

步长表 `IMA_STEP[89]`（`int16_t`，约 178 B）：

```text
7, 8, 9, 10, 11, 12, 13, 14, 16, 17, 19, 21, ... , 29794, 32767
```

索引调整表 `IMA_INDEX[16]`（`int8_t`，16 B）：

```text
-1, -1, -1, -1, 2, 4, 6, 8, -1, -1, -1, -1, 2, 4, 6, 8
```

nibble 的低 3 位是幅度档位（0..7），最高位是符号。档位越大，`index` 增加越多（步长快速放大）；档位小则 `index` 减小（步长收敛），从而在安静段细化、大信号段粗化。

### 编码（设备端 `ima_encode()`）

```c
int step = IMA_STEP[*index];
int diff = sample - *pred;
uint8_t nibble = 0;
if (diff < 0) { nibble = 8; diff = -diff; }

int vpdiff = step >> 3;
if (diff >= step) { nibble |= 4; diff -= step; vpdiff += step; }
step >>= 1;
if (diff >= step) { nibble |= 2; diff -= step; vpdiff += step; }
step >>= 1;
if (diff >= step) { nibble |= 1; vpdiff += step; }

if (nibble & 8) *pred -= vpdiff; else *pred += vpdiff;
clamp(*pred, -32768, 32767);
*index += IMA_INDEX[nibble];
clamp(*index, 0, 88);
return nibble;
```

写成公式：

```text
step0 = STEP[index]
d     = sample - pred
sign  = d < 0 ? 1 : 0
d     = |d|
bit2 = (d >= step0)      ? 1 : 0 ;  d -= bit2 ? step0 : 0
step1 = step0 >> 1
bit1 = (d >= step1)      ? 1 : 0 ;  d -= bit1 ? step1 : 0
step2 = step1 >> 1
bit0 = (d >= step2)      ? 1 : 0

nibble = (sign << 3) | (bit2 << 2) | (bit1 << 1) | bit0
vpdiff = (step0 >> 3) + bit2*step0 + bit1*step1 + bit0*step2
pred  += sign ? -vpdiff : +vpdiff
index += INDEX[nibble]   （再夹到 0..88）
```

注意 `vpdiff` 用**量化后的档位**重建差分，而不是原始 `d`，保证编解码两端用同一套状态演进。

### 解码（服务端 `adpcm_decode()`）

```text
step  = STEP[index]
diff  = step >> 3
if nib & 1: diff += step >> 2
if nib & 2: diff += step >> 1
if nib & 4: diff += step
pred += (nib & 8) ? -diff : +diff
clamp(pred, -32768, 32767)
index += INDEX[nib]; clamp(index, 0, 88)
```

设备端与 Python 端使用**完全相同的表和初值**（`pred = 0`、`index = 0`），因此不需要传输任何头部状态；解码器只要按发送顺序连续处理整个字节流即可。

### 为什么适合 ESP32-C3

| 约束 | ADPCM 的表现 |
| --- | --- |
| 无 FPU、160 MHz | 整数加减/移位/查表，每采样约十余条指令 |
| 无 PSRAM、堆紧张 | 两张表约 194 B；分块缓冲 4 KB + 1 KB |
| 实时性 | 每采样固定开销，无动态分配，时延确定 |
| 传输 | 4:1，直接把弱网上行压力降到 1/4 |
| 兼容性 | IMA ADPCM 是事实标准，PC 端几十行即可解码 |

音质/码率权衡：8 kHz × 4 bit = **4 KB/s**（32 kbps）。相对 16 bit PCM 的 16 KB/s，可懂度损失可接受，但对音乐或高频辅音明显粗糙；本项目只服务短句 ASR，是合理取舍。

---

## 4. 设备端分块编码

`adpcm_encode_chunk()` 每次处理一段偶数长度 PCM：

```c
size_t pairs = (pcm_bytes / 2) / 2;   // 每字节装 2 个采样
for (p = 0; p < pairs; p++) {
    s0 = LE16(pcm + 4p);
    s1 = LE16(pcm + 4p + 2);
    n0 = ima_encode(s0, &pred, &index);
    n1 = ima_encode(s1, &pred, &index);
    out[o++] = (n1 << 4) | (n0 & 0x0F);
}
```

一个输出字节：

```text
 bit7 bit6 bit5 bit4 | bit3 bit2 bit1 bit0
 [   n1 (高 nibble) ][   n0 (低 nibble) ]
```

即**低 nibble 是先出现的采样**。服务端按 `(byte & 0x0F)` 再 `(byte >> 4) & 0x0F` 的顺序解码，与设备端严格对称。

- `pred` / `index` 在**整轮录音内连续**，跨分块不重置；否则每个分块开头会出现爆音/台阶。
- 每轮录音开始时 `pred = 0, index = 0`，服务端也从 0 开始，天然对齐。
- 96000 B 不是 4096 的整数倍：23 个整块共 94208 B，最后一块是 `96000 - 23*4096 = 1792 B`，编码后 448 B。实际时长通常远小于 6 s，松手即停；最后一块长度按真实剩余量发送。
- chunked 的块长用十六进制：1024 B 写 `400\r\n`，448 B 写 `1c0\r\n`。因此并非“每块都是 1024 B”，而是“除最后一块外都是 1024 B”。

内存收益：早期方案把整段 PCM 放堆里（48 KB），对本板（无 PSRAM、空闲堆约 130 KB）风险很高。当前只用两块静态缓冲 `s_chunk[4096]`、`s_enc[1024]`，边录、边压、边发，峰值内存恒定。

---

## 5. 原始 socket 上传（重点）

### 为什么放弃 `esp_http_client`

项目在“声明 `Content-Length` + 多次流式 `write`”的组合下复现了：第 1 块发出后 socket 卡在 connecting；`esp_http_client_fetch_headers()` 随机返回 `0x16c` / `0x290` 一类错误；以及 Poll timeout、`Connection already in progress`。这些问题在弱网/慢速细流下不稳定，因此 ASR、Chat、TTS 三条链路统一改为 **lwIP 原始 socket**。改用 chunked 之后，也不再需要预知总长度，松手时按真实字节数收尾。配网页 `/test` 的 GET 探测仍用 `esp_http_client`（小响应、一次性请求，可接受），启动时的 `asr_probe_once()` 也用它发一次 `/health`。

### 建连：非阻塞 + select

```c
fcntl(fd, F_SETFL, flags | O_NONBLOCK);
int cr = connect(fd, addr, len);
if (cr != 0 && errno == EINPROGRESS) {
    FD_SET(fd, &wf);
    select(fd+1, NULL, &wf, NULL, &tv);   // VOICE_CONNECT_MS = 8s
    getsockopt(fd, SOL_SOCKET, SO_ERROR, &soerr, &sl);
}
fcntl(fd, F_SETFL, flags);                // 恢复阻塞
setsockopt(fd, SOL_SOCKET, SO_SNDTIMEO, 10s);
setsockopt(fd, SOL_SOCKET, SO_RCVTIMEO, 10s);
```

要点：非阻塞 connect 返回 `EINPROGRESS` 是正常状态；`select` 只监听**可写**，因为 connect 成功或失败都会让 socket 可写；必须用 `SO_ERROR` 区分“可写=成功”还是“可写=失败”；建连成功后恢复阻塞并设置收发超时，避免黑洞。

### `send` 遇 `EAGAIN`：只重试，不轻易判死

```c
while (off < len) {
    n = send(fd, buf+off, len-off, 0);
    if (n < 0) {
        if (errno == EINTR) continue;
        if ((errno == EAGAIN || errno == EWOULDBLOCK) && stall < 3) {
            stall++;  continue;       // 超时但链路可能仍在走
        }
        return false;
    }
    if (n == 0) return false;
    off += n;
    stall = 0;                        // 有任何字节推进 → 重置停滞计数
}
```

`SO_SNDTIMEO=10s` 下，`send` 超时会返回 `EAGAIN`。弱网上“慢”不等于“死”：只要还能发出字节就继续；`stall` 统计**连续无进展**次数，达到 3 次才判失败，避免永久黑洞；`EINTR` 直接重试。

### HTTP 报文（chunked）

```http
POST /asr HTTP/1.1
Host: <host>:<port>
Content-Type: application/octet-stream
X-Codec: adpcm
X-Sample-Rate: 8000
X-Bits: 16
X-Channels: 1
Transfer-Encoding: chunked
Connection: close

400\r\n<1024 字节 ADPCM>\r\n
400\r\n<1024 字节 ADPCM>\r\n
...
1c0\r\n<448 字节 ADPCM>\r\n
0\r\n\r\n
```

| 头 | 作用 |
| --- | --- |
| `Content-Type: application/octet-stream` | 裸二进制体 |
| `X-Codec: adpcm` | 告诉服务端先做 4:1 解码 |
| `X-Sample-Rate: 8000` | 解码后 PCM 的采样率 |
| `X-Bits: 16` | 解码后位宽 |
| `X-Channels: 1` | 单声道 |
| `Transfer-Encoding: chunked` | **不预声明总长**，松手时按真实字节数结束 |
| `Connection: close` | 响应以 EOF 结束，设备无需解析响应长度 |

设备端实现：

- 块长行用 `"%x\r\n"` 生成，1024 B 即 `400`，末块可能更短；
- 每块依次 `send` 块长行、ADPCM 数据、`\r\n`；
- 录音结束（松手或满 6 s）后发送 `"0\r\n\r\n"`；
- 随后 `recv` 到 EOF，`strstr(resp, "\r\n\r\n") + 4` 取 body，`cJSON_ParseWithLength()` 解析。

这样短句不必补静音、长句也不会被截断；服务端只要读到 0 长度块就知道请求结束。

---

## 6. PTT 手势与报文完整性

```text
IDLE
  └─ 按住 UP（判定为长按）→ pet_voice_ptt_start()
        s_busy = true; s_ptt_stop = false; queue(kick=2)
  └─ voice_task: do_voice_once(ptt=true)
        set_format(8000)（失败则 sleep+wake 重试）
        TCP connect、发 chunked 头
        循环：读 4096B PCM → 1024B ADPCM → 发一块
            每次循环开头检查 s_ptt_stop
  └─ 松开 UP → pet_voice_ptt_stop()
        s_ptt_stop = true        （只置位，不做 IO）
  └─ 当前分块处理完 → break（不补静音）
  └─ 发 "0\r\n\r\n" → recv 到 EOF → 解析 → 回调 → s_busy = false
```

### 6.1 松手为什么不会“短包”

旧协议用 `Content-Length` 预声明固定总长，松手后必须补静音凑满，否则服务端 `read(length)` 得到短包（日志 `short body`）就放弃。chunked 没有预声明长度，松手后直接发 0 长度块即可，服务端按已收到的块拼出真实音频。因此：

- 录到松手为止，最长 6 s；
- 不再固定 1.5 s，也不补静音；
- 长句不会被截断，短句也不会被无意义的静音拖长。

### 6.2 结束与半关闭

当前实现**没有**调用 `shutdown(fd, SHUT_WR)`，而是发送 `"0\r\n\r\n"` 这个协议级的结束标记；随后 `Connection: close` 保证读到 EOF。这样不需要依赖 TCP 半关闭，也不要求服务端先关闭写方向。

### 6.3 读响应

读响应（`s_resp[512]`，读到 EOF/超时）：

- 状态码：取响应行第一个空格后的数字；
- body：`strstr(s_resp, "\r\n\r\n") + 4`；
- JSON：`cJSON_ParseWithLength(body, blen)`，取 `"text"` 字符串；
- `text` 为空、状态非 200、解析失败 → 统一回调 `NULL`，UI 显示“没听清，再试一次？”，具体原因只能看 `pet_voice` 日志。

> 512 B 响应缓冲对 `{"text":"..."}` 足够；若未来服务端返回长文本或调试字段，需要扩容（待确认）。

### 6.4 实测日志（示例）

```text
I (xxxxx) pet_voice: record done, 6144 adpcm bytes (1839ms)
I (xxxxx) pet_voice: response status=200 body=30 bytes
I (xxxxx) pet_voice: record done, 9216 adpcm bytes (2589ms)
I (xxxxx) pet_voice: response status=200 body=48 bytes
```

`6144 B ADPCM` 对应约 1.84 s，`9216 B` 对应约 2.59 s；两者都没有补静音，body 长度 30/48 字节就是一句短文本的 JSON。

---

## 7. 服务端：`asr_server.py`

```text
POST /asr[?t=<token>]
  两种 body 形式都支持：
    - Transfer-Encoding: chunked（当前设备）
    - Content-Length 1..65536（MAX_BODY = 64*1024）
  X-Codec: adpcm → adpcm_decode() 4 倍展开
  X-Sample-Rate / X-Bits / X-Channels → pcm_to_wav()（whisper 分支需要 wav）
  engine=tencent（默认）→ tencent_recognize(pcm, rate)，tc_engine 默认 8k_zh
  返回 200 {"text": "..."}
```

服务端用 `http.server.ThreadingHTTPServer`，每个请求一个线程；`BUSY = threading.Semaphore(3)` 限制同时处理数，拿不到许可立即返回 503（设备超时有限，排队等不如让用户重按）。

| 状态码 | 含义 |
| --- | --- |
| 200 | 识别成功；`text` 可能为空串 |
| 400 | `Content-Length` 为 0 或 > 64 KB |
| 401 | URL token 不匹配（配置了 `--token` 时） |
| 503 | 并发信号量耗尽（`BUSY = Semaphore(3)`），提示重按 |
| 500 | 解码/云端/推理异常，body 带 `error` |

> 502 不是本服务产生的：它通常来自 frp/nginx 等反向代理在无法连到上游时返回。设备侧只认 200 + `text`，其余都按失败提示。

`GET /health` 返回 `{"ok":true,"engine":...,"model":...}`；腾讯云引擎额外带 `tc_engine` 与 `secret_id` 前 8 位（未配置时为 `NOT SET`）。设备启动时 `asr_probe_once()` 会把 `/asr` 换成 `/health` 探测一次，日志区分“服务不可达”与“上传失败”。

`adpcm_decode()` 与设备端 `ima_encode()` 使用同一套 `_IMA_STEP` / `_IMA_INDEX`，初始 `pred=0, index=0`，按“低 nibble 先”展开成 16 bit 小端 PCM。两端状态机严格对称，**不需要在 HTTP 头里传预测器初值**。

`tencent_recognize()` 组装 `SentenceRecognition` 请求：

| 参数 | 值 |
| --- | --- |
| `EngSerViceType` | 默认 `8k_zh`（与设备 8 kHz 匹配） |
| `VoiceFormat` | `pcm`（裸 PCM 是原生支持格式，无需 wav） |
| `SourceType` | `1`（音频数据直传） |
| `Data` | PCM 的 base64 |
| `DataLen` | PCM 字节数 |
| `InputSampleRate` | 仅当用 16k 引擎但输入 8k 时传 8000，由云端升采样 |

签名使用 **TC3-HMAC-SHA256**（`tc3_signature()`）：`CanonicalRequest` 只签 `content-type;host` 两个头，密钥按 `date → service → tc3_request` 逐级派生。SecretId/SecretKey 只放服务端环境变量或启动参数，**绝不下发设备、绝不写进固件**。

---

## 8. 故障对照

| 现象 | 根因 | 排查 |
| --- | --- | --- |
| “连不上识别服务” | DNS/端口/URL 错误 | 用 `/health` 探测；确认 URL ≤95 字符 |
| “录音上传失败” | `send` 连续 3 次无进展 / I2S 读失败 | 看 `send timeout, retry` 日志；确认 `WIFI_PS_NONE` |
| 服务端 503 | 并发已满 | 稍后重按；`BUSY` 默认 3 |
| 识别为空 | 静音/太短/网络压缩丢包 | 确认松手时机与麦克风增益 |
| 声音变调/全是杂音 | 格式切换未 close 重开 | 检查 `bsp_audio_set_format()` 的 close/open 路径 |
| 界面总是“没听清” | 所有失败统一回调 `NULL` | 看 `pet_voice` 日志：连接/发送/状态码/JSON 解析哪一步失败 |
| 句首一两个字丢失 | 建连 + codec 重开耗时，录音起点晚于提示 | 看 `record done` 时长；网络慢时先说完整再松手 |

---

## 延伸阅读

- [04 · Wi-Fi 配网与网络原理](./04-Wi-Fi配网与网络原理.md) —— STA 省电、默认路由与配网门户。
- [06 · 大模型对话与 TTS 流式播放](./06-大模型对话与TTS流式播放.md) —— 识别文字如何进入 LLM，以及 16 kHz 播放的格式切换。
- [项目技术汇总](../PROJECT_TECHNICAL_SUMMARY.md) —— 音频硬件、BSP 边界与内存预算。
