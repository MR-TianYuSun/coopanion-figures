# 06 · 大模型对话与 TTS 流式播放

> 对应源码：`main/pet_chat.c`、`main/pet_chat.h`、`main/pet_tts.c`、`main/pet_tts.h`、`main/main.c`（`on_voice_result` / `on_chat_reply` / `start_conversation`），服务端参考 `tools/tts_server.py`。

## 本文覆盖

- 对话链路：识别文字先上屏 → 停留 1.5 s → 进 LLM → 回复上屏 → 触发 TTS。
- 为什么要分两段显示，以及 `busy` 保护如何避免 TTS 与录音抢 `bsp_audio`。
- Ollama/OpenAI 兼容请求：`/v1/chat/completions`、请求体字段、历史环形缓冲与长度控制。
- 原始 socket 读响应：非阻塞 connect、逐字节读头、cJSON 解析与多形态回退。
- TTS 流式播放：`POST /tts`、`X-Sample-Rate`、Content-Length / chunked 两条分支、静态 1024 B 缓冲、8 kHz ↔ 16 kHz 格式切换。
- 内存与栈预算：chat 任务 8192 栈、TTS 复用 chat 上下文、栈高水位风险。
- 完整时序图与故障对照。

---

## 1. 总链路（按时间线）

```mermaid
sequenceDiagram
    participant U as 用户
    participant VT as voice 任务
    participant MAIN as main/UI
    participant CT as chat 任务
    participant LLM as Ollama
    participant TTS as TTS 服务
    participant SPK as bsp_audio

    U->>VT: 按住 UP 说话并松手
    VT->>VT: ASR 得到 text
    VT->>MAIN: on_voice_result(text)
    MAIN->>MAIN: ui_bubble(text) 先上屏
    MAIN->>MAIN: vTaskDelay(1500ms) 让用户看清
    MAIN->>CT: pet_chat_submit(text)
    CT->>CT: build_request(system+历史+user)
    CT->>LLM: POST /v1/chat/completions
    LLM-->>CT: 200 JSON
    CT->>CT: extract_reply → choices[0].message.content
    CT->>MAIN: on_chat_reply(reply, true)
    MAIN->>MAIN: 回复上屏（拿 LVGL 锁）
    MAIN->>TTS: pet_tts_speak(reply)（锁外，同步）
    TTS-->>MAIN: X-Sample-Rate + PCM 流
    MAIN->>SPK: bsp_audio_set_format(rate,16,1)
    loop 每 1024B
        TTS-->>MAIN: recv()
        MAIN->>SPK: bsp_audio_write()
    end
```

### 1.1 第一段：识别文字先上屏

`on_voice_result()`（运行在 `voice_task` 上下文）：

```c
if (bsp_lvgl_lock(1000)) {
    ui_bubble(text);          // 先显示“我说的内容”
    bsp_lvgl_unlock();
}
vTaskDelay(pdMS_TO_TICKS(1500));
if (!pet_chat_submit(text)) { ... }
```

设计原因：

- **反馈感**：ASR 往返 + LLM 推理可能数秒，先把识别结果显示出来，用户知道“设备听清了”。
- **可纠错**：识别错了，用户能立刻看到；1.5 s 足够扫一眼。
- **避免两段文字互相覆盖**：如果识别文字和模型回复几乎同时到达，气泡会瞬间跳变，用户看不清任何一段。

注意 `voice_task` 在这 1.5 s 内被阻塞，`s_busy` 仍为 true，因此不会接受下一轮录音；这是有意的串行化。

### 1.2 第二段：回复上屏并触发 TTS

`on_chat_reply()`（运行在 `chat_task` 上下文）：

```c
pet_state_set_talk(&s_state, false);
if (bsp_lvgl_lock(1000)) {
    ui_bubble(text);
    render_state();
    bsp_lvgl_unlock();
}
if (ok && pet_tts_ready()) {
    (void)pet_tts_speak(text);   // 同步，复用 chat 任务栈
}
```

- 先拿 LVGL 锁更新 UI，**在锁外**调用 TTS；
- 失败提示（`ok == false`）不朗读，否则设备会念“连不上模型服务”；
- `pet_tts_speak()` 是同步阻塞，播放期间 chat 任务被占用，`s_busy` 保持 true。

---

## 2. 并发与 busy 保护

