# FoloToy AI Passport 桌宠固件技术文档汇总

## 文档说明

本文是对本仓库现有技术文档与源码的**汇总性说明**，不是新的权威事实源。发生冲突时，按仓库约定的优先级判断：

```text
产品规格 / 实测结果
    > components/bsp/include/bsp_pins.h
    > BSP 公开头文件与实现
    > docs/hardware-design/AI_HARDWARE_DEVELOPMENT_GUIDE.md
    > README 与示例应用
```

- 汇总对象：当前工作树 `feature/coopanion-pet` 分支上的「Coopanion 桌宠 v3」固件。
- 主要来源：`docs/README.zh_CN.md`、`docs/development/**`、`docs/hardware-design/**`、`docs/brand/**`、`docs/contribution/**`、`AGENTS.md`，以及 `main/`、`components/bsp/`、`tools/`、`sdkconfig.defaults`、`partitions.csv` 的实际代码。
- **`docs/reference/**` 是第三方移植案例与社区经验档案，本文未逐篇展开**，仅在第 13 节说明其存在与用途。
- 本文记录的是「文档描述」与「源码实现」的并集；两者存在版本差异时以源码为准，并在第 13 节列出主要差异与待确认点。
- 文中出现的数字、常量、文件名、函数名均来自实际文件，未做推测性补全。

---

## 1. 项目概述

### 1.1 是什么

本固件是一个运行在 FoloToy AI Passport 硬件上的**桌面宠物应用（Coopanion 桌宠 v3）**，核心能力包括：

- 240×320 竖屏上的场景化桌宠渲染：4 套场景背景、2 个形象、6 种姿态、自动走动与眨眼。
- 三键两级中文菜单：场景、对话、设置、游戏、工牌、更多。
- Wi-Fi 配网与配置门户：设备开热点，手机浏览器访问 `http://192.168.4.1` 填写 Wi-Fi、大模型、ASR、TTS 与工牌资料。
- 语音对话链路：按住 UP 录音 → 设备端 ADPCM 压缩 → ASR 服务转写 → Ollama 兼容大模型 → 回复上屏 → 可选 TTS 播报。
- 养成小游戏与工牌展示：等级、心情、活力、经验、金币；姓名、头衔、60×80 RGB565 照片。
- 掉电持久化：Wi-Fi/服务配置、形象偏好、养成数值、工牌资料分别存 NVS。

### 1.2 目标硬件与定位

| 项 | 值 |
| --- | --- |
| MCU | ESP32-C3，RISC-V 单核，160 MHz |
| Flash | 8 MB |
| PSRAM | 无 |
| 屏幕 | ST7789P3，240×320，RGB565，竖屏 |
| 输入 | UP / DOWN / OK 三键，共用一个 ADC 引脚 |
| 音频 | ES8311 codec，I2S0 全双工 |
| 电池 | 500 mAh 锂电 + CW2017 电量计 |
| 形态 | 可穿戴、透明外壳，60×95×8.5 mm，约 50 g |

产品定位是**开放式可穿戴 AI 智能体**：可佩戴、可安装玩法、可由用户重新定义。本桌宠是其中一个派生应用，不是上游 `main` 的硬件测试基线。

### 1.3 与上游基线的关系（一句话）

BSP（`components/bsp`）与非 UI 逻辑可复用；页面、菜单、状态机、动画与业务任务属于本应用，已在 `main/` 中重新设计实现，未沿用基线的 `demo_*` 测试菜单或 `ui_pixel` 界面外壳。

---

## 2. 硬件与规格

### 2.1 产品规格

来源：`docs/hardware-design/specifications.zh_CN.md`。

| 项目 | 规格 |
| --- | --- |
| 形态 | 可穿戴、透明外壳 |
| 尺寸 / 重量 | 60 × 95 × 8.5 mm / 50 g |
| MCU | ESP32-C3，8 MB Flash，无 PSRAM |
| 显示 | ST7789P3，240 × 320 彩色 TFT，RGB565 |
| 无线 | 2.4 GHz Wi-Fi 802.11 b/g/n；Bluetooth 5 LE |
| NFC | 被动 NTAG213，支持普通 NDEF 读写 |
| 功能输入 | 上、下、确定三枚按键，经 GPIO0 ADC 电阻梯接入 |
| 电源输入 | 独立硬件电源键 |
| 电源行为 | 按住电源键 0.5 秒开机、约 2 秒关机；自动息屏后按功能键唤醒 |
| 音频 | 内置麦克风与扬声器，ES8311 codec |
| 充电 | USB Type-C 2.0，5 V 输入 |
| 电池 | 内置 500 mAh 可充电锂电池，CW2017 电量计 |
| 其他 | 专属二维码 fallback |

### 2.2 引脚与总线（以 `bsp_pins.h` 为准）

| GPIO | 功能 | 说明 |
| ---: | --- | --- |
| 0 | 三键公共 ADC 节点（ADC1_CH0） | 外部 10 kΩ 上拉到 3.3 V；也是深睡按键唤醒脚 |
| 1 | LCD CS | ST7789P3 片选 |
| 2 | I2S DOUT | MCU → ES8311，播放 |
| 3 | I2S WS | I2S 帧同步 |
| 4 | I2S DIN | ES8311 → MCU，录音 |
| 5 | I2S BCLK | 位时钟 |
| 6 | I2S MCLK | codec 主时钟 |
| 7 | I2C SCL | ES8311 与 CW2017 共用 I2C0 |
| 8 | LCD SCLK | SPI2，80 MHz，mode 0 |
| 9 | LCD MOSI | 仅输出，无 MISO |
| 10 | I2C SDA | 双向开漏 |
| 18/19 | USB Serial/JTAG | 控制台，不建议改作普通 GPIO |
| 20 | LCD DC | 命令/数据选择 |
| 21 | LCD 背光 PWM | LEDC 5 kHz / 10 bit；与 UART0 默认 TX 冲突 |

关键参数：

- `BSP_LCD_W=240`、`BSP_LCD_H=320`、`BSP_LCD_SPI_HOST=SPI2_HOST`、`BSP_LCD_PCLK_HZ=80 MHz`。
- LCD 复位脚 `BSP_LCD_RST=-1`，走 `esp_lcd_panel_reset()` 的软复位。
- `BSP_LCD_INVERT_COLOR=1`：本屏出厂需要反色，换屏出现负片时才改为 0。
- 功放使能 `BSP_I2S_PA_CTRL=-1`：板上常通，MCU 不控制。
- I2C 地址：ES8311 `0x18`，CW2017 `0x63`。

### 2.3 三键 ADC 分压

电路：3.3 V → 外部 10 kΩ 上拉 → ADC 节点（GPIO0）→ 按键 → 分压电阻 → GND。

| 按键 | 分压电阻 | 理论电压 | 固件窗口 |
| --- | ---: | ---: | --- |
| UP | 0 Ω | 0 mV | 0 ~ 150 mV |
| DOWN | 1 kΩ | ≈300 mV | 150 ~ 447 mV |
| OK | 2.2 kΩ | ≈595 mV | 447 ~ 1900 mV |
| 松开 | 无通路 | ≈3300 mV | ≥1900 mV 视为松开 |

相关常量（`bsp_pins.h`）：

- `BSP_BTN_SHORT_PRESS_MS=180`：单击判定窗口。
- `BSP_BTN_LONG_PRESS_MS=500`：长按触发时间，比 button 组件默认 1500 ms 更跟手。
- `BSP_BTN_CONFIRM_MS=40`、`BSP_BTN_HOLD_MS=120`：电压解码层的按键锁，用于吸收触点抖动扫过其他窗口的误判。
- 代价：按下事件晚约 40 ms、抬起晚约 120 ms 上报。
- 不能用内部上拉（约 45 kΩ，会把三档压到 0~154 mV 并温漂重叠）。

硬件限制：三键共用一个 ADC 引脚，**任意两键同按的电压不落在任何窗口**，因此不支持组合键。

### 2.4 显示、音频、电池的 BSP 事实

- 显示：SPI2、MOSI-only、80 MHz、mode 0、RGB565；LVGL 接入使用 `esp_lvgl_port`，单缓冲 40 行，`240 × 40 × 2 = 19,200 B`，约 19.2 KB 内部 RAM。
- 屏幕圆角：`BSP_LVGL_SCREEN_RADIUS=30`，LVGL 最终帧在半径外被涂黑。
- 音频：ES8311 通过共享 I2C0 控制，I2S0 全双工；`bsp_audio_set_format()` 在格式变化时先 close 再 open，避免「16 kHz 播完再播 8 kHz 仍用 16 kHz 时钟」的变调问题。
- 电池：CW2017 直接给 SOC%，读失败返回 `-1`；BSP 可缺省，UI 显示 `BAT --` 降级。
- 共享 I2C：`bsp_i2c` 独立持有总线句柄，ES8311 与 CW2017 都向它索取，禁止另建同端口总线。

---

## 3. 软件架构总览

### 3.1 分层

