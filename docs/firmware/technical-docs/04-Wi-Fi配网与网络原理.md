# 04 · Wi-Fi 配网与网络原理

> 对应源码：`main/pet_wifi.c`、`main/pet_wifi.h`、`main/pet_chat.c`（`/test` 探测）、`main/main.c`（`wifi_bootstrap` 轮询）。
> 本文只描述当前工作树中的实际实现；“头文件注释与实现不一致”处会明确指出。

## 本文覆盖

- APSTA 并存架构：为什么同时开 STA 与 SoftAP，AP 的参数与 netif 创建顺序。
- 默认 netif 路由陷阱：AP netif 抢占默认路由导致“已联网却到不了局域网 Ollama”，以及修复方式。
- DHCP server 与 httpd 门户端点：`/`、`/scan`、`/test`、`/cfg`、`/save` 与各系统联网探测路由。
- STA 事件、指数退避重连、有人连 AP 时暂停重连的射频原理。
- 门户可用性优化：探测路由、HT20 / 11b/g、socket 扩容、超时参数。
- 中文 SSID 的 URL 编码处理：先解码再限长，避免截断成乱码。
- `WIFI_PS_NONE` 与弱网上行稳定性。
- 表单字段、校验规则、NVS 写入与重启流程。

---

## 1. 总体执行流程（按时间线）

设备从冷启动到“能配网、能联网”的顺序如下（`pet_wifi_init()` 由 `main` 的启动流程调用）：

1. `nvs_flash_init()`；若返回 `ESP_ERR_NVS_NO_FREE_PAGES` / `ESP_ERR_NVS_NEW_VERSION_FOUND`，擦除后重建。
2. `esp_netif_init()` → `esp_event_loop_create_default()`。
3. 创建 **STA netif**，再创建 **AP netif**；随后显式 `esp_netif_set_default_netif(sta_netif)`（见第 3 节）。
4. `esp_wifi_init()`，注册 `WIFI_EVENT`（任意事件）与 `IP_EVENT_STA_GOT_IP`。
5. `cfg_load_all()` 从 NVS 读配置；首次开机字段为空时套用 `CFG_DEF_*` 默认服务地址。
6. `esp_wifi_set_mode(WIFI_MODE_APSTA)`；若已有 SSID，写入 `WIFI_IF_STA` 配置。
7. 用 STA MAC 后四位生成 AP 名 `AI-Passport-XXXX`，写入 `WIFI_IF_AP` 配置。
8. `esp_wifi_start()` → `esp_wifi_set_ps(WIFI_PS_NONE)` → AP 固定 `WIFI_BW_HT20` → AP 只跑 `11B|11G`。
9. `main` 调用 `pet_wifi_start_portal()` 启动 httpd（`http://192.168.4.1`），并轮询 `pet_wifi_sta_connected()`（代码注释建议 10 s 超时）。
10. 用户在手机上填写表单 → `POST /save` → 写 NVS → 回 HTML → 延时 1.5 s → `esp_restart()`。

```mermaid
sequenceDiagram
    participant U as 用户手机
    participant AP as SoftAP 192.168.4.1
    participant STA as STA 接口
    participant R as 家用路由器
    participant S as Ollama/ASR/TTS

    Note over AP,STA: WIFI_MODE_APSTA, 单射频分时
    AP-->>U: 广播 AI-Passport-XXXX (开放, ch6)
    U->>AP: GET / (配置页)
    U->>AP: GET /scan (扫描列表)
    U->>AP: GET /test?api=... (设备代探测)
    AP->>STA: 经 STA 默认路由出站
    STA->>R: TCP/DNS
    R->>S: HTTP 请求
    S-->>R: 模型列表/状态
    R-->>STA: 响应
    AP-->>U: {"ok":true,...}
    U->>AP: POST /save (ssid/pass/api/...)
    AP->>AP: 解析+校验 NVS 写入
    AP-->>U: "配置已保存" 页面
    AP->>AP: vTaskDelay(1500ms) 后 esp_restart
```

---

## 2. 为什么是 APSTA，而不是“先 AP 再 STA”

`esp_wifi_set_mode(WIFI_MODE_APSTA)` 让 AP 与 STA 两个接口同时存在：

