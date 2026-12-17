# QRB ROS Audio：当前需求与实现对照

更新日期：2026-12-17

用途：需求评审、实现状态核对与后续工作安排。

## 1. 当前结论

当前交付基线调整为 **Ubuntu 24.04 系统 WebRTC 0.3.1**。默认构建使用系统 `libwebrtc-audio-processing-dev`，语音示例默认运行 `ns → vad`，不下载或编译 WebRTC 1.3。

ROS 音频流控制、设备与缓冲配置、异步采集处理链、NS 和 VAD 已有实现。AEC 仍是需求，但默认系统库路径尚未接入旧版 AEC；已有 AEC3 代码保留为显式选择的实验路径，不计入本轮默认交付能力。历史 AEC3 测试数据不能用来证明系统库交付版本的效果。

目前尚不能把整个工作区视为可直接配套交付的版本：**服务实现与接口仓库的消息定义没有完全对齐**。此外，真实声学回声效果、完整状态反馈和更长时间稳定性仍需补齐。

本文使用三种证据口径：

- **代码已实现**：可以在当前源文件中确认，不代表本次已编译或真机验证。
- **历史测试通过**：来自已有测试报告，只适用于报告对应的版本、设备和场景。
- **待完成／待验证**：接口仅有定义、尚未接通，或缺少相应验收证据。