```text
main/                         应用层：页面、菜单、状态机、动画、业务任务、资源
  ├─ pet_state / pet_menu     纯逻辑，不依赖 ESP-IDF / LVGL，可 host test
  ├─ pet_ui / pet_scenes      页面与场景渲染
  ├─ pet_wifi / pet_chat      配网、LLM
  ├─ pet_voice / pet_tts      ASR、TTS
  ├─ pet_badge / pet_game     工牌、养成
  └─ pet_pref / pet_font      偏好持久化、中文字体

components/bsp/include/       稳定板级 API 与 bsp_pins.h 硬件事实
components/bsp/src/           GPIO、总线、显示、按键、音频、电池实现

Managed Components            lvgl 9.5.0 / esp_lvgl_port 2.9.0 /
                              espressif/button 4.2.0 / esp_codec_dev 1.6.2
```

### 3.2 任务与并发模型

| 执行体 | 创建位置 | 栈 / 优先级 | 职责 |
| --- | --- | ---: | --- |
| `app_main` | ESP-IDF | 默认 | 初始化 BSP、状态机、页面、开场、Wi-Fi、对话、语音、按键、任务 |
| `pet_input` | `main.c` | 4096 / 5 | 从队列取按键事件，推进菜单/对话状态，持锁刷新 UI |
| `pet_tick` | `main.c` | 3072 / 4 | 20 ms 周期推进眨眼与走动、空闲降背光、电量/Wi-Fi/养成轮询 |
| `pet_chat` | `pet_chat.c` | 8192 / 5 | 发 LLM HTTP 请求、解析回复；也在该任务里同步执行 TTS 播报 |
| `pet_voice` | `pet_voice.c` | 6144 / 5 | 录音、ADPCM 压缩、socket 上传、解析 ASR 结果 |
| LVGL 任务 | `esp_lvgl_port` | 组件默认 | 刷新显示；所有 LVGL 对象操作必须与之互斥 |
| button 组件任务 | `esp_timer` 共享任务 | 组件默认 | 按键事件回调 `on_key()`，只入队 |
| httpd 任务 | `esp_http_server` | 6144 | 配网门户请求处理 |
| `esp_event` 任务 | ESP-IDF | 默认 | Wi-Fi/IP 事件回调 |

并发不变式：

1. **LVGL 非线程安全**：任何不在 LVGL 任务中的 `lv_*` 调用，前后必须 `bsp_lvgl_lock()` / `bsp_lvgl_unlock()`。
2. **按键回调非阻塞**：`on_key()` 只做按键锁判断与 `xQueueSend(..., 0)`，绝不访问 LVGL、绝不做 I/O。
3. **慢操作进工作任务**：录音、播放、HTTP、NVS 写都在对应任务上下文；TTS 复用 chat 任务栈，不新建任务。
4. **状态机单线程**：`pet_state_t` 不是线程安全的，按约定只在输入任务里改；渲染前用 `pet_state_snapshot()` 复制快照。
5. **深睡唤醒守卫**：`key_guard` 在 GPIO 唤醒后先吞掉按键动作，直到唤醒键松手或 10 s 超时；按键驱动启动后再用 `bsp_button_read_mv()` 同步一次物理电平，避免「驱动启动前已松手，守卫一直拦」的 bug。

### 3.3 启动流程

```text
app_main
  ├─ 读取唤醒原因；若 GPIO 唤醒则 key_guard_arm(10 s)
  ├─ bsp_i2c_init / bsp_i2c_scan
  ├─ bsp_audio_init（失败仅告警）
  ├─ bsp_display_init / bsp_lvgl_init（失败直接返回）
  ├─ bsp_battery_init（失败降级）
  ├─ pet_state_init → pet_pref_init（恢复上次形象）→ pet_menu_init
  ├─ pet_ui_create → 默认菜单 → pet_intro_play（约 2.5 s）
  ├─ wifi_bootstrap（init → start_portal → 等 STA 最多 10 s → 失败进配网）
  ├─ pet_game_init / pet_badge_init
  ├─ pet_chat_init → pet_chat_probe（模型自动发现）→ pet_voice_init
  ├─ 创建 input_queue / pet_input / pet_tick
  ├─ bsp_button_init(on_key) → key_guard 同步 → s_input_ready=true
  └─ pet_tts_init（最后初始化，堆不够就禁用播报）
```

---

## 4. 关键模块逐一说明

### 4.1 状态机与渲染（pet_state / pet_ui / pet_scenes / pet_assets / pet_intro）

#### pet_state（纯逻辑状态机）

- 文件：`main/pet_state.h`、`main/pet_state.c`。
- 职责：形象下标、姿态、眨眼相位、走动状态、朝向、步态相位；不 include 任何 ESP-IDF / LVGL 头文件。
- 数据结构：`pet_state_t`（可变状态）与 `pet_snapshot_t`（只读快照）。
- 关键常量：
  - 姿态 `pet_pose_t`：`IDLE / WAVE / NOD / HAPPY / SLEEP / TALK`，共 6 个。
  - `PET_BLINK_PERIOD_TICKS=150`（20 ms/tick 约 3 s 一次眨眼）、`PET_BLINK_ACTIVE_TICKS=12`（约 240 ms）。
  - `PET_WALK_RANGE=34` px、`PET_WALK_PHASE_TICKS=100`（2 s 走动）、`PET_PAUSE_PHASE_TICKS=50`（1 s 停顿）。
  - `PET_GAIT_SLOTS=20`、`PET_GAIT_SUBTICKS=4`，即 80 ms/帧、约 12.5 fps。
- 主要 API：`pet_state_init()`、`pet_state_tick()`、`pet_state_on_key()`、`pet_state_set_talk()`、`pet_state_snapshot()`、`pet_key_from_bsp()`。
- 运行上下文：输入任务修改状态；tick 任务每 20 ms 调用 `pet_state_tick()`；两者通过快照隔离。
- 按键语义（状态机层）：UP/DOWN 单击切换姿态，OK 单击循环形象，OK 长按开关睡眠；睡眠时忽略其他按键。
- 眨眼：半正弦查表 `s_blink_curve[12]`，`blink >= 128` 时撤下睁眼贴片，露出闭眼底图，实现零色差闪烁。

#### pet_ui（页面渲染）

- 文件：`main/pet_ui.h`、`main/pet_ui.c`。
- 屏幕分区（240×320）：
  - `y 0..28` 顶栏：Wi-Fi 三格 + 场景名 + 电池图标/百分比。
  - `y 28..200` 场景 + 角色：场景 240×172，角色舞台 166×166，居中偏移 `x=37`、`y=34`。
  - `y 200..320` 菜单区：一级 3×2 宫格 / 二级竖排列表 / 对话气泡。
- 一级宫格：单元格 70×48，间距 6 px，左右各留 8 px；二级列表 220×18，5 项步进 21 px，6 项收紧到 19 px。
- 字体：菜单、场景名、气泡、工牌统一使用 `pet_font_cjk`（`#define PET_FONT &pet_font_cjk`）；电池百分比使用 `lv_font_montserrat_14`。
- 主要 API：`pet_ui_create()`、`pet_ui_apply()`、`pet_ui_set_figure()`、`pet_ui_set_scene()`、`pet_ui_set_menu()`、`pet_ui_set_chat()`、`pet_ui_chat_scroll()`、`pet_ui_set_battery()`、`pet_ui_set_wifi()`、`pet_ui_show_badge()/hide_badge()`。
- 运行上下文：全部要求调用方持有 `bsp_lvgl_lock()`。
- 对话气泡：文本超过 `704 B` 时按 UTF-8 边界截断并补 `…`，避免 `lv_label_set_text` 大块 malloc 造成堆碎片；TTS 仍朗读完整文本。
- 走动渲染：腿/臂按 `gait_phase` 选预烘焙旋转帧（5 帧，索引 2 为中立），左腿与右臂反相，形成交替摆动；图源在 Flash，运行时零旋转开销。

#### pet_scenes / pet_assets（静态资源）

- `main/pet_scenes.h`：`PET_SCENE_COUNT=4`，`PET_SCENE_W=240`、`PET_SCENE_H=172`。
- `main/pet_scenes.c`：4 张 RGB565 场景，每张 `240×172×2 = 82,560 B`，共约 322.5 KiB，全部 `const` 编译进 Flash；场景名：温馨小屋、沙滩、酒店、小屋外观。
- `main/pet_assets.h`：`pet_part_t` 描述图层、舞台坐标、层序、眨眼分组、关节类型与 5 帧旋转图；`pet_figure_t` 描述一个「形象 × 朝向」组合。
- 实际导出：`pet_figure_kinds=2`（思语、老孙），`pet_figure_count=4`（2 形象 × 2 朝向），`pet_stage_w=166`。
- 渲染下标约定：`ui_index = kind * 2 + facing`，`facing=0` 朝右原图，`facing=1` 朝左镜像。
- 生成脚本：`tools/convert_pet_assets.py`（上游）与 `tools/gen_scenes_from_images.py`；文件头标注「自动生成，请勿手改」。

#### pet_intro（开场动画）

- 文件：`main/pet_intro.h`、`main/pet_intro.c`。
- 两种来源：
  1. 若存在 `pet_intro_frames.h`（`__has_include` 检测），播放 120×160 RGB565 视频帧，LVGL 2× 放大到 240×320。
  2. 否则播放内置程序化开场：深绿底 + 暖金线 + `AI Passport` + `桌宠启动中` + 进度条，约 2.5 s。