| 角色 | netif | 地址 | 作用 |
| --- | --- | --- | --- |
| SoftAP | `esp_netif_create_default_wifi_ap()` | 默认 `192.168.4.1/24` | 手机直连，提供配置页；由 lwIP DHCP server 分配 `192.168.4.x` |
| STA | `esp_netif_create_default_wifi_sta()` | 由路由器 DHCP 分配 | 出站访问局域网/公网服务 |

设计动机：

- **配置门户必须随时可用**：设备没有屏幕键盘，用户只能靠手机浏览器。若切到纯 AP 模式，一旦保存失败或密码写错，设备就失去 STA 能力，只能再次按键进入配网，交互成本高。
- **STA 连接是后台行为**：`WIFI_EVENT_STA_START` 里直接 `esp_wifi_connect()`，不阻塞主任务；`main` 只轮询标志位。
- **门户保持常开**：`pet_wifi_start_portal()` 用 `s_portal_up` 做幂等保护，`wifi_bootstrap()` 在任何分支都会先启动门户；`pet_wifi_stop_portal()` 目前没有调用点，保留给未来需要释放 httpd 内存的场景。门户常开便于用户随时改模型/服务地址。

AP 参数（`pet_wifi_init()` 内硬编码）：

| 字段 | 值 | 说明 |
| --- | --- | --- |
| SSID | `AI-Passport-%02X%02X`（STA MAC 的 `mac[4]`、`mac[5]`） | 多台设备可区分 |
| `ssid_len` | `strlen(ap_ssid)` | 显式长度，避免驱动按 `\0` 补零 |
| `channel` | 6 | 2.4 GHz 常用信道 |
| `max_connection` | 2 | 手机 + 一台电脑足够 |
| `authmode` | `WIFI_AUTH_OPEN` | 配网热点不设密码，降低首次使用门槛 |
| 带宽 | `WIFI_BW_HT20` | 固定 20 MHz |
| 协议 | `WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G` | 关闭 802.11n/HT |

> 安全提示：AP 是开放网络，且 `/cfg` 会把当前密码回填给页面。它假设“设备主人 + 家庭/信任网络”场景；不要把配置门户直接暴露到公网。

---

## 3. 默认 netif 路由陷阱（本项目最关键的网络坑）

### 3.1 现象

STA 显示已连接、能拿到 IP，但设备发起 HTTP/DNS 时始终失败；配网页的“测试连接”报 DNS/connect 错误，局域网里的 Ollama 永远拉不到模型。

### 3.2 原理

lwIP 的出站路由在没有命中具体子网时，会走 **default netif**。`esp_netif_create_default_wifi_ap()` 在创建 AP netif 时，会把该 netif 设为系统默认出口。若创建顺序是：

```c
esp_netif_create_default_wifi_sta();   // 先 STA
esp_netif_create_default_wifi_ap();    // 后 AP → 覆盖 default
```

则 AP netif 成为默认 netif。设备访问 `192.168.1.100:11434` 时，如果该地址不在 STA 子网内（或路由表尚未就绪），数据包会被塞进 `192.168.4.x` 的 AP 网段，源地址也是 AP 的地址，NAT/转发不存在，自然连不上。典型表现为“Wi-Fi 已连接但外网/局域网都不通”。

### 3.3 修复

`pet_wifi_init()` 在创建两个 netif 之后显式把 STA 设回默认：

```c
esp_netif_t *sta_netif = esp_netif_create_default_wifi_sta();
esp_netif_create_default_wifi_ap();
if (sta_netif != NULL) {
    ESP_ERROR_CHECK(esp_netif_set_default_netif(sta_netif));
}
```

修复后：出站 HTTP/DNS 的默认源接口是 STA，AP 网段仍保留 `192.168.4.1/24` 与 DHCP server 供手机接入。

- 门户 `/test` 由设备代发请求，因此必须走 STA 默认路由才能探测到局域网 Ollama（浏览器在 SoftAP 下到不了 PC 局域网）。

> 待确认：如果未来引入多 netif 或 PPP，需同步检查 `esp_netif_set_default_netif()` 的调用时机；当前代码只在初始化时设置一次。

---

## 4. DHCP 与 HTTP 门户端点

### 4.1 DHCP