本轮修改了构建默认值、依赖和启动配置，并核对文档与配置；代码已推送至服务仓库功能分支，提交为 [`fbdd08b`](https://github.com/dustyheart/qrb_ros_audio_service/commit/fbdd08bff079d8d46ffdec336778ec060650b440)。Linux/ROS 编译、C++ 单元测试和系统库板端回归仍待执行，本机未安装 Linux/ROS 构建环境。

## 2. 需求范围

### 2.1 通过 ROS 配置音频行为

上层应用应能通过 ROS 服务和参数完成：

1. 创建、启动、停止、释放音频流。
2. 选择输入／输出设备，配置采样率、声道、PCM 位宽。
3. 配置采集 fragment 和播放缓冲时长。
4. 获取 PCM 数据及可选采集时间戳。
5. 获取配置失败原因、实际运行状态和生效配置。

底层设备访问应封装在中间件中。当前实现通过 PulseAudio API 接入 PipeWire Pulse 兼容层，不是直接使用原生 PipeWire API，也不等同于提供任意 PipeWire 全局配置能力。

### 2.2 将音频算法接入中间件

在流式录音链路内提供可配置的处理阶段：

- AEC：使用播放参考信号消除回声。需求保留，系统库交付版本待接入与验收，不承诺边播边说或语音打断效果。
- NS：抑制背景噪声。
- VAD：输出语音活动判断，供上层语音应用使用。

算法应支持独立选择、统一帧接口、异常降级及诊断。CPU、内存、延迟、漏检率和误检率的最终产品指标仍需要确定。

本阶段交付对象是语音前端；ASR、唤醒词识别和对话管理不在现有处理链的实现范围内。RNNoise、Silero VAD 在原始需求中属于候选方案，当前工厂中未见对应实现。

## 3. 需求与实现对照

| 需求 | 当前实现 | 状态／边界 |
| --- | --- | --- |
| 流生命周期管理 | `/audio_server` 接受 `create/start/stop/release` 等命令 | 代码已实现 |
| 设备选择 | `capture_device`、`playback_device` 节点参数向下传递 | 代码已实现；请求级 `device` 尚未接通 |
| 音频格式配置 | 从 `AudioRequest.audio_info` 读取采样率、声道、位宽 | 代码已实现；算法路径有额外格式限制 |
| 缓冲配置 | 采集 fragment、播放 buffer 使用节点参数 | 代码已实现；请求级 fragment 覆盖尚未接通 |
| 动态配置 | 更新参数后修改后续创建流的默认配置 | 已有流保持原配置，不支持原位热切换 |
| PCM 发布 | `pub_pcm=true` 时按请求的 `topic_name` 发布 | 代码已实现；应显式指定 topic |
| 采集时间戳 | 内部单调时钟时间映射到 ROS 时钟 | 已有实现，但当前写入的是 overlay 的 `timestamp` 字段 |
| NS／VAD | 系统 0.3.1，`capture_processors` 指定处理链及阶段参数 | 默认交付路径；主要作用于流式采集 |
| AEC | 系统旧版 AEC 尚未适配；已有 AEC3 属于可选 1.x 路径 | 需求保留，未纳入本轮默认交付 |
| VAD 输出 | `<topic_name>_vad` 发布 `std_msgs/Bool` | 专用 `AudioVadState` 定义尚未接入服务 |
| 失败与降级 | 内部 Result、阶段健康状态、bypass、统计日志 | 内部能力已有；ROS 结构化反馈不完整 |
| 结构化服务错误 | 接口新增 `error_code/error_message` | 当前服务未填充这些字段 |
| 丢块／降级元数据 | 内部帧有标记，接口新增 `sequence/flags` | 当前 ROS 发布端未填充 |
| 状态与实际配置查询 | 接口仓库已有 `AudioStreamStatus` 类型 | 当前服务未见对应发布／查询闭环 |
| 效果与稳定性验收 | 已有测试工具和历史报告 | 真实声学 AEC、小时级运行等仍待验证 |

## 4. 实现架构

```text
上层 ROS 2 应用
  │ AudioRequest / 节点参数
  ▼
AudioServer（ROS 接口与消息发布）
  ▼
AudioManager（流生命周期、默认配置）
  ▼
qrb_audio_common_lib
  ├─ 采集后端 → PulseAudio API → PipeWire Pulse → 麦克风
  ├─ 有界队列 → 每流 worker → 分帧 → NS → VAD → 重新组块
  └─ 实验性 AEC3 路径（默认不构建）← 扬声器 sink 的 monitor source
  │
  ▼
PCM topic + VAD Bool topic + 日志
```

### 4.1 模块职责

| 模块 | 职责 | 主要文件 |
| --- | --- | --- |
| ROS 服务层 | 请求解析、参数校验、PCM／VAD 发布、时钟映射 | `qrb_ros_audio_service/src/audio_service.cpp` |
| 管理层 | 创建和控制流、传递后端默认配置 | `qrb_audio_manager/src/audio_manager.cpp` |
| 采集处理后端 | 排队、worker、参考流、停止时统计 | `qrb_audio_common_lib/src/core/processing_capture_backend.cpp` |
| 算法处理链 | 阶段执行、健康状态、失败与降级统计 | `qrb_audio_common_lib/src/core/processing_pipeline.cpp` |
| 算法工厂 | 处理器创建、参数解析、顺序校验、APM 合并 | `qrb_audio_common_lib/src/core/processor_factory.cpp` |
| WebRTC 默认实现 | 系统 0.3.1 NS、VAD 适配 | `qrb_audio_common_lib/src/core/webrtc_processors.cpp` |
| WebRTC 实验实现 | 可选 1.x AEC3、NS、VAD 适配 | `qrb_audio_common_lib/src/core/webrtc1_processors.cpp` |
| 接口包 | ROS 消息和服务类型 | `qrb_ros_interfaces/qrb_ros_audio_service_msgs` |

表中前三个包位于 `qrb_ros_audio_service/` 仓库内。

### 4.2 处理链与运行约束

- 默认顺序为 `ns → vad`；显式启用 1.x 时支持 `aec → ns → vad`，代码会拒绝 AEC 位于 NS 或 VAD 之后的配置。
- WebRTC 1.x 下，相邻的 AEC 与 NS 会合并到同一个 APM 实例。
- WebRTC 算法以 10 ms 块处理；对外 PCM 消息的 fragment 长度可以不同，内部负责分帧和重新组块。
- 算法路径支持 16 bit PCM，采样率为 8／16／32／48 kHz，声道数为 1 或 2；不要将此理解为所有后端均支持所有格式。
- 默认依赖 Ubuntu 24.04 提供的 0.3.1，支持 NS／VAD。默认构建请求 `aec` 会被拒绝，不会静默关闭后继续运行。现有 AEC3 依赖 1.x，保留为实验选项。
- 处理在独立 worker 上执行。有界队列满时会丢块并记录内部标记，不提供无限积压保证。
- AEC 缺少参考时可直通，参考恢复后恢复处理；其他阶段有失败计数和降级机制。阶段 bypass 不应一概理解为整条链输出完全未经处理的 PCM。
- “可插拔”目前通过统一 C++ 接口和工厂实现，不能据此声称支持运行时加载任意外部插件。

## 5. 当前配置和使用方式

### 5.1 主要参数

| 配置 | 服务节点默认值 | 说明 |
| --- | --- | --- |
| `capture_device` | 空字符串 | 默认输入设备 |
| `playback_device` | 空字符串 | 默认输出设备 |
| `capture_fragment_duration_ms` | `0` | 使用库默认 80 ms；语音示例设为 20 ms |
| `playback_buffer_duration_ms` | `0` | 使用库默认 300 ms |
| `capture_processors` | 空数组 | 默认不处理；语音示例为 `ns,vad` |
| `ns_level` | `moderate` | `low/moderate/high/very_high` |
| `vad_likelihood` | `very_low` | 值越高越容易判为语音，误报也可能增加 |
| `vad_hangover_ms` | `300` | 最后一个语音块之后保持语音状态的时长 |
| `vad_topic_suffix` | `_vad` | VAD topic 后缀 |
| `aec_reference_device` | `@DEFAULT_MONITOR@` | 默认 NS/VAD 不使用；仅在启用实验性 AEC3 时使用 |

采样率、声道数、位宽通过每次创建请求的 `audio_info` 指定；语音示例客户端默认使用 16 kHz、单声道、16 bit。不要把示例客户端默认值视为所有服务调用自动获得的默认值。

### 5.2 运行示例

以下示例使用系统库，需先使用相互匹配的消息定义构建服务与客户端：

```bash
sudo apt install libwebrtc-audio-processing-dev
# 复用旧构建目录时显式覆盖此前 auto/v1 的 CMake 缓存
colcon build --cmake-args -DQRB_AUDIO_WEBRTC_IMPL=legacy

# 服务与客户端同时启动，16 kHz 单声道，运行 30 秒
ros2 launch qrb_ros_audio_service voice_frontend.launch.py \
  start_client:=true sample_rate:=16000 client_duration:=30

# 仅启用降噪与 VAD
ros2 launch qrb_ros_audio_service voice_frontend.launch.py \
  capture_processors:=ns,vad

# 原始采集
ros2 launch qrb_ros_audio_service voice_frontend.launch.py \
  capture_processors:=none
```

服务节点名为 `/audio_service`，服务名为 `/audio_server`。客户端的控制流程为 `create → start → 消费 PCM/VAD → stop → release`。

### 5.3 系统库交付约束

- `qrb_audio_common_lib` 的默认选择为 `legacy`，package.xml 声明系统开发包依赖，不再依赖 vendor 包。
- vendor 目录带 `COLCON_IGNORE`，默认不参与 colcon/rosdep 包发现；其源码构建开关也默认关闭。本轮默认路径无需 meson、ninja 或 abseil。
- 系统开发包缺失时，默认 CMake 配置失败，避免生成没有 NS/VAD 的交付产物。仅原始采集可显式设 `QRB_AUDIO_ENABLE_WEBRTC=OFF`，并以 `capture_processors:=none` 启动。
- 旧构建目录保留 CMake 缓存，必须显式设 `QRB_AUDIO_WEBRTC_IMPL=legacy` 或使用干净构建目录。已有 1.x 安装不会覆盖新的默认选择。
- 验收时检查启动日志为 `webrtc-audio-processing 0.3.1`，并确认实际链接系统库；不将可选 `auto/v1` 构建视为默认交付。

## 6. 当前接口版本差异：交付前必须处理

本次核对的仓库 HEAD：

- 服务仓库：[`fbdd08b`](https://github.com/dustyheart/qrb_ros_audio_service/commit/fbdd08bff079d8d46ffdec336778ec060650b440)，将默认依赖和启动配置切换到系统 0.3.1；已推送至 `feature/pipewire-backend-core-refactor` 分支。
- 接口仓库：`d86d415`，时间戳、错误与状态接口变更提交。

| 项目 | 当前服务实现 | 当前接口仓库 | 影响 |
| --- | --- | --- | --- |
| PCM 时间戳 | `msg.timestamp` | `AudioData.header.stamp` | 两者直接配套构建存在字段不匹配 |
| VAD | `std_msgs/Bool` | 新增 `AudioVadState` | 专用消息尚未用于当前发布路径 |
| 每流设备／fragment | 采用节点默认配置 | 请求新增 `device/fragment_duration_ms` | 请求字段尚未读取并下传 |
| 错误返回 | 主要填充 `success`，错误记日志 | 新增结构化错误字段 | 调用者尚不能依赖错误分类 |
| 数据元信息 | 填充句柄、PCM、旧时间戳 | 新增 `header/sequence/flags` | 数据连续性与降级信息尚未对外闭环 |
| 状态 | 日志和内部统计 | 新增 `AudioStreamStatus` | 类型定义不等于状态服务已实现 |

历史验证目录中存在 `qrb_ros_audio_service_msgs_overlay`，其中 `AudioData.timestamp` 与当前服务代码一致，解释了历史测试所采用的接口路径。它不等于当前接口仓库的 3.0.0 定义。

应先统一接口基线，再完成服务、示例客户端和验证脚本迁移。消息布局改变会影响线上兼容性，服务端和客户端需要配套重建与升级；旧 rosbag 也需要按旧定义处理或迁移。

## 7. 已有验证结果与适用范围

以下摘自历史测试报告，**不是本次重新测试所得，也不能直接作为当前两仓库组合的通过证明**。

报告中的板端环境为 QCS9075、Ubuntu 24.04.4、ROS 2 Jazzy、PipeWire 1.0.5、WebRTC audio processing 1.3。原始需求中的 QCM6490／Qmini 目标仍需分别确认适用性。

| 验证项目 | 报告结果 | 解释与限制 |
| --- | --- | --- |
| 核心单元测试 | 记录为 ctest 10/10 | 仅代表对应历史测试版本 |
| 示例运行 | 覆盖 16／48 kHz，AEC+NS+VAD、NS+VAD、原始采集 | 验证处理路径及客户端控制流程 |
| 修复后稳态运行 | 30 分钟，90056 块，0 缺口／重叠／丢块 | VAD 90055 条；启动有 2 块零时间戳，不能表述为每块元数据都完整 |
| 修复后流生命周期循环 | 200/200 成功；另有快速循环 400/400 | 仍未覆盖小时级、多流长期并发及设备掉线恢复 |
| 16 kHz 稳态资源 | RSS 40.77 → 40.79 MB；CPU 中位数约单核 8.2% | 仅为该设备与配置的观测值 |
| 真实麦克风交付延迟 | 30 秒窗口中位数约 77.6～83.1 ms | 这是端到端观测，不等于算法计算耗时 |
| NS 数字测试 | 持续底噪 moderate／very_high 约下降 11.9／20.6 dB | 不代表真实语音识别率改善幅度 |
| AEC 数字回环 | 报告使用的 ERLE ≥25 dB 门槛在 20～200 ms 测试中通过 | 数字回环不能替代真实声学回声验收 |
| 双讲 | 部分配置近端衰减超过报告使用的 6 dB 门槛 | AEC+NS 存在额外近端抑制和运行波动，需要继续评估 |

报告记录了 `a72935f` 对 libpulse 线程锁与资源释放问题的修复，修复后才进行正式长稳复测。本次通过 Git 祖先关系检查，确认当前服务 HEAD `fbdd08b` 已包含该修复提交；配套接口迁移后的构建产物仍需重新验证。

最重要的证据缺口是真实声学 AEC：历史环境中麦克风未能听到扬声器，所以真实麦克风与 monitor 流打通只能证明链路工作，不能证明回声消除效果。

## 8. 建议后续工作与验收

| 优先级 | 工作 | 完成判据 |
| --- | --- | --- |
| P0 | 统一服务与接口版本 | 两仓库配套构建通过，示例客户端收发新消息正常 |
| P0 | 接通新增接口字段 | 每流设备／fragment 生效；失败返回错误码；时间戳、序号、标记符合约定 |
| P0 | 对迁移后的版本回归稳定性 | 保留已有锁修复，复测反复创建／启动／停止／释放及退出流程 |
| P1 | 完成状态反馈 | 上层可确认流状态、实际配置和处理链健康状态 |
| P0 | 系统 0.3.1 交付回归 | 确认不下载 1.3、默认 NS/VAD 可启动、16/48 kHz 数据正常、请求 AEC 明确失败 |
| P1 | 系统 AEC 方案与真实声学验收 | 评估旧版 AEC 适配或 PipeWire echo-cancel，覆盖纯远端、纯近端、双讲；未通过前不宣称满足 AEC 需求 |
| P1 | NS／VAD 场景验收 | 用有标注语音与噪声集统计误检、漏检、起止延迟及语音损伤 |
| P1 | 扩大稳定性测试 | 小时级运行、多路并发、播放与录音并行、设备掉线恢复 |
| P2 | 扩大平台与算法评估 | 核实目标硬件、ROS 版本；按实际效果决定是否比较 RNNoise／Silero |

需要项目确认的验收口径：目标板卡与麦克风／扬声器拓扑、可接受端到端延迟、CPU／内存预算、AEC 双讲近端保真指标、VAD 误检漏检指标，以及是否必须支持已有流热配置。

## 9. 参考资料

编写依据包括原工作区 `qrb_ros_audio_common_docs/v0.1-2026-11-24/` 下的原始需求、重构计划、历史测试报告、时间戳设计、集成指南及接口兼容性说明。这些历史资料未随本次公开发布；文中的历史结果属于摘要，完整证据仍需向维护者核对。

- [服务 README](https://github.com/dustyheart/qrb_ros_audio_service/blob/fbdd08bff079d8d46ffdec336778ec060650b440/README.md)
- [当前服务实现](https://github.com/dustyheart/qrb_ros_audio_service/blob/fbdd08bff079d8d46ffdec336778ec060650b440/qrb_ros_audio_service/src/audio_service.cpp)
- [当前服务接口定义](https://github.com/dustyheart/qrb_ros_interfaces/blob/d86d415ebb6d31b307e6f6e178f43e37e86989db/qrb_ros_audio_service_msgs/srv/AudioRequest.srv)
- [当前 PCM 消息定义](https://github.com/dustyheart/qrb_ros_interfaces/blob/d86d415ebb6d31b307e6f6e178f43e37e86989db/qrb_ros_audio_service_msgs/msg/AudioData.msg)