- `pet_intro_play()` 内部自取/自放 LVGL 锁，阻塞播完后自删覆盖层。

### 4.2 按键与两级菜单（bsp_button + pet_menu + main 派发）

#### BSP 按键层

- 文件：`components/bsp/include/bsp_button.h`、`bsp_button.c`（实现）。
- 枚举：`BSP_BTN_UP=0`、`BSP_BTN_DOWN=1`、`BSP_BTN_OK=2`。
- 事件：`BSP_BTN_PRESS`（按下瞬间）、`CLICK`（单击）、`DOUBLE`、`LONG`、`RELEASE`（抬起瞬间，加在末尾以保持旧值不变）。
- 主要 API：`bsp_button_init(cb, user)`、`bsp_button_read_mv()`、`bsp_button_prepare_deep_sleep()`、`bsp_button_glitch_count()`。
- 回调上下文：button 组件使用的共享 `esp_timer` 任务；只能入队，不能阻塞或访问 LVGL。
- 电压解码层带按键锁：空闲时新窗口需连续稳定 40 ms 才认作按下；锁定后换键需连续稳定 120 ms 才改判。

#### 菜单逻辑层

- 文件：`main/pet_menu.h`、`main/pet_menu.c`，纯逻辑，无 LVGL。
- 两级结构：
  - 一级 6 项：场景、对话、设置、游戏、工牌、更多。
  - 场景二级：温馨小屋 / 沙滩 / 酒店 / 小屋外观 / 返回。
  - 对话二级：立即对话 / 清空对话 / 系统提示词 / 返回。
  - 设置二级：Wi-Fi 状态 / 模型配置 / 动画开关 / 关于 / 返回。
  - 更多二级：切换形象 / 亮度调节 / 睡眠 / 重新配网 / 返回。
  - 游戏二级：状态 / 喂食 / 玩耍 / 返回。
  - 工牌二级：查看工牌 / 编辑资料 / 返回。
- 数据结构：`pet_menu_t`（level / cursor / anim_enabled / brightness_level）、`pet_menu_id_t`、`pet_menu_action_t`。
- 行为：`pet_menu_move()` 到头回绕；`pet_menu_enter()` 进入二级或返回动作；`pet_menu_back()` 返回上级。
- 注意：当前实现的 `pet_menu_back()` 直接回到 `PET_MENU_LEVEL_MAIN` 并把光标置 0，不恢复「进入前的光标」，与头文件注释「恢复进入前的光标」存在差异。

#### main 的事件派发

`main.c` 中 `input_task` 的处理顺序：

1. **UP 松开**：若 `pet_voice_ptt_active()`，调用 `pet_voice_ptt_stop()` 并显示「识别中...」。这一步在 `PET_KEY_NONE` 过滤之前，因为 `RELEASE` 没有对应的 `pet_key_t`。
2. 工牌覆盖层可见时：任意键关闭工牌并回到菜单。
3. 任意按键都算活动：清空空闲计时、恢复常用亮度、取消配网提示自动回菜单、`pet_game_apply(PET_GAME_KEY)`。
4. 全局快捷键：`PET_KEY_UP_LONG` → `start_conversation()`；`PET_KEY_DOWN_LONG` → `clear_conversation()`。
5. 对话气泡模式下，UP/DOWN 单击改为上下滚动气泡，不退出对话。
6. 菜单模式下，UP/DOWN 单击移动光标；OK 单击进入二级或执行动作；OK 长按在二级返回一级，在一级切换睡眠。

菜单动作 `handle_menu_action()` 的实际效果：

| 动作 | 行为 |
| --- | --- |
| 场景类 | `pet_ui_set_scene()`，顶栏场景名同步 |
| 立即对话 | 检查睡眠、Wi-Fi、TTS busy、chat ready，再走 PTT 或默认问候 |
| 清空对话 | `pet_chat_reset()` + 气泡提示 |
| 系统提示词 / 编辑工牌 | 提示到 `192.168.4.1` 修改 |
| Wi-Fi 状态 | 显示 RSSI 或「Wi-Fi 未连接」 |
| 模型配置 | 显示当前模型名 |
| 动画开关 | 切换 `anim_enabled` 并提示 |
| 亮度 | 40 / 65 / 85 / 100 四档循环 |
| 睡眠 | 触发 `PET_KEY_OK_LONG` 并重绘 |
| 重新配网 | `enter_provisioning(true)` |
| 游戏状态 / 喂食 / 玩耍 | 调用 `pet_game_apply()` 并显示中文状态 |
| 查看工牌 | `pet_ui_show_badge()` |
| 切换形象 | 状态机循环 kind → `pet_pref_set_figure()` → 重绘 |

### 4.3 Wi-Fi 与配网（pet_wifi）

- 文件：`main/pet_wifi.h`、`main/pet_wifi.c`。
- 运行模式：**APSTA 双模**。STA 后台重连，AP 热点常开待命；保存配置后重启生效。
- 关键设计：
  - 创建 AP netif 后，**显式把 STA 设回默认 netif**（`esp_netif_set_default_netif(sta_netif)`）。否则 APSTA 下后创建的 AP netif 会成为默认路由，出站 HTTP 被塞到 `192.168.4.x`，表现为「Wi-Fi 显示已连接却拉不到模型」。
  - `WIFI_PS_NONE`：关闭 STA 省电，避免语音流式上传在分块间隙被射频休眠拖停（`http write short`）。
  - AP 固定 20 MHz（`WIFI_BW_HT20`），协议只跑 11b/g（`WIFI_PROTOCOL_11B | WIFI_PROTOCOL_11G`），避免部分手机在 HT 下大量重传导致 DHCP/页面超时。
- 热点参数：
  - 名称 `AI-Passport-XXXX`（MAC 后四位 hex），开放网络，信道 6，最多 2 个连接。
  - 门户地址 `http://192.168.4.1`。
- NVS：命名空间 `petcfg`，键 `ssid/pass/api_url/model/sys_prompt/asr_url/tts_url`。
- 默认值（NVS 字段为空时应用）：
  - `api_url = http://uk.frp.one:51520/v1`
  - `model = qwen3.5:0.8b`
  - `asr_url = http://uk.frp.one:34336/asr`
  - `tts_url = http://47.101.147.0:16666/tts`
- 一次性迁移：若 `asr_url` 含旧地址 `47.101.147.0`，替换为新的 frp ASR 入口，保留用户已配的 Wi-Fi 与模型参数。
- SSID 处理：
  - 表单先解码再按 `cap` 截断。早期实现「先截断再解码」会把中文 SSID（一个汉字 9 个 URL 编码字节）切在 `%E9%AB` 中间，解出乱码，导致永远连不上。
  - 保存前校验：SSID 非空、≤32 字节（中文最多 10 个字）、密码 ≤64 字节、非空密码至少 8 位。
- 重连退避：
  - 前 4 次 `2/4/8/16 s`，之后固定 30 s。
  - `WIFI_EVENT_AP_STACONNECTED` 时停掉待执行的 STA 重连定时器；`sta_retry_cb()` 发现热点有客户端在线时再推迟 30 s，避免扫描让 AP 暂停发页约 2 秒。
  - `WIFI_EVENT_AP_STADISCONNECTED` 且 STA 未连接时，5 s 后恢复重连。
- 手动配网：`pet_wifi_pause_sta()` 置 `s_sta_paused=true`、停定时器、`esp_wifi_disconnect()`，把射频完整让给 AP；保存后重启恢复。
- 配网期间 `main` 冻结桌宠动画（`s_provisioning`），避免每 tick 重绘在单核 C3 上饿死 httpd。
- 启动等待：`wifi_bootstrap()` 最多等 STA 10 s；失败或从未配置则进入配网模式。

### 4.4 语音对话链路（pet_voice / pet_chat / pet_tts）

整体链路：

```text
UP 长按
  └─ pet_voice_ptt_start() → 录音 8 kHz/16bit/mono
       └─ IMA ADPCM 4:1 压缩 → 原始 socket POST /asr
            └─ ASR 服务返回 {"text":"..."}
                 └─ on_voice_result() → 气泡显示识别文本
                      └─ pet_chat_submit() → POST /v1/chat/completions
                           └─ on_chat_reply() → 气泡显示回复
                                └─ pet_tts_speak() → POST /tts → 流式 PCM 播放
```

#### pet_voice（ASR 上传）

- 文件：`main/pet_voice.h`、`main/pet_voice.c`。
- 录音参数：`VOICE_HZ=8000`、16 bit、单声道；PTT 上限 `VOICE_PTT_MS=1500`。
- 缓冲：最大 `24000 B` PCM，压缩后 `6000 B` ADPCM；流式分块 `4096 B` PCM → `1024 B` ADPCM，不整段缓存。
- 压缩：标准 IMA ADPCM，4 bit/sample，89 项步长表与 16 项索引调整表；`adpcm_encode_chunk()` 每字节装两个采样。
- 上传：
  - 使用 lwIP 原始 socket，而非 `esp_http_client`。原因是「声明 Content-Length + 多次流式 write」在本板复现出第 1 块后卡在 connecting。
  - `tcp_connect()`：非阻塞 `connect()` + `select()` 限时 `VOICE_CONNECT_MS=8000`；成功后恢复阻塞并设置 `SO_SNDTIMEO/SO_RCVTIMEO=10 s`。
  - `sock_send_all()`：`EAGAIN` 不立即放弃，连续 3 次无进展才判失败；有字节推进就重置停滞计数。
  - 请求：`POST <path> HTTP/1.0`，头包含 `Content-Type: application/octet-stream`、`X-Codec: adpcm`、`X-Sample-Rate: 8000`、`X-Bits: 16`、`X-Channels: 1`、`Content-Length`、`Connection: close`。
  - 松手：`pet_voice_ptt_stop()` 置 `s_ptt_stop`，录音循环在下一个分块结束，并用静音补齐到声明的 ADPCM 长度，保证报文完整。
  - 响应：静态 `s_resp[512]`，读到 EOF；解析状态码与 `\r\n\r\n` 后的 body；`cJSON_ParseWithLength` 取 `text` 字段。