AP netif 由 `esp_netif_create_default_wifi_ap()` 创建时，lwIP 默认启用 DHCP server：

- 网关/设备地址：`192.168.4.1`；
- 客户端网段：`192.168.4.0/24`；
- 手机连上后由 DHCP 分配 `192.168.4.x`，默认网关指向设备。

代码没有额外调用 `esp_netif_dhcps_option()`。页面加载快慢主要受射频层影响（见第 6 节“DHCP 提速”），而不是 DHCP 协议本身。

### 4.2 httpd 配置

`pet_wifi_start_portal()` 使用 `HTTPD_DEFAULT_CONFIG()` 后覆盖：

| 参数 | 值 | 原因 |
| --- | --- | --- |
| `max_open_sockets` | 3 | 手机浏览器会并行开多条连接（页面、favicon、探测） |
| `max_uri_handlers` | 16 | 门户路由 + 多套系统探测路由 |
| `lru_purge_enable` | true | 连接复用时仍能接收新请求 |
| `keep_alive_enable` | false | 每请求即关连接，及时归还 socket 内存 |
| `stack_size` | 6144 | 表单解析 + HTML 在安全预算内 |
| `recv_wait_timeout` | 8 s | SoftAP 下手机速率低/短暂休眠，5 s 易超时 |
| `send_wait_timeout` | 8 s | 同上 |

### 4.3 路由表

| URI | 方法 | 处理函数 | 作用 |
| --- | --- | --- | --- |
| `/` | `HTTP_ANY` | `portal_root_handler` | 返回 `PORTAL_HTML`；`Cache-Control: no-store` |
| `/save` | `HTTP_ANY` | `portal_save_handler` | POST 保存；非 POST 返回 303 回首页 |
| `/scan` | `GET` | `portal_scan_handler` | 同步主动扫描，JSON 列表 |
| `/test` | `GET` | `portal_test_handler` | 设备代发 `pet_chat_probe()` |
| `/cfg` | `GET` | `portal_cfg_handler` | 回填当前配置（含密码） |
| `/generate_204`、`/gen_204` | `GET` | `portal_probe_handler` | Android 联网探测，回 204 |
| `/hotspot-detect.html` | `GET` | `portal_probe_handler` | iOS/macOS 探测，回 `Success` |
| `/connecttest.txt`、`/ncsi.txt` | `GET` | `portal_probe_handler` | Windows 探测 |
| `/favicon.ico` | `GET` | `portal_probe_handler` | 避免 404 干扰探测 |

`uri_root` 用 `HTTP_ANY` 的理由：部分手机浏览器/内置 WebView 会先发 `HEAD /`，只注册 GET 会得到 405。`/save` 同样用 `HTTP_ANY`，非 POST 时返回 `303 See Other` + `Location: /`，避免浏览器历史里残留的 `/save` 触发 405。

---

## 5. STA 连接、断开与重连状态机

### 5.1 事件处理

| 事件 | 处理 | 关键点 |
| --- | --- | --- |
| `WIFI_EVENT_STA_START` | `esp_wifi_connect()` | 后台开始连接 |
| `WIFI_EVENT_STA_DISCONNECTED` | 计算退避并启动 `s_retry_timer` | `s_sta_paused` 时直接返回，不重连 |
| `WIFI_EVENT_AP_STACONNECTED` | 停止重连定时器 | 有人连配网热点，立刻把射频让给 AP |
| `WIFI_EVENT_AP_STADISCONNECTED` | 若 STA 未连接，5 s 后重试 | 配网结束再恢复找网 |
| `IP_EVENT_STA_GOT_IP` | `s_sta_connected = true`、`s_retry_cnt = 0`、停定时器 | 只有拿到 IP 才算联网 |

### 5.2 指数退避

```c
int delay_ms = (s_retry_cnt < 4) ? (2000 << s_retry_cnt) : 30000;
if (s_retry_cnt < 5) s_retry_cnt++;
```

| 第 n 次重连 | 延迟 |
| --- | --- |
| 1 | 2 s |
| 2 | 4 s |
| 3 | 8 s |
| 4 | 16 s |
| ≥5 | 30 s（固定） |