| 守卫 | 位置 | 作用 |
| --- | --- | --- |
| `pet_tts_busy()` | `start_conversation()` | TTS 正在播报时不发起新对话，避免与录音抢 `bsp_audio` 的格式/通道 |
| `pet_chat_ready()` | `start_conversation()` | 未配置 API 时提示去配网 |
| `pet_wifi_sta_connected()` | `start_conversation()` | 未联网不发起请求 |
| `s_state.asleep` | `start_conversation()` | 睡眠态不偷偷录音 |
| `pet_voice_ptt_start()` | `start_conversation()` | `s_busy` 时拒绝新一轮录音 |
| `pet_chat_submit()` 的 `s_busy` | chat 模块 | 单请求在途；新输入直接丢弃（设备单键交互不排队） |
| `pet_tts_speak()` 的 `s_busy` | TTS 模块 | 防重复触发 |

核心矛盾：ESP32-C3 只有一套 I2S + 一个 ES8311，录音是 8 kHz，TTS 通常是 16 kHz。`bsp_audio_set_format()` 在格式变化时必须 close 再 open（见第 5 节），**切换期间不能有任何 PCM 读写**。因此：

- 录音期间不会启动 TTS（回复还没产生）；
- TTS 期间拒绝新对话（`pet_tts_busy()` 守卫）；
- 两者通过各自模块内的 `s_busy` 标志串行化，不依赖互斥锁。

---

## 3. Ollama 请求构造

### 3.1 URL 规范化

配置页允许用户填 `http://host:11434/v1` 或裸根地址 `http://host:11434`。`normalize_base_url()`：

1. 去掉末尾所有 `/`；
2. 若以 `/v1` 结尾，去掉 `/v1`；
3. 再去掉可能残留的 `/`；
4. 结果存入 `s_api_url`（96 B）。

发送时统一拼：

```c
snprintf(url, sizeof(url), "%s/v1/chat/completions", s_api_url);
```

这样 `/v1` 与裸根地址都能工作。若用户填了其他路径（如 `/ollama`），规范化不会保留，需按实际部署确认（待确认）。

当前默认值是 `pet_chat.c` 的 `CHAT_DEFAULT_MODEL = "qwen3.5:0.8b"`，`pet_wifi.c` 的 `CFG_DEF_API = "http://uk.frp.one:51520/v1"`；用户未填模型时先以默认模型启动，再由 `pet_chat_probe()` 自动发现并 `pet_chat_set_model()` 纠正为服务端真实模型。

### 3.2 请求体

`build_request()` 用 cJSON 构造，`cJSON_PrintUnformatted()` 后拷贝进 `s_req_json[4096]`：

```json
{
  "model": "qwen3.5:0.8b",
  "stream": false,
  "max_tokens": 768,
  "reasoning_effort": "none",
  "temperature": 0.8,
  "messages": [
    {"role": "system",    "content": "（用户配置的人设，可空）"},
    {"role": "user",      "content": "历史问题 1"},
    {"role": "assistant", "content": "历史回答 1"},
    {"role": "user",      "content": "历史问题 2"},
    {"role": "assistant", "content": "历史回答 2"},
    {"role": "user",      "content": "本次输入"}
  ]
}
```

| 字段 | 值 | 原因 |
| --- | --- | --- |
| `model` | 配置值；空则 `CHAT_DEFAULT_MODEL` | 小模型测试更快 |
| `stream` | `false` | 设备端按完整 JSON 解析，不处理 SSE |
| `max_tokens` | 768 | thinking 模型会先消耗 token，512 可能被思考吃光导致 `content` 为空 |
| `reasoning_effort` | `"none"` | 关闭 qwen3.5 思考，避免 `finish_reason=length` 且无正文 |
| `temperature` | 0.8 | 桌宠人设需要一点随机性 |
| `messages` | system + 历史 + 本次 user | 见下 |

### 3.3 历史环形缓冲

```c
#define CHAT_HIST_PAIRS 2      // 最近 2 组问答
#define CHAT_TURN_MAX   384    // 每条消息上限
static char s_hist_user[2][384];
static char s_hist_asst[2][384];
static int  s_hist_head;       // 下一对写入位置
```

- `hist_push()` 用 `s_hist_head` 环形覆盖，最旧的自动淘汰；
- 回放时从 `head` 开始按环形顺序遍历，跳过空槽；
- 成功解析回复后才 `hist_push(user_text, reply)`，失败不污染历史；
- `pet_chat_reset()` 只置 `s_pending_reset`，由 chat 任务在下一轮唤醒时清空，避免与正在进行的请求竞争。