- 启动探测：`voice_task` 启动时把 `asr_url` 的最后一段替换为 `health`，用 `esp_http_client` GET 一次，日志区分「连不上」与「上传失败」。
- 运行上下文：`pet_voice` 任务；回调 `on_voice_result()` 在 voice 任务上下文，碰 LVGL 前自行加锁。
- 结果为空或失败：`s_cb(NULL)`，`main` 显示「没听清，再试一次？」。

#### pet_chat（LLM）

- 文件：`main/pet_chat.h`、`main/pet_chat.c`。
- 队列模型：`pet_chat_submit()` 非阻塞，忙时丢弃并返回 false；输入截断 `CHAT_TEXT_MAX=384` 字节。
- 请求构造：
  - `POST <base>/v1/chat/completions`，`Content-Type: application/json`，`HTTP/1.0` + `Connection: close`。
  - `model`、`stream=false`、`max_tokens=768`、`reasoning_effort="none"`、`temperature=0.8`。
  - 可选 `system` 消息 + 最近 `CHAT_HIST_PAIRS=2` 组问答 + 当前用户输入。
- 地址规范化：`normalize_base_url()` 去掉尾部 `/` 与 `/v1`，因此配置页填 `http://host:11434/v1` 或裸根地址都能正确拼出 `/v1/chat/completions` 与 `/api/tags`。
- 解析兼容：
  1. OpenAI 兼容 `choices[0].message.content`
  2. Ollama `/api/chat` 的 `message.content`
  3. `reasoning_content` / `reasoning`（thinking 模型 content 为空时回退）
  4. `choices[0].text`
  5. Ollama `/api/generate` 的 `response`
- 缓冲与栈：`s_req_json[4096]`、`s_resp_buf[3072]`、历史 `2 × (384+384)`、任务栈 8192；cJSON 只在请求瞬间动态分配，解析后立即释放。
- 超时：连接 10 s，发送 10 s，接收 45 s（等模型思考/首 token）。
- 模型探测 `pet_chat_probe()`：
  - 先 GET `<base>/api/tags`（Ollama 原生），失败再 GET `<base>/v1/models`（OpenAI 兼容）。
  - 探测缓冲 `s_probe_buf[12288]`，与对话主链路分离，避免配网页 `/test` 与正在进行的对话并发复用。
  - 解析 `models[].name` 或 `data[].id`；cJSON 失败时用字符串扫描 `"name"` / `"id"` 兜底。
  - 推荐模型优先级：用户已填 > 精确匹配默认模型 > 名称含 `qwen3.5` > 第一个。
- 启动时自动发现：`app_main` 先 `pet_chat_init()`，再 `pet_chat_probe()`；若用户没填模型或填的模型不在服务端，则 `pet_chat_set_model()` 纠正为探测结果。
- 清空历史：`pet_chat_reset()` 置 `s_pending_reset`，chat 任务被唤醒后先清历史，**继续处理本条消息**（早期版本直接 `continue`，导致「清空后第一句被吞」）。
- 运行上下文：`pet_chat` 任务；回调 `on_chat_reply()` 在 chat 任务上下文。

#### pet_tts（TTS 播报）

- 文件：`main/pet_tts.h`、`main/pet_tts.c`。
- 设计：**同步阻塞**，直接在调用者（chat 任务）栈上执行 HTTP 与播放，不创建任务、不分配大缓冲。原因是完整启动后空闲堆可能低至约 8 KB，不足以再建 6 KB+ 栈任务。
- 协议：`POST <tts_url>`，`Content-Type: text/plain; charset=utf-8`，body 为 UTF-8 纯文本；文本按 UTF-8 安全截断到 `TTS_MAX_TEXT_BYTES=900`（仓库 `tts_server.py` 还会再截到 300 字符）。
- 响应：逐字节读头直到 `\r\n\r\n`；状态码必须 200；`X-Sample-Rate` 缺省 16000；支持 `Transfer-Encoding: chunked`。
- 播放：`TTS_READ_CHUNK=1024` 静态缓冲，边收边 `bsp_audio_write()`；音量 `TTS_VOLUME=80`；播放前 `bsp_audio_set_format(rate, 16, 1)`。
- 互斥：`s_busy` 与 `pet_tts_busy()`；`start_conversation()` 在 TTS 播报时拒绝发起新对话，避免与录音抢 `bsp_audio`。
- 调用约束：调用前必须已释放 LVGL 锁；不可从 LVGL 回调直接调用。
- 失败降级：未配置地址时 `pet_tts_ready()` 返回 false，`pet_tts_speak()` 直接返回 false，不影响文字对话。

### 4.5 工牌系统（pet_badge）

- 文件：`main/pet_badge.h`、`main/pet_badge.c`。
- NVS：命名空间 `petbadge`，键 `name`、`title`、`photo`（blob）；旧版 `dept`、`id` 读取用于兼容并在保存时擦除。
- 数据结构：`pet_badge_t { name[32]; title[48]; has_photo; photo[9600]; }`。
- 照片规格：`PET_BADGE_PHOTO_W=60`、`H=80`，3:4 竖版，RGB565 小端，`60×80×2 = 9600 B`。
- 上传路径：配网页第 3 区选择图片 → 浏览器 canvas 按 `Math.max(60/w, 80/h)` 等比缩放并居中裁切 → 转 RGB565 hex（19200 字符）→ 放入隐藏字段 `photohex` → POST `/save` → 设备校验长度恰好 `2 × 9600` 后 `pet_badge_set_photo()`。
- UI 布局（`pet_ui_show_badge()`）：
  - 全屏覆盖层，深墨绿顶栏 + 2 px 金线。
  - 米白圆角卡片，左侧 3:4 照片框 88×116（位于卡片内 `12,42`），`lv_image_set_scale(img, 358)`，即 358/256 ≈ 1.40×。
  - 右侧信息列 `x=106`、宽 92：姓名最多两行（40 px 定高框，`LV_LABEL_LONG_DOT` 省略号截断），头衔多行（88 px 定高框）。
  - 底部「按任意键返回」。
- 静态缓冲：`s_badge_copy`（含 9600 B 照片，避免栈爆）与 `s_badge_dsc`。
- 默认资料：姓名「桌宠主人」，头衔「AI Passport 用户」。
- 运行上下文：`pet_badge_get()` 内部拷贝约 10 KB，建议调用方使用静态/全局缓冲；UI 构造 `lv_image_dsc_t` 时不拷贝照片。

### 4.6 养成与偏好持久化（pet_game / pet_pref）

#### pet_game

- 文件：`main/pet_game.h`、`main/pet_game.c`。
- NVS：命名空间 `petgame`，键 `level/mood/energy/exp/coins`。
- 默认值：`level=1`、`mood=70`、`energy=80`、`exp=0`、`coins=10`。
- 动作与数值：

| 动作 | 变化 |
| --- | --- |
| `PET_GAME_KEY` 按键互动 | 经验 +1、心情 +1、活力 -1 |
| `PET_GAME_CHAT` 完成对话 | 经验 +5、心情 +3、活力 -3 |
| `PET_GAME_FEED` 喂食 | 金币 ≥5 时：活力 +15、心情 +2、金币 -5；金币不足：心情 -2 |
| `PET_GAME_PLAY` 玩耍 | 心情 +10、活力 -8、经验 +3、金币 +2 |

- 经验满 100 自动升级：经验减 100、等级 +1（上限 99）、金币 +10、心情 +10，并置 `s_level_up` 供 UI 提示。
- `pet_game_tick()` 每 10 s 调用一次，心情/活力各 -1；睡眠时不调用。
- 每次变化立即写 NVS（`persist()`），数值均为 `u8/u16`，零堆分配。

#### pet_pref

- 文件：`main/pet_pref.h`、`main/pet_pref.c`。
- NVS：命名空间 `petpref`，键 `figure`（blob，1 字节）。
- 只存当前形象 kind；与 `petcfg` 分开，避免配网表单保存时把外观重置。
- **已修的坑**：`pet_pref_init()` 在 `app_main` 中早于 `pet_wifi_init()` 调用，而 NVS 真正初始化在后者。早期直接 `nvs_open()` 会失败，导致读不到上次形象、每次开机回到默认。现在 `pet_pref_init()` 主动调用 `nvs_flash_init()`（重复初始化安全），并在遇到 `NO_FREE_PAGES` / `NEW_VERSION_FOUND` 时擦除重来。
- 越界保护：`pet_pref_set_figure()` 会 clamp 到 `pet_pref_init()` 记录的可用 kind 数。