为什么不能“无限快速重连”：ESP32-C3 是单射频，`esp_wifi_connect()` 会触发全信道扫描，扫描期间 AP 基本发不出包。若 STA 每 1~2 秒重连一次，手机上的配置页会持续超时，表现为“连上了热点但页面打不开”。

### 5.3 有人连 AP 时暂停重连

`sta_retry_cb()` 在重连前检查 AP 客户端列表：

```c
wifi_sta_list_t list;
if (esp_wifi_ap_get_sta_list(&list) == ESP_OK && list.num > 0) {
    esp_timer_start_once(s_retry_timer, 30ULL * 1000 * 1000);
    return;
}
```

原因：一次 STA 扫描会让 AP 停发约 **2 秒**；配置页本身只有几十 KB，但在手机低速率、浏览器并行加载的情况下，2 秒的空口静默足以让 `recv_wait_timeout`/浏览器超时。项目选择“配网优先”：只要有人在 AP 上，就 30 s 后再看。

`pet_wifi_pause_sta()` 是手动配网入口：置 `s_sta_paused = true`、停定时器、`esp_wifi_disconnect()`，把射频完整让给 AP。保存配置后设备重启，届时再正常联网。

注意：`main.c` 的 `enter_provisioning()` 会在“开机连接超时”或“更多 → 重启配网”时调用它；该函数只有置位、没有恢复接口，因此进入配网模式后 STA 不再自动重连，只能靠 `esp_restart()` 恢复。`wifi_bootstrap()` 顶部注释“配网模式下 STA 仍按退避自动重试”与当前实现不一致，以实现为准。

---

## 6. 门户可用性优化

### 6.1 联网探测路由（解决“无 Internet”判定）

手机连上一个没有外网的热点后，系统会主动请求固定 URL 判断连通性：

- Android：`/generate_204`（或 `/gen_204`）；
- iOS/macOS：`/hotspot-detect.html`；
- Windows：`/connecttest.txt`、`/ncsi.txt`。

若设备不回应，系统会反复验证，甚至把热点标记为“无 Internet”并限制后台流量，用户看到的就是“连上了但页面打不开”。`portal_probe_handler` 统一处理：

```c
if (uri == "/connecttest.txt")  return "Microsoft Connect Test";
if (uri == "/hotspot-detect.html") return "Success";
else 返回 204 No Content
```

并附带 `Cache-Control: no-store`，避免系统缓存判定结果。

### 6.2 AP 固定 HT20 + 只跑 11b/g

```c
esp_wifi_set_bandwidth(WIFI_IF_AP, WIFI_BW_HT20);
esp_wifi_set_protocol(WIFI_IF_AP, WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G);
```

- 40 MHz 在拥挤的 2.4G 上容易被邻居/自身扫描干扰，实测手机会“连上 0.5 秒又掉线”反复重连。
- 部分手机在 802.11n（HT/BlockAck）下与本 AP 的数据帧大量重传：DHCP 要 20 秒、HTTP 页面 16 秒超时；退到 11g 后配置页才稳定。
- 配网场景对带宽没有要求，稳定性优先。

### 6.3 HTTP socket 扩容与超时

`max_open_sockets = 3` 覆盖“页面 + favicon + 探测”的并行连接；`recv_wait_timeout = send_wait_timeout = 8` 给手机低速率留余量；关闭 keep-alive 让 socket 及时回收（lwIP `CONFIG_LWIP_MAX_SOCKETS=10`）。

### 6.4 DHCP 提速

代码没有单独的 DHCP 调参，提速来自射频层：HT 关闭、带宽固定 20 MHz 后，DHCP Discover/Offer/Request/Ack 的重传显著减少，实测从“20 秒级”回到正常秒级。若未来需要进一步优化，可评估 DHCP server 的地址池与租期，但目前**未实现**（待确认）。

---

## 7. 中文 SSID：URL 编码与“先解码再限长”

### 7.1 表单编码

浏览器 `application/x-www-form-urlencoded` 会把中文 SSID 编码成 UTF-8 百分号序列。例如“我家WiFi”：

```text
%E6%88%91%E5%AE%B6WiFi
```

一个汉字 3 字节 → 9 个编码字符。若先把编码串按 32 字节截断，很容易切在 `%E9%AB` 中间，解码后得到乱码或半个 UTF-8 序列，设备拿着错误 SSID 永远连不上。