> 代码顶部注释估算历史约 2.6 KB，但按实际数组算是 `2*384 + 2*384 = 1536 B`；注释是偏保守的旧估算。

### 3.4 长度控制

- 用户输入：`pet_chat_submit()` 用 `strlcpy(s_user_in, text, 384)` 截断；
- 单条历史：`CHAT_TURN_MAX = 384`；
- 整个请求：`CHAT_REQ_MAX = 4096`；`dump` 长度不小于 4096 时 `build_request()` 返回 0，回调“内存不足，说不出话了”；
- 回复：`CHAT_REPLY_MAX = 3072`，读取时最多 3071 B。

---

## 4. 原始 socket 读响应

### 4.1 为什么不用 `esp_http_client`

与 ASR 同源：`esp_http_client_open(POST)` + 多次 `write` 会报 `Connection already in progress`，`fetch_headers` 阶段随机超时（源码注释记录 `0x1a7` / `0x290`，现场也出现过 `0x16c` 一类错误码）。因此 Chat 链路复用同一套 lwIP socket 客户端：

- `chat_connect()`：非阻塞 connect + `select` 10 s，成功后 `SO_SNDTIMEO=10s`、`SO_RCVTIMEO=45s`（等模型思考/首 token）；
- `chat_send_all()`：与 `sock_send_all()` 相同的 `EAGAIN` + `stall < 3` 策略；
- 请求头：`POST <path> HTTP/1.0`、`Content-Type: application/json`、`Accept: application/json`、`Content-Length`、`Connection: close`；请求体是 `stream:false` 的完整 JSON。

> 对话请求不是 chunked：请求体已经在 `s_req_json` 里完整构造，直接用 `Content-Length` 一次声明更简单。与 ASR 的流式上传不同，LLM 请求是“一次性小报文”。

> 配网页 `/test` 的探测仍用 `esp_http_client`（GET、小响应、一次性），与对话主链路分开，避免探测占用对话缓冲。

### 4.2 读响应状态机

```text
send 请求头和 body
  → 逐字节 recv 到 rhdr[512]，直到 "\r\n\r\n"
  → 解析状态码（响应行第一个空格后）
  → 若 header 完整：循环 recv body 到 s_resp_buf[3072]，直到 EOF/超时/满
  → close(fd)
  → status != 200 或 body <= 0 → 回调错误
  → extract_reply(body)
```

逐字节读头的原因：响应头很小（通常 < 512 B），逐字节能精确停在空行，不浪费 body 缓冲；body 直接读进静态 `s_resp_buf`，不额外申请内存。

### 4.3 解析回退链

`extract_reply()` 兼容多种服务端形态：

| 优先级 | 路径 | 适用 |
| --- | --- | --- |
| 1 | `choices[0].message.content` | OpenAI 兼容 `/v1/chat/completions` |
| 2 | `message.content` | Ollama 原生 `/api/chat` |
| 3 | `message.reasoning_content` 或 `message.reasoning` | thinking 模型 content 为空时兜底 |
| 4 | `choices[0].text` | 旧版 completion 形态 |
| 5 | `response` | Ollama `/api/generate` |

取到字符串后立刻 `strlcpy()` 到 `s_reply_out[3072]`，再 `cJSON_Delete(root)`——否则 `valuestring` 会随根节点释放而失效。JSON 里的 `\uXXXX` 转义由 cJSON 在解析时还原成 UTF-8，因此屏上显示与 TTS 输入拿到的都是可直接渲染的中文。

---

## 5. TTS 流式播放

### 5.1 为什么复用 chat 任务

`pet_tts_init()` 只保存 URL，**不创建任务**。`pet_tts_speak()` 直接在调用者任务（即 `chat_task`，8192 栈）里完成 HTTP + 播放：

- C3 无 PSRAM，整机启动后空闲堆不足以再建一个 6 KB+ 栈的任务；
- `on_chat_reply()` 本就运行在 chat 任务，复用其栈做 TTS 不新增堆分配；
- 代价：播报期间 chat 任务阻塞；`s_busy` 与 `pet_tts_busy()` 已保证不会并发发起新对话。

### 5.2 文本截断

```c
#define TTS_MAX_TEXT_BYTES 900   // 服务端 body 上限 1024，留余量
```

`tts_truncate_utf8()` 按 UTF-8 前导字节判断字符长度（1/2/3/4 字节），**不在多字节序列中间切断**。否则服务端 `decode("utf-8", "replace")` 会得到替换符，甚至让 TTS 引擎读错。