### 4.7 中文字库（pet_font_cjk）

- 文件：`main/pet_font.h`、`main/pet_font_cjk.c`（自动生成）、`tools/font/charset.txt`。
- 根因：LVGL 内置 `lv_font_source_han_sans_sc_16_cjk` 是精选子集，「未/联/网/贤/达/沙/滩/酒/店」等文案用字不在字库，显示为方框。
- 生成方式：
  - 用 `lv_font_conv` 从 `simhei.ttf`（黑体）生成，16 px、4 bpp、无压缩、`--format lvgl`。
  - 字符集 = 804 个 UI 文案汉字 + ASCII `0x20-0x7f` + 中文标点；常量数据编译进 Flash，约 704 KB，运行时零解压、零 RAM 占用。
  - 生成命令直接记录在 `pet_font_cjk.c` 文件头，包含完整 `--symbols` 列表与输出路径。
- 字体选择：`pet_ui.c` 中 `#define PET_FONT &pet_font_cjk`，菜单、场景名、气泡、工牌标签显式设置该字体；电池百分比仍用 Montserrat 14。
- 缺字表现：LVGL 默认 `CONFIG_LV_USE_FONT_PLACEHOLDER=y`，缺字显示为方框/占位符，不会自动回退到完整字库。
- 静态检查：`./tools/validate.sh --static` 会运行 `tools/check_glyphs.py`，从生成字体的 `lv_font_fmt_txt_cmap_t` 表读取实际码点，扫描 `main/` 字符串字面量、`#define`、`snprintf` 格式串，发现字体外非 ASCII 字符时按 `文件:行号: U+XXXX` 报错。
- 动态文本：工牌姓名/头衔、未来网络下发文本不在固定子集内，必须补字并重新生成，不能假设固定菜单字体支持任意中文。

---

## 5. 配置与存储

### 5.1 NVS 命名空间与键

| 命名空间 | 键 | 类型 | 说明 |
| --- | --- | --- | --- |
| `petcfg` | `ssid` | str | Wi-Fi 名，≤32 字节 |
| `petcfg` | `pass` | str | Wi-Fi 密码，≤64 字节；开放网络为空 |
| `petcfg` | `api_url` | str | Ollama/OpenAI 兼容端点，含或不含 `/v1` 均可 |
| `petcfg` | `model` | str | 模型名，可空（空则用默认/探测结果） |
| `petcfg` | `sys_prompt` | str | 系统提示词（人设），可空 |
| `petcfg` | `asr_url` | str | 语音识别地址，可空 |
| `petcfg` | `tts_url` | str | 语音合成地址，可空 |
| `petpref` | `figure` | blob(1) | 当前形象 kind |
| `petbadge` | `name` / `title` | str | 工牌姓名 32 / 头衔 48 |
| `petbadge` | `photo` | blob(9600) | 60×80 RGB565 照片 |
| `petgame` | `level/mood/energy/exp` | u8 | 养成数值 |
| `petgame` | `coins` | u16 | 金币 |

### 5.2 默认值与配置页字段

配网页字段（`PORTAL_HTML`）与 NVS 键的映射：

| 表单字段 | NVS 键 | 约束 |
| --- | --- | --- |
| `ssid` | `petcfg/ssid` | 必填，≤32 字节 |
| `pass` | `petcfg/pass` | ≤64 字节，非空时 ≥8 位 |
| `api` | `petcfg/api_url` | ≤95 字符 |
| `model` | `petcfg/model` | ≤47 字符 |
| `sysp` | `petcfg/sys_prompt` | ≤255 字符 |
| `asr` | `petcfg/asr_url` | ≤95 字符 |
| `tts` | `petcfg/tts_url` | ≤95 字符 |
| `bname` | `petbadge/name` | ≤31 字符 |
| `btitle` | `petbadge/title` | ≤47 字符 |
| `photohex` | `petbadge/photo` | 19200 个 hex 字符 = 9600 B |

默认值只在 `petcfg` 对应字段为空时应用；用户改过之后以 NVS 为准。密码以明文存 NVS，配网热点为开放网络，适合家庭/可信环境；公网暴露需自行加鉴权与 HTTPS。

---

## 6. 网络接口与协议

### 6.1 设备作为客户端

#### ASR（`pet_voice` → ASR 服务）

```http
POST /asr HTTP/1.0
Host: <host>:<port>
Content-Type: application/octet-stream
X-Codec: adpcm
X-Sample-Rate: 8000
X-Bits: 16
X-Channels: 1
Content-Length: <6000>

<IMA ADPCM 字节流>
```

- 成功：HTTP 200 + `{"text":"识别文本"}`；`text` 为空视为失败。
- 失败：连接超时 8 s、发送/接收 10 s、非 200、JSON 解析失败均回调 `NULL`。
- 设备 URL 缓冲 96 字符，公网地址（含 token）需 ≤95 字符。
- 设备侧超时约 20 s 量级（文档口径），服务端必须在超时内返回。

#### LLM（`pet_chat` → Ollama/OpenAI 兼容）

```http
POST /v1/chat/completions HTTP/1.0
Host: <host>:<port>
Content-Type: application/json
Accept: application/json
Content-Length: <n>
Connection: close

{"model":"qwen3.5:0.8b","stream":false,"max_tokens":768,
 "reasoning_effort":"none","temperature":0.8,
 "messages":[{"role":"system","content":"..."},
             {"role":"user","content":"..."}]}
```

- 成功：HTTP 200 + JSON；按第 4.4 节的回退链提取回复。
- 失败：HTTP 非 200、连接失败、解析失败均回调中文错误提示。
- 探测：`GET <base>/api/tags` 或 `GET <base>/v1/models`。

#### TTS（`pet_tts` → TTS 服务）

```http
POST /tts HTTP/1.0
Host: <host>:<port>
Content-Type: text/plain; charset=utf-8
Content-Length: <n>
Connection: close

<UTF-8 文本，≤900 字节>
```

- 成功：HTTP 200 + 裸 PCM（s16le），响应头 `X-Sample-Rate`（缺省 16000）、`X-Bits`、`X-Channels`；支持 chunked。
- 设备边收边播，单块 1024 B，音量 80。

### 6.2 配网门户 HTTP 端点

`pet_wifi_start_portal()` 注册以下路由（`max_uri_handlers=16`，实际 11 条）：

| 路径 | 方法 | 作用 |
| --- | --- | --- |
| `/` | ANY | 配置主页（HTML，`Cache-Control: no-store`） |
| `/save` | ANY | 保存表单；非 POST 返回 303 回首页 |
| `/scan` | GET | 同步扫描 Wi-Fi，按 RSSI 降序返回 JSON |
| `/test?api=...` | GET | 设备主动探测 Ollama 模型列表 |
| `/cfg` | GET | 返回当前配置 JSON，前端预填表单 |
| `/generate_204` | GET | Android 联网探测，返回 204 |
| `/gen_204` | GET | 同上 |
| `/hotspot-detect.html` | GET | iOS 探测，返回 `Success` |
| `/connecttest.txt` | GET | Windows 探测，返回 `Microsoft Connect Test` |
| `/ncsi.txt` | GET | Windows NCSI 探测 |
| `/favicon.ico` | GET | 返回 204，避免噪音 |

门户配置：

- `max_open_sockets=3`、`max_uri_handlers=16`、`lru_purge_enable=true`、`keep_alive_enable=false`、`stack_size=6144`、收发超时 8 s。
- POST 缓冲 `FORM_BUF_SIZE=22000` 静态复用；照片 hex 占 19200 字符。
- 保存流程：解析 → 校验 → 写 `petcfg` → 写工牌（失败不影响 Wi-Fi）→ 回 HTML → 延时 1.5 s → `esp_restart()`。

### 6.3 服务端工具

`tools/asr_server.py`：

- `GET /health`：返回 `{"ok":true,"engine":...,"model":...,...}`，用于设备启动探测。
- `POST /asr`：读取 `Content-Length`（上限 `64 KB`），按 `X-Sample-Rate/X-Bits/X-Channels` 组装 WAV；引擎三选一：
  - `tencent`（默认）：腾讯云一句话识别 `SentenceRecognition`，TC3-HMAC-SHA256 签名，8 kHz 走 `8k_zh`。
  - `whisper`：本地 faster-whisper（tiny/base/small）。
  - `echo`：联调回显，不装模型。
- 并发：`BUSY=Semaphore(1)`，第二个请求直接 503 `{"text":"","error":"busy, try again"}`。
- 鉴权：仅支持 URL query `?t=<token>`，设备不发鉴权头。
- 响应：成功 `200 {"text":"..."}`，异常 `500 {"text":"","error":"..."}`。

`tools/tts_server.py`：

- `POST /tts?t=<token>`，body 为 UTF-8 纯文本（服务端 `MAX_TEXT=300`），返回 200 + 裸 PCM，头 `X-Sample-Rate/X-Bits/X-Channels`，4 KB 分块流式发送。
- 引擎：`edge`（微软 Edge TTS，默认）或 `echo`（1 kHz 正弦占位）。
- 另有 `GET /health` 自检端点。
- 依赖：`edge-tts` 与 `ffmpeg`。