### 7.2 正确顺序

`form_get()` 逐字节扫描值：

1. `+` → 空格；
2. `%XX` 且两位都是合法 hex → 还原为一个字节；
3. 其余原样拷贝；
4. **解码后的字节**才按 `cap - 1` 截断。

伪代码：

```text
for i in 0..n:
    if v[i]=='+': ch=' '; i+=1
    elif v[i]=='%' and hex(v[i+1]) and hex(v[i+2]):
        ch=(hex(v[i+1])<<4)|hex(v[i+2]); i+=3
    else: ch=v[i]; i+=1
    if o+1<cap: out[o++]=ch
```

这样中文不会被切在编码序列中间；真正的长度校验放在解码后：

| 字段 | 上限 | 校验 |
| --- | --- | --- |
| SSID | 32 字节 | 空 → 400；>32 → 提示“中文最多 10 个字” |
| 密码 | 64 字节 | 非空且 <8 → 提示至少 8 位；开放网络留空 |
| API/ASR/TTS | 95 字节 | 由 `pet_wifi_cfg_t` 定长字段约束 |
| 系统提示词 | 255 字节 | 同上 |

`save_error()` 返回 400 + 可读中文页面，不写 NVS。

### 7.3 为什么要做 hex 校验

`hex_nibble()` 对非法字符返回 -1。`form_get()` 仅在两位都合法时才解码 `%XX`，否则按普通字符处理；工牌照片的 `photohex` 则要求长度恰好 `2 * PET_BADGE_PHOTO_BYTES`（9600 字节 → 19200 字符）且每个字符都是 hex，否则整段丢弃，避免把脏数据写进 NVS。

---

## 8. `WIFI_PS_NONE`：省电模式为什么会拖垮语音上传

`pet_wifi_init()` 末尾：

```c
ESP_ERROR_CHECK(esp_wifi_set_ps(WIFI_PS_NONE));
```

ESP32 Wi-Fi 默认会在 DTIM 间隔进入 modem sleep。对“整段大文件一次发完”的请求影响不大，但语音上传是**慢速细流**：每 4096 B PCM 编码成 1024 B 就 `send()`，块与块之间有编码和 I2S 读取的空隙。省电模式会在空隙里让射频休眠，TCP 的 ACK/窗口更新被拖住，表现为：

- `send()` 频繁 `EAGAIN`；
- 上传中途“`http write short`”；
- 长连接被对端判定超时。

桌宠常供电，牺牲待机功耗换链路稳定是合理取舍。该设置对 AP 与 STA 同时生效。

---

## 9. 表单字段、NVS 与保存流程

### 9.1 字段表

| 表单 name | NVS key（namespace `petcfg`） | 结构体字段 | 默认值 |
| --- | --- | --- | --- |
| `ssid` | `ssid` | `ssid[33]` | 无（必填） |
| `pass` | `pass` | `pass[65]` | 空 |
| `api` | `api_url` | `api_url[96]` | `http://uk.frp.one:51520/v1` |
| `model` | `model` | `model[48]` | `qwen3.5:0.8b` |
| `sysp` | `sys_prompt` | `sys_prompt[256]` | 空 |
| `asr` | `asr_url` | `asr_url[96]` | `http://uk.frp.one:34336/asr` |
| `tts` | `tts_url` | `tts_url[96]` | `http://47.101.147.0:16666/tts` |
| `bname` / `btitle` / `photohex` | 工牌模块自己的 NVS | `pet_badge_*` | 空 |

默认值定义在 `pet_wifi.c` 顶部（`CFG_DEF_API` / `CFG_DEF_MODEL` / `CFG_DEF_ASR` / `CFG_DEF_TTS`），仅在 NVS 字段为空时回填。

**ASR 一次性迁移**：`cfg_load_all()` 读到 `asr_url` 含旧地址 `47.101.147.0` 时，会自动替换为 `CFG_DEF_ASR`，但保留用户已配的 Wi-Fi、模型、TTS 等参数。TTS 默认地址本身仍含 `47.101.147.0`，迁移条件只针对 `asr_url`，不会误改 TTS。