### 5.3 请求

```http
POST /tts HTTP/1.0
Host: <host>:<port>
Content-Type: text/plain; charset=utf-8
Content-Length: <900 以内>
Connection: close

<UTF-8 文本>
```

- 连接超时 8 s，发送 10 s，接收 15 s；
- `tts_server.py` 限制 `Content-Length <= 1024`，因此设备侧 900 B 留足余量；
- 响应头必须含 `X-Sample-Rate`；设备读不到时默认 **16000**，读到 `0` 或非法值也回落 16000；
- `X-Bits` / `X-Channels` 服务端会发，但设备端只解析采样率，固定按 16 bit / mono 播放（与当前服务端一致；若未来支持多声道需扩展，待确认）。

### 5.4 Content-Length 与 chunked 两条分支

设备先读头，判断 `Transfer-Encoding` 是否包含 `chunked`：

```text
非 chunked（当前 tools/tts_server.py）：
    recv 1024B → bsp_audio_write → 直到 EOF

chunked：
    读一行十六进制块长 → 精确读 size 字节 → 丢弃 CRLF
    size == 0 → 结束
```

当前 `tools/tts_server.py` 使用 `Content-Length` + 每 4096 B 写一块、块间 `sleep(0.01)`，给设备播放缓冲喘息；设备按 1024 B 读取，天然适配两种服务端。

### 5.5 静态缓冲与边收边播

```c
#define TTS_READ_CHUNK 1024
static uint8_t s_buf[TTS_READ_CHUNK];
```

- 不缓冲整段音频（一段回复可能上百 KB），静态 1024 B 直接复用；
- `rbuf_t` 内部还有 1024 B，用于跨 `recv` 边界拼行/拼块；
- 每次 `bsp_audio_write()` 失败（I2S 错误/格式未开）立即停止播放并关闭 socket，避免卡死。

> 关于缓冲策略：当前源码是**静态 1 KB**。曾经尝试过“运行时 malloc 约 16 KB 的播放缓冲、用完释放”，但本板启动后空闲堆很小，大块 malloc 失败会导致整段无声，甚至挤占后续动画任务创建所需的连续堆；因此最终回退为静态小块流式播放。若看到“TTS 改为 16 KB malloc”的说法，属于旧方案描述，以 `pet_tts.c` 为准。

播放结束会打印：

```text
I (xxxxx) pet_tts: TTS 播放结束, 共 453888 字节
I (xxxxx) pet_tts: 调用任务栈高水位剩余 1900 字节
```

栈余量约 1900 B 说明“复用 chat 任务栈”仍成立但偏紧，继续在 TTS 路径上放大栈对象（如更大的 `body`/`rhdr`）有溢出风险。

### 5.6 8 kHz 录音 ↔ 16 kHz 播放的格式切换

```c
bsp_audio_set_volume(TTS_VOLUME);          // 80
bsp_audio_set_format((uint32_t)rate, 16, 1);
```

`bsp_audio_set_format()` 内部：

1. 若格式与当前一致，直接复用；
2. 否则 `audio_delete_codec()` 关闭旧 codec；
3. 停止 I2S TX/RX，`audio_prepare_i2s_reopen()` 重新 enable；
4. 重建 codec，`esp_codec_dev_open()` 按新采样率配置时钟；
5. 设置输入增益 30 dB、输出音量。

**必须 close 再 open**：`esp_codec_dev_open()` 在 codec 已打开时会直接返回 OK 且不重配采样率；若 8 kHz 录音后直接按 16 kHz 播，会以 8k 时钟送出，声音慢一倍、音调低一倍（反过来则快一倍）。格式切换前必须停止所有 PCM 读写——由 `pet_tts_busy()` / `s_busy` / 录音 `s_busy` 串行化保证。

---

## 6. 内存与栈预算

| 项 | 大小 | 位置/说明 |
| --- | --- | --- |
| `s_req_json` | 4096 B | `.bss`，请求 JSON dump |
| `s_resp_buf` | 3072 B | `.bss`，响应 body |
| `s_user_in` | 384 B | `.bss`，本轮用户输入 |
| `s_reply_out` | 3072 B | `.bss`，回复副本 |
| 历史 | 1536 B | `2*384` user + `2*384` assistant |
| `s_probe_buf` | 12288 B | `.bss`，`/test` 探测专用（与对话缓冲分离） |
| chat 任务栈 | 8192 B | `CHAT_TASK_STACK` |
| TTS 文本体 | ≤901 B | `do_speak()` 栈上 `char body[901]` |
| TTS 头缓冲 | 512 B | `rhdr[512]` 栈上 |
| TTS 流缓冲 | 1024 B | `rbuf_t.buf` 栈上 + 静态 `s_buf[1024]` |