> 协议一致性提醒：`pet_voice.c` 实际上传的是 **ADPCM** 并带 `X-Codec: adpcm`；而仓库内 `tools/asr_server.py` 当前按「裸 PCM」读取并直接送识别，没有 ADPCM 解码逻辑（全文搜索无 `adpcm`）。若设备日志显示识别乱码/失败，应优先核对实际部署的服务端是否支持 `X-Codec: adpcm`。这是本文发现的最重要待确认点之一。

---

## 7. 构建、烧录、测试

### 7.1 环境

- ESP-IDF **5.5.3**（`idf.py --version` 必须输出该版本）。
- 目标 `esp32c3`，8 MB Flash，无 PSRAM。
- Managed Components（`components/bsp/idf_component.yml`，`dependencies.lock` 锁定）：
  - `lvgl/lvgl ^9.5.0` → 实际 9.5.0
  - `espressif/esp_lvgl_port 2.9.0`
  - `espressif/button 4.2.0`
  - `espressif/esp_codec_dev 1.6.2`
- 控制台使用 USB Serial/JTAG（GPIO18/19），不用 UART0（默认 TX=GPIO21 与背光冲突）。

### 7.2 常用命令

```bash
source <ESP-IDF-v5.5.3-路径>/export.sh
idf.py --version                 # 必须输出 ESP-IDF v5.5.3
idf.py set-target esp32c3        # 全新 checkout / 切 target 后执行
idf.py build                     # 增量编译
idf.py -p <PORT> flash monitor   # 增量烧录 + 串口日志
```

`tools/_serial_monitor.py` 是一个本地临时串口记录脚本（硬编码 `COM5`、115200、240 s，打开后拉低 DTR/RTS 避免复位，日志写入 `device_dialog_test.log`），日常调试优先使用 `idf.py monitor`。

统一验证入口：

```bash
./tools/validate.sh --static     # 仓库检查 + 字形覆盖 + workflow + 敏感信息 + host tests
./tools/validate.sh --firmware   # ESP-IDF 构建 + merge-bin + 偏移/分区/内容校验
./tools/validate.sh              # 完整门禁
```

- `--firmware` 在隔离临时目录中构建，不读取/覆盖开发者根目录 `sdkconfig`。
- 成功后产出 `build/FoloToy-AI-Passport-full.bin`，并把匹配的 ELF/MAP/bootloader/分区表/flash_args 归档到 `build/firmware/<sha256>/`。
- `python3 tools/archive_firmware.py verify <dir>` 可在不重建的情况下复验归档。
- 加速重复编译：`idf.py --ccache build` 或 `export IDF_CCACHE_ENABLE=1`。

### 7.3 烧录方式与 NVS 保留

| 场景 | 命令 | NVS |
| --- | --- | --- |
| 日常增量开发，保留已有配置 | `idf.py -p <PORT> app-flash` | 保留（只写 app 分区） |
| 常规分段烧录 | `idf.py -p <PORT> flash` | 通常保留；不要 `erase-flash` |
| 空白设备 / 有意完整刷新 | `esptool.py --chip esp32c3 write_flash 0x0 build/FoloToy-AI-Passport-full.bin` | 合并镜像会填充空隙，**可能重置 NVS/PHY** |

示例（PowerShell）：

```powershell
python -m esptool --chip esp32c3 -b 460800 --before default_reset --after hard_reset `
  write_flash 0x0 build\FoloToy-AI-Passport-full.bin
```

烧录前无需备份原固件；但这不代表用户数据一定保留。需要保留 NVS 设置时使用 `app-flash` / 分段 `flash`，并确认分区布局兼容。

### 7.4 测试

Host tests（无需 ESP-IDF）：

- `tests/test_pet_state.c`：状态机姿态循环、眨眼相位、走动边界、睡眠、快照。
- `tests/test_ui_pixel_math.c` + `main/ui_pixel_math.c`：布局数学。
- `tests/test_key_guard.c`：深睡唤醒守卫。
- `tests/test_bsp_*.c`：BSP 与平台桩编译，覆盖任务退出、录音失败、Wi-Fi/BLE 启动回滚、按键分配/ADC 错误、LVGL 初始化锁与重试、codec 打开/休眠/唤醒。
- `tests/test_check_glyphs.py`、`test_check_repo.py`、`test_verify_firmware.py` 等脚本自测。

示例：

```bash
cc -std=c11 -Wall -Wextra -Werror -Imain \
  tests/test_ui_pixel_math.c main/ui_pixel_math.c -o /tmp/test_ui_pixel_math