### 9.2 保存时序

```text
POST /save
  → 读 body 到 s_form_buf[22000]
  → form_get(ssid/pass) + 长度校验
  → form_get(api/model/sysp/asr/tts)
  → cfg_persist()：nvs_open(READWRITE) → 7 次 nvs_set_str → nvs_commit → nvs_close
  → 工牌字段（可选）：pet_badge_set_text / pet_badge_set_photo
  → 回 SAVE_OK_HTML（meta refresh 8s 回 /）
  → vTaskDelay(1500ms) 让 httpd 把响应发完
  → esp_restart()
```

内存策略：

- `s_form_buf` 22000 B 静态复用。表单最大约 20 KB（工牌照片 hex 占 19200 字符），因此不能按 2 KB 小缓冲处理。
- 门户假设单用户单连接（家庭网络场景），无并发竞争。
- `json_append()` 全程把长度限制在 `cap - 1`，避免 `snprintf` 返回值累加导致 `size_t` 下溢越界。

### 9.3 扫描与测试接口

`/scan`：

- `esp_wifi_scan_start(&cfg, true)` 同步主动扫描，`show_hidden = false`；
- 结果放静态 `s_scan_aps[16]`，按 RSSI 插入排序（强 → 弱）；
- `bars` 阈值：`rssi > -60 → 3`、`> -75 → 2`、否则 1；
- JSON 缓冲 2048 B，超出即截断。

`/test`：

- `httpd_req_get_url_query_str()` + `httpd_query_key_value()` 只做原样拷贝、**不做 URL 解码**；
- 前端用 `encodeURIComponent`，因此必须自己 `url_decode(api)`，否则设备拿到 `http%3A%2F%2F...`，DNS 必然失败；
- 调用 `pet_chat_probe()`，依次尝试 Ollama 原生 `/api/tags` 与 OpenAI 兼容 `/v1/models`。

### 9.4 frp 隧道：优先 TCP，不要用被拦截的 HTTP 隧道

ASR 服务常通过 frp 暴露到公网。实践中的坑：

- **ChmlFrp 的 HTTP 隧道会被“域名备案过白”策略拦截**：设备请求先收到 302 跳转，再变成 403，表现为“服务明明在跑，设备却识别失败 / 返回非 200”；
- 应使用 **TCP 隧道**（如 `uk.frp.one:34336` 映射到本地 `asr_server.py` 端口），设备直接 `http://host:port/asr` 访问，不经过域名过白；
- 若必须用 HTTP 隧道，需要先完成域名备案/过白，并确认隧道不会改写或拦截路径与请求头。

设备侧 URL 缓冲只有 96 字节，穿透地址（含 `?t=<token>`）务必 ≤95 字符。

---

## 10. 常见故障对照

| 现象 | 可能原因 | 排查点 |
| --- | --- | --- |
| 连上热点但页面打不开 | STA 重连扫描抢射频 / AP 用了 HT / 手机判定无 Internet | 看日志 `portal client online, delay sta retry`；确认 11b/g 与探测路由 |
| Wi-Fi 已连接但 Ollama 不通 | 默认 netif 是 AP / API 填了 `127.0.0.1` | 确认 `default netif -> STA` 日志；API 填 PC 局域网 IP |
| 保存后连不上，SSID 是乱码 | 中文 SSID 先截断后解码 | 检查 `save: ssid='...'` 的 hexdump；确认 `form_get` 顺序 |
| 配置页加载 16 s 超时 | AP 处于 HT 模式 | 确认 `esp_wifi_set_protocol(..., 11B|11G)` 已生效 |
| 语音上传一半中断 | STA 省电休眠 | 确认 `esp_wifi_set_ps(WIFI_PS_NONE)` |

---

## 延伸阅读

- [05 · 语音采集与 ADPCM 编码](./05-语音采集与ADPCM编码.md) —— 语音上传如何复用同一套 STA 网络与原始 socket。
- [06 · 大模型对话与 TTS 流式播放](./06-大模型对话与TTS流式播放.md) —— `/test` 探测到的模型如何被对话链路使用。
- [项目技术汇总](../PROJECT_TECHNICAL_SUMMARY.md) —— 硬件引脚、BSP 边界与整体启动流程。