栈风险点：

- TTS 复用 chat 任务栈，`do_speak()` 在栈上放 `body[901]`、`rhdr[512]`、`rbuf_t`（约 1 KB+），再叠加 lwIP `recv`/`send` 与日志调用；
- 代码在播放结束打印 `uxTaskGetStackHighWaterMark(NULL)`，实测高水位剩余约 1900 B，属于“够用但偏紧”；
- 若日志显示剩余继续下降或出现栈溢出重启，应优先把 `body`/`rhdr` 改为静态缓冲，或增大 `CHAT_TASK_STACK`（会挤占本已紧张的内部 RAM）；
- `voice_task` 栈 6144，`chat_task` 栈 8192；两者都不做浮点/大数组，但 cJSON 解析峰值会叠加在 chat 栈上。

---

## 7. 完整时序（识别 → 显示 → LLM → 回复 → TTS）

```text
用户按住 UP ──► voice_task: 录音/ADPCM/上传/ASR
                     │
                     ▼
              on_voice_result(text)
                     │ ui_bubble(text)         ← 第一段显示
                     │ vTaskDelay(1500ms)
                     ▼
              pet_chat_submit(text)  ──► chat_task
                     │ build_request()
                     │ POST /v1/chat/completions（原始 socket）
                     │ recv headers + body
                     │ extract_reply()
                     ▼
              on_chat_reply(reply, true)
                     │ ui_bubble(reply)        ← 第二段显示
                     │ （释放 LVGL 锁）
                     ▼
              pet_tts_speak(reply)  ──► POST /tts
                     │ 读头 → X-Sample-Rate
                     │ bsp_audio_set_format(rate,16,1)
                     │ 循环 recv 1024B → bsp_audio_write()
                     ▼
                 播放结束 → s_busy=false → 可开始下一轮
```

| 阶段 | 典型耗时 | 失败表现 |
| --- | --- | --- |
| ASR 上传 + 转写 | 1–5 s | “没听清，再试一次？” |
| 识别文字展示 | 1.5 s（固定） | — |
| LLM 首 token/完整响应 | 1–30 s | “连不上模型服务…”/“服务返回错误…” |
| 回复上屏 | 即时 | — |
| TTS 合成 + 播放 | 与文本长度相关 | 静默失败（日志 `TTS 连接失败`） |

---

## 8. 故障对照

| 现象 | 可能原因 | 排查 |
| --- | --- | --- |
| 识别文字上屏后没回复 | `pet_chat_submit` 返回 false（上一轮未结束） | 看气泡“别急，我还没说完呢”；确认 `s_busy` |
| “连不上模型服务” | API 地址/端口/DNS；默认 netif 错 | 配网页 `/test` 探测；确认 `default netif -> STA` |
| “服务返回错误 400/404” | 模型名不存在、路径不是 `/v1` | 用 `/test` 自动发现模型；检查 `normalize_base_url()` 结果 |
| 回复为空但 HTTP 200 | thinking 模型把 token 用在 reasoning | 已设 `reasoning_effort=none` 并回退 `reasoning_content`；可调大 `max_tokens` |
| 有回复但没声音 | TTS 未配置/连接失败/格式切换失败 | 看 `TTS 合成成功`、`TTS 服务器返回`、`codec 打开` 日志 |
| 声音速度不对 | 8k/16k 格式未重开 | 检查 `bsp_audio_set_format()` 的 close/open 路径 |
| 播放中重启 | chat 栈溢出 | 看 `调用任务栈高水位剩余`；必要时改静态缓冲或加栈 |

---

## 延伸阅读

- [04 · Wi-Fi 配网与网络原理](./04-Wi-Fi配网与网络原理.md) —— 默认 netif、`/test` 探测与 `WIFI_PS_NONE`。
- [05 · 语音采集与 ADPCM 编码](./05-语音采集与ADPCM编码.md) —— 识别文字如何产生，以及原始 socket 的建连/发送策略。
- [项目技术汇总](../PROJECT_TECHNICAL_SUMMARY.md) —— 整机任务划分、内存预算与硬件约束。