/tmp/test_ui_pixel_math
```

真机验收（摘要）：

- 开机：2.5 s 开场 → 主界面；顶栏 Wi-Fi/场景名/电池；角色贴场景底部；一级 3×2 宫格。
- 三键：UP/DOWN 移动、OK 进入、OK 长按返回/睡眠、UP 长按对话、DOWN 长按清空。
- 走路：走 2 s / 停 1 s，80 ms 一帧，±34 px 碰边转身。
- 配网：热点 `AI-Passport-XXXX`、`192.168.4.1`、扫描排序、保存重启、STA 点亮。
- 对话/语音/TTS：文字、录音、识别、回复、播报逐项验证。
- 工牌：照片 60×80、布局、任意键返回、断电保留。
- 中文：所有页面无方框、无裁剪。
- 功耗：15 s 无操作背光降到 20%，按键恢复。

### 7.5 交付报告格式

```text
Build: PASS / FAIL / NOT RUN
Host tests: PASS / FAIL / NOT RUN
Device tests: PASS / FAIL / NOT RUN
Unverified: 仍需板卡、仪器或用户确认的事项
```

编译通过不等于硬件验证通过；真机结果必须单独记录。

### 7.6 CI

| 工作流 | 触发 | 内容 |
| --- | --- | --- |
| `static-checks.yml` | PR、main push、手动 | 双语 Markdown、相对链接、Action SHA、Issue Form、依赖锁、冲突标记、敏感信息、actionlint、host tests |
| `firmware-checks.yml` | PR、main push、手动 | 隔离目录中 `./tools/validate.sh --firmware`，校验 0x0 合并镜像，保留 7 天 artifact |
| `build-firmware.yml` | push tag、手动 | ccache + `validate.sh --firmware`，上传 `FoloToy-AI-Passport-full.bin`，tag 构建后创建 Release |
| `sync-main.yml` | 每天 00:00 UTC、手动 | 仅 fork 生效，把上游 `FoloToy/ai-passport:main` 同步到本 fork 的 `main` |

`firmware-checks.yml` 忽略 `docs/**`、`skills/**`、`*.md`，但 `assets/**` 故意不忽略（资源可能嵌入固件）。

---

## 8. 固件布局与分区

默认 `partitions.csv`：

| 分区 | 类型/子类型 | 偏移 | 大小 | 用途 |
| --- | --- | ---: | ---: | --- |
| `nvs` | data/nvs | `0x9000` | `0x6000`（24 KiB） | ESP-IDF 与应用键值存储 |
| `phy_init` | data/phy | `0xF000` | `0x1000`（4 KiB） | PHY 初始化数据 |
| `factory` | app/factory | `0x10000` | `0x7F0000`（约 7.94 MiB） | 唯一应用镜像，占满剩余 8 MB Flash |

- 无 OTA 槽；默认布局只是起点，用户固件可按需增删分区。
- 当前工作树构建产物：应用镜像 `FoloToy-AI-Passport.bin` 约 **2.27 MB**，合并镜像约 **2.31 MB**，factory 分区剩余充足。
- 合并镜像从 `0x0` 写入；`validate.sh --firmware` 会：
  - 从 `flash_args` 读取实际偏移；
  - 校验分区表 MD5、边界、标签唯一性、不重叠；
  - 确认应用偏移对应容量足够的 app 分区；
  - 逐字节校验 bootloader / 分区表 / app 与合并镜像一致；
  - 确认镜像范围不超过 8 MB。
- 只上传 `build/FoloToy-AI-Passport-full.bin`；`build/FoloToy-AI-Passport.bin` 不含 bootloader 与分区表，不能作为完整交付。
- `idf.py erase-flash` 会擦除全部用户数据，不应作为常规前置步骤。

---

## 9. 内存与性能约束

### 9.1 基本盘

- **无 PSRAM**：所有 UI、音频、网络、任务栈、DMA 都吃内部 RAM。
- 启动早期空闲堆约 **130 KB**（`sdkconfig.defaults` 注释口径）；完整启动 Wi-Fi + LVGL + 多任务后，空闲堆可能低至约 **8 KB**（`pet_tts.c` 注释口径），因此 TTS 不再新建任务。
- LVGL 改用系统堆（`CONFIG_LV_USE_CLIB_MALLOC=y`），不再使用 24 KB 内置静态池；原因是复杂圆角/蒙版绘制会耗尽静态池，`lv_malloc` 返回 NULL 后 LVGL 断言死循环，饿死 IDLE 触发 TWDT。
- LVGL 显示缓冲：240 × 40 行单缓冲，RGB565，约 **19.2 KB**；`CONFIG_LV_DEF_REFR_PERIOD=20`，目标最高 50 FPS。
- 屏幕圆角遮罩半径 30，最终帧外区域涂黑。

### 9.2 主要静态缓冲

| 模块 | 缓冲 | 大小 | 说明 |
| --- | --- | ---: | --- |
| `pet_wifi` | `s_form_buf` | 22,000 B | 配网页 POST 表单（含照片 hex） |
| `pet_wifi` | `s_badge_photo` | 9,600 B | 照片解码临时区 |
| `pet_wifi` | `s_scan_aps[16]` | 约 1 KB | 扫描结果 |
| `pet_chat` | `s_req_json` | 4,096 B | 请求 JSON dump |
| `pet_chat` | `s_resp_buf` | 3,072 B | 响应 body |
| `pet_chat` | `s_probe_buf` | 12,288 B | 模型探测 body |
| `pet_chat` | 历史 2 组 | 约 2.6 KB | 最近 2 轮问答 |
| `pet_voice` | `s_chunk` + `s_enc` | 4 KB + 1 KB | 流式录音/压缩 |
| `pet_voice` | `s_resp` | 512 B | ASR 响应 |
| `pet_tts` | `s_buf` | 1,024 B | 流式播放 |
| `pet_badge` | `s_badge` | 约 10 KB | 姓名/头衔/照片 |
| LVGL | draw buffer | 19,200 B | 240×40 RGB565 |

### 9.3 任务栈

| 任务 | 栈 |
| --- | ---: |
| `pet_input` | 4,096 B |
| `pet_tick` | 3,072 B |
| `pet_voice` | 6,144 B |
| `pet_chat` | 8,192 B |
| httpd | 6,144 B |
| LVGL / button / esp_event | 组件默认 |

### 9.4 静态 vs 动态

- 网络请求/响应、表单解析、探测、音频分块、工牌照片全部使用静态 `.bss`，避免运行时大块 malloc。
- cJSON 只在构造请求与解析响应时动态分配，解析后立即 `cJSON_Delete()`。
- `pet_ui_set_chat()` 在文本超过 704 B 时截断，避免 `lv_label_set_text` 大块 malloc 造成堆碎片。
- `pet_voice.h` 头文件仍写「48 KB PCM 缓冲在提交时 malloc」，但实现已改为 4 KB + 1 KB 流式静态缓冲；以 `pet_voice.c` 为准。

### 9.5 功耗与弱网权衡

- 15 s 无按键背光降到 20%，任意按键恢复；菜单可调 40/65/85/100 四档。
- `WIFI_PS_NONE`：牺牲待机功耗换上行稳定。语音是「慢速细流」，省电模式会在分块间隙让射频休眠，导致 TCP 发包被拖停。
- AP 只跑 11b/g + HT20：降低部分手机的 HT 重传与 DHCP/页面超时。
- 配网期间冻结走动动画，避免单核 C3 上每 tick 重绘饿死 httpd。
- 音频与 TTS 互斥：TTS 播报时拒绝新对话，避免 `bsp_audio` 格式切换冲突。

### 9.6 Flash 占用

- 场景 4 张 RGB565：约 322.5 KiB。
- 中文字库：约 704 KB。
- 桌宠部件：RGB565A8 多帧常量，源码 `pet_assets.c` 约 2.6 MB，编译后数据常驻 Flash。
- 应用镜像约 2.27 MB，占 factory 分区约 29%。

---

## 10. 故障排查速查表

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| Wi-Fi 连不上 | SSID >32 字节被截断；密码 <8 位；路由器 5 GHz only；信号弱 | 检查配网页长度校验；改 2.4 GHz；靠近路由器；看串口 `sta disconnected, retry in ...` |
| 配网页打不开（192.168.4.1） | 手机/PC 系统代理或 VPN 把内网请求转走；AP 未启动；STA 扫描抢射频 | 关闭代理/VPN，把 `192.168.4.1` 加入绕过列表；用手机浏览器；看串口 `portal up at http://192.168.4.1` |
| 浏览器返回 502 | 不是设备产生（`esp_http_server` 不会返回 502），通常是 Clash/v2rayN/企业 PAC 代理 | 用 `curl.exe -i http://192.168.4.1/` 绕过浏览器验证；关闭系统代理；换手机浏览器 |
| 中文 SSID 变成乱码 | 早期「先截断再解码」把 `%E9%AB...` 切断 | 已修为先解码再截断；仍失败时把 SSID 控制在 10 个汉字内，串口看 `save: ssid='...'` |
| ASR 上传超时 / 失败 | STA 省电拖停；录音超过 1.5 s；服务端 >20 s；地址/端口错 | 确认 `WIFI_PS_NONE`；按住说话不超过约 1.5 s；检查 `asr_url`；看串口 `sent x/y adpcm` 与 `connect errno` |
| ASR 返回 503 | 服务端同时只处理 1 个请求，`BUSY` 信号量被占用 | 等上一轮结束再按；或提高服务端并发（注意推理非线程安全） |
| ASR 识别乱码/空文本 | 设备发 ADPCM，服务端按 PCM 解码；采样率头不匹配 | 核对部署的服务端是否支持 `X-Codec: adpcm`；临时可改用支持 ADPCM 的服务或改设备端发 PCM |
| 大模型「连不上」 | 填了 `127.0.0.1`；APSTA 默认 netif 错；`/test` query 未解码；模型是 thinking 型 content 为空 | API 填 PC 局域网 IP；确认串口 `default netif -> STA`；确认 `/test` 已 URL 解码；换非 thinking 模型或依赖 reasoning 回退 |
| 模型回复解析失败 | thinking 模型把 token 花在 reasoning；回复超 3 KB 被截断 | 已回退 `reasoning_content`；增大 `CHAT_REPLY_MAX` 需评估堆；降低 `max_tokens` 或换小模型 |
| TTS 无声 | 未配置地址；堆不足；采样率头缺失；音量 0；与录音冲突 | 看 `pet_tts_ready()`；串口 `TTS 合成成功: ... Hz`；确认 `X-Sample-Rate`；检查 `busy` 与 `bsp_audio_set_format` |
| TTS 播放一半停止 | 堆碎片导致运行时 malloc 失败；socket 接收超时 | 已改静态 1 KB 缓冲；检查服务端是否持续发送；看串口 `TTS 播放写入失败` |
| 中文显示方框 | 字体子集缺字；控件未选用 `pet_font_cjk`；UTF-8 被截断 | 补字到 `tools/font/charset.txt` 并重新生成；确认 `PET_FONT` 绑定；运行 `check_glyphs.py` |
| 形象切换后重启不记得 | 早期 `pet_pref_init()` 在 NVS 初始化前读，失败回默认 | 已修为主动 `nvs_flash_init()`；确认 NVS `petpref/figure` 写入成功 |
| 配网保存后外观被重置 | 外观错误地存进 `petcfg` | 外观存 `petpref`，与 `petcfg` 分离；检查保存路径 |
| 上传「黑洞」卡死 | 目标不可达时阻塞 connect 长时间不返回；send 无进展死循环 | 已用非阻塞 connect + `select` 8 s，send 连续 3 次无进展即失败；检查地址与端口 |
| 开机卡死/按键无反应 | 初始化链路过长（Wi-Fi 等待 10 s、模型探测 HTTP）；`s_input_ready` 过晚 | 当前流程在 Wi-Fi 后才建输入任务；若网络慢会延迟按键。可参考 `DEVICE_TEST_CHECKLIST.md` 的后台化改造思路 |
| 屏幕黑屏/桌宠空白 | 显示/LVGL 初始化失败；`CONFIG_LV_DRAW_SW_SUPPORT_RGB565A8` 未开；LVGL malloc 失败 | 看串口 `显示/LVGL 初始化失败`；确认 sdkconfig；检查堆与最大连续块 |
| 工牌照片不显示 | `photohex` 长度不是 19200；NVS blob 长度不符；照片非 60×80 | 重新在浏览器选择图片；检查 `pet_badge_set_photo()` 返回值；看串口 `badge: ... photo=1` |
| 养成数值不保存 | NVS 写失败；命名空间/键错误；设备被整片擦除 | 看 `pet_game.c` 的 `persist()` 日志；确认 `petgame` 命名空间；避免 `erase-flash` |
| 设备反复重启 | 栈溢出、TWDT、供电不足、异常 abort | 看串口复位原因；检查任务栈与堆；换数据线/供电；不要用 hub |

---

## 11. 代码规范与文档规范要点

### 11.1 代码

- C 语言四空格缩进、K&R 大括号，跟随相邻文件。
- 命名：函数/局部变量 `snake_case`；公开硬件常量 `BSP_*`；文件内状态 `s_` 前缀；BSP API `bsp_` 前缀；demo 入口 `demo_<feature>_<action>`；内部符号优先 `static`。
- **注释尽可能详细**：每个非平凡函数说明用途、参数、返回值、失败值、副作用、阻塞行为、线程上下文、内存所有权、调用前提；模块级变量/宏/结构体字段说明语义、取值范围、生命周期、跨任务同步；复杂逻辑解释「为什么」。
- 注释用中文，保留英文技术术语；硬件寄存器值、时序、内存约束要保留依据。
- 可测试的状态机、协议、计时、布局计算与 ESP-IDF/LVGL 解耦，放 host tests。
- 资源约束：新增 LVGL buffer、音频缓冲、任务栈前先核对内部 RAM 与最大连续块。
- 功耗：屏幕空闲调暗/关闭，及时进入低功耗；不要无事可做地常亮。
- 二次开发必须重新设计 UI：禁止沿用基线 `demo_*` 测试页或 `ui_pixel` 外壳；改名、换色不算；BSP API 与普通 LVGL 控件可复用。
- 默认右上角显示电量（`bsp_battery_soc()`），读失败优雅降级。

### 11.2 文档

- 除根 README 外，所有维护中的 Markdown 默认 `.md` 用英文，简体中文放配对 `.zh_CN.md`，顶部互相切换，章节/事实/示例保持一致。
- 根 README 豁免：可使用任意语言，可多语言并存，但链接必须真实且双向。
- 文档职责：上游基线文档、通用工程规范、fork 项目文档分开；fork 专属内容放根 README 或 `docs/assets/`，不回合上游。
- 新增/移动/删除文档时同步索引与所有链接；`tools/check_repo.py` 与 CI 会检查配对文件、语言链接、英文页混入中文等问题。
- 中文正文使用全角标点；代码、命令、路径、URL、标识符保持 ASCII。
- 不提交凭证、令牌、密钥、个人数据、设备二维码敏感参数、未脱敏日志；提交前运行 `./tools/validate.sh --static`。

### 11.3 提交与 PR

- commit 标题用英文祈使句 + Conventional Commit：`type(scope): description`，≤72 字符，结尾不加句号。
- 一个 commit 只表达一个可独立 review 的逻辑变化；提交前检查完整 diff、运行测试、排除凭证与生成固件。
- 普通功能/应用/文档 PR **不修改** `docs/CHANGELOG.md` / `CHANGELOG.zh_CN.md`；用户可见变化写 PR 正文，发布准备时由维护者统一汇总。
- PR 标题英文、Conventional Commit；body 英文，至少包含摘要、兼容性、验证结果。
- Build / Host tests / Device tests 分开报告；未做真机项写入 `Unverified`。
- 引脚、显示旋转、codec 时钟、ADC、DMA、Flash 布局、电源行为改动必须记录板卡版本与真机结果；显示类改动附照片/截图。
- 不因创建 commit 自动获得 push、PR、Release、合并权限。

---

## 12. 目录结构说明

```text
ai-passport/
├─ main/                        应用层
│  ├─ main.c                    入口、输入派发、tick、Wi-Fi 引导、对话回调
│  ├─ pet_state.[ch]            纯逻辑状态机（host test 可编译）
│  ├─ pet_menu.[ch]             两级菜单纯逻辑
│  ├─ pet_ui.[ch]               页面、顶栏、菜单、气泡、工牌覆盖层
│  ├─ pet_scenes.[ch]           4 张场景 RGB565 常量（自动生成）
│  ├─ pet_assets.[ch]           桌宠部件/关节帧/朝向套件（自动生成）
│  ├─ pet_intro.[ch]            开场动画（视频帧或程序化）
│  ├─ pet_wifi.[ch]             NVS 配置、APSTA、门户、扫描、重连
│  ├─ pet_chat.[ch]             Ollama/OpenAI 兼容客户端、模型探测
│  ├─ pet_voice.[ch]            录音、IMA ADPCM、ASR socket 上传
│  ├─ pet_tts.[ch]              TTS 流式播报（同步）
│  ├─ pet_badge.[ch]            工牌 NVS 与照片
│  ├─ pet_game.[ch]             养成数值与 NVS
│  ├─ pet_pref.[ch]             形象偏好 NVS
│  ├─ pet_font.h                字体声明
│  ├─ pet_font_cjk.c            804 字子集（自动生成，约 704 KB）
│  ├─ pet_kws.[ch]              板端音节命令词草案（当前未加入 CMake，未编译）
│  ├─ key_guard.h               深睡唤醒按键守卫（纯逻辑）
│  ├─ ui_pixel*.[ch]            基线像素 UI 辅助（本应用 UI 未复用外壳）
│  ├─ demo_*.c                  上游硬件测试页（保留，未作为应用 UI）
│  └─ CMakeLists.txt            源文件与依赖注册
├─ components/bsp/
│  ├─ include/                  bsp_pins.h、display/button/audio/battery/i2c 公开 API
│  └─ src/                      SPI/I2C/I2S、ST7789、ES8311、CW2017、LVGL port
├─ tests/                       host tests 与平台桩
├─ tools/                       validate.sh、check_glyphs.py、check_repo.py、
│                                 verify_firmware.py、archive_firmware.py、
│                                 asr_server.py、tts_server.py、字体/场景生成脚本
├─ docs/                        产品、开发、硬件、品牌、协作、参考文档
├─ assets/                      可复用图片/字体/音乐素材
├─ skills/                      五个必需 AI 技能源码
├─ .github/                     workflows、贡献/安全/支持文档、PR 模板
├─ sdkconfig.defaults           ESP32-C3、8 MB Flash、USB console、LVGL 配置
├─ partitions.csv               NVS + PHY + factory
├─ dependencies.lock            Managed Components 锁定结果
└─ AGENTS.md / AGENTS.zh_CN.md  AI 入口与安全基线
```

---

## 13. 附录

### 13.1 docs/reference 说明

`docs/reference/**` 是社区贡献者的应用档案与可复用经验（按 GitHub 用户名组织），属于参考材料而非强制规则；本文按要求未逐篇展开，需要时从 `docs/reference/README.zh_CN.md` 进入。

### 13.2 术语表

| 术语 | 含义 |
| --- | --- |
| BSP | 板级支持包，`components/bsp`，封装引脚、总线、显示、按键、音频、电池 |
| APSTA | Wi-Fi 同时开启 AP 与 STA 两种模式 |
| SoftAP / 门户 | 设备开热点 + HTTP 配置页，地址 `192.168.4.1` |
| PTT | Push-To-Talk，按住说话、松手结束 |
| IMA ADPCM | 4:1 有损音频压缩，本文用于录音上行 |
| ASR | 自动语音识别 |
| TTS | 文本转语音 |
| NVS | 非易失存储，ESP-IDF 键值库 |
| RGB565A8 | 颜色平面 RGB565 + 8 位 alpha 平面，桌宠部件格式 |
| LVGL | 嵌入式图形库，本仓库锁定 9.5.0 |
| TWDT | Task Watchdog Timer，任务看门狗 |
| 合并镜像 | `FoloToy-AI-Passport-full.bin`，含 bootloader、分区表、app，从 `0x0` 烧录 |

### 13.3 已发现的文档/实现差异与待确认点

以下差异、易错点与待确认项不影响本文主体结论，但维护时需注意：

1. **字体字数口径**：注释与生成参数均写「804 个 UI 字符 + ASCII」，实际覆盖以 `pet_font_cjk.c` 的 cmap 与 `tools/check_glyphs.py` 为准；新增文案必须同步补字、重新生成并跑静态检查。
2. **走动节奏**：`pet_state.h` 注释写「走 3 s → 停 2 s」，实际常量 `PET_WALK_PHASE_TICKS=100`、`PET_PAUSE_PHASE_TICKS=50`（20 ms/tick）为走 2 s、停 1 s；以常量与 `DEVICE_TEST_CHECKLIST.md` 的验收项为准。
3. **菜单返回**：`pet_menu.h` 注释称返回上级会「恢复进入前的光标」，实现 `pet_menu_back()` 直接回 MAIN 且光标置 0。
4. **场景数量**：`pet_ui.c` 顶部注释写「5 套场景」，`pet_scenes.h` 与实现为 4 套。
5. **LVGL 缓冲**：硬件指南写「240×20、约 9.6 KB」，实际 `bsp_display_lvgl.c` 为 40 行、约 19.2 KB；以代码为准。
6. **LVGL 内存池**：硬件指南仍提「24 KB 内置池」，`sdkconfig.defaults` 已改 `CONFIG_LV_USE_CLIB_MALLOC=y` 使用系统堆。
7. **ASR 内存**：`pet_voice.h` 注释写「48 KB PCM malloc」，实现为 4 KB + 1 KB 流式静态缓冲。
8. **ASR 编码**：设备发 ADPCM + `X-Codec: adpcm`，仓库内 `tools/asr_server.py` 按裸 PCM 处理，未见 ADPCM 解码；需确认实际部署服务端版本。
9. **配网门户端点**：当前源码 11 条路由，无 `/health`、`/mini`、`/diag`、配置导入导出、API Key、腾讯云密钥字段；根目录未跟踪的 `DEVICE_TEST_CHECKLIST.md` 描述了 v3.9.x 的这些功能，属于更新的本地版本或计划，不能当作当前源码事实。
10. **`pet_kws`**：源文件存在，但 `main/CMakeLists.txt` 未注册，当前固件不编译离线命令词功能。
11. **分支模型**：上游 `main` 被定义为最小硬件测试基线；当前工作树在 `feature/coopanion-pet` 分支，已用桌宠应用替换基线 UI，并保留 `demo_*.c` 源码但不作为应用界面。
12. **构建产物**：本文的 2.27 MB / 2.31 MB 来自当前 `build/` 目录，属于本地构建结果，不代表 `validate.sh` 隔离构建的最终哈希；交付时应以 `build/firmware/<sha256>/manifest.json` 为准。
