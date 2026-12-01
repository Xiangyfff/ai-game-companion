# AI Game Companion 架构设计

状态：供评审 · 基线：V0.1

## 部署与边界

采用单仓库。Windows 桌面端使用 Electron、React、TypeScript。Electron 主进程管理本地 Python 子进程、窗口采集授权、全局按住说话事件和引擎 HTTP 通信。Renderer 管理选窗界面、录音、状态与语音播放，经受限 preload IPC 使用主进程能力。

Python 3.12+ 引擎使用 FastAPI、Pydantic、asyncio 和 httpx。引擎负责输入校验、异步编排、上下文与云端调用，可脱离 Electron 使用测试媒体和模拟 Provider 独立运行。云端负责 ASR、多模态生成和 TTS，可分别选择供应商。

```mermaid
flowchart LR
    U[玩家与《鸣潮》窗口] --> D[Electron 桌面客户端]
    D <-->|本机 HTTP| E[FastAPI 与会话编排]
    E --> P[Provider 接口]
    P --> C[云端 ASR / 多模态模型 / TTS]
    E --> H[进程内短期历史]
```

## 模块职责

| 模块 | V0.1 职责 |
| --- | --- |
| App Shell / UI | 启停引擎、配置与设备选择、预览、转写和回复展示。 |
| Game Capture | 枚举窗口、绑定用户选择的窗口、采集当轮截图。先验证 Electron 捕获，实测不稳再评估 Windows Graphics Capture。 |
| Hotkey / Audio I/O | 验证 Windows 游戏前台的全局按下与松开事件，处理重复按键、录音上限和设备失效。采集和封装音频，播放当轮语音。 |
| Engine Client / API | 本机鉴权、媒体上传、响应解析、错误转换及协议版本校验。 |
| Session Manager | 维护会话和轮次、编排流水线、限制同会话并发、超时及关闭清理。 |
| Audio Pipeline | 校验和转换音频，调用 ASR、TTS 接口并交还结果。AudioWorklet 用于取得 PCM，FFmpeg 按供应商格式需要引入。 |
| Vision Pipeline | 校验截图、缩放压缩、传递图像和采集时间。OpenCV 按预处理需要引入。 |
| Context Manager / Memory | 组装本轮转写、截图、适配提示和有界历史。历史在会话内存中保存，SQLite 留待需要持久化的阶段。 |
| Agent Runtime | 应用轻量角色与回应策略，使用一次图文模型调用产生回复。 |
| Provider Layer | 提供异步 transcribe、generate、synthesize 接口，封装鉴权、格式、超时及错误映射，支持模拟实现。 |
| Game Adapter | 《鸣潮》适配提供少量术语和场景提示，以注入方式供引擎使用。 |
| Observability | 桌面端记录播放与端到端耗时，引擎记录各推理阶段耗时和错误，通过 session_id 与 turn_id 关联。 |

会话编排是横跨流水线的唯一入口。音频、视觉、上下文和 Agent 通过类型化输入输出协作。Provider 与具体游戏解耦，游戏适配层只提供上下文。引擎独立开源前，需验证无桌面或具体游戏依赖、接口完整、可独立运行与测试，并由第二个简单客户端接入。

## 一轮请求与生命周期

桌面端在松键时结束录音并抓取截图，两份媒体带同一 turn_id。引擎先完成校验，再依次执行 ASR、图文生成和 TTS。ASR 仅收到音频，多模态服务收到截图、转写和必要上下文，TTS 仅收到回复文字。桌面端收到结果后显示文本并播放。TTS 失败时返回可显示的文本与降级状态。

桌面状态为 IDLE → LISTENING → THINKING → SPEAKING → IDLE。处理中或播放时忽略新按键并显示忙碌状态。录音、请求、供应商调用和播放均有超时或结束路径。关闭会话取消引擎任务并释放缓冲，桌面端停止录音与播放，丢弃已关闭会话或旧轮次的迟到结果。生成有效文本后提交一对对话历史，TTS 降级时仍提交。会话关闭后拒绝提交。对重复轮次返回冲突，客户端在请求结果不明时避免自动重发。

## 本机 API 草案

| 方法与路径 | 契约 |
| --- | --- |
| GET /health | 返回就绪状态和协议版本。 |
| POST /api/v1/sessions | 接收游戏适配标识，返回 session_id。 |
| POST /api/v1/sessions/{id}/turns | multipart 上传 turn_id、captured_at、audio、image。成功返回 multipart，其中 JSON 部分含转写、回复、状态和标识，音频在独立部分。TTS 降级时仅返回 JSON 部分。 |
| GET /api/v1/sessions/{id}/history | 返回有限的文本对话历史。 |
| POST /api/v1/sessions/{id}/close | 幂等关闭会话并取消其未结束任务。 |

captured_at 使用 UTC 时间戳，耗时使用各进程的单调时钟。拒绝非法媒体类型、超限输入及失效会话，返回错误码、阶段和轮次标识。音频编码、图片尺寸、请求上限、历史窗口和超时数值在立项切片通过真机与供应商试验后确定。V0.2 再以 WebSocket 承载流式音频、文本和打断事件。

## 本机数据与目录

FastAPI 绑定 127.0.0.1。主进程每次启动生成本机访问令牌，所有接口使用令牌，云端密钥由 Python 读取。Renderer 不接触令牌或云端密钥。默认内存处理媒体，调试录制需显式开启。日志仅记录标识、阶段、耗时和脱敏错误。

| 路径 | 内容 |
| --- | --- |
| apps/desktop/ | Electron 主进程、preload、React、捕获、音频与传输。 |
| engine/src/companion_engine/ | API、运行入口、会话、流水线、上下文、Agent、Provider、适配及监控。 |
| shared/protocols/ | 跨进程契约与测试样例。 |
| tests/ | 单元、集成及授权评测素材。 |
| docs/ | 产品需求、架构、开发任务。 |

后续视觉感知先用低频采样、帧差和 OCR 筛选变化，再按需调用视觉模型。MVP 的进程内任务由 asyncio 管理，流式队列随 V0.2 引入。

[产品需求](REQUIREMENTS.md) · [开发任务](DEVELOPMENT_TASKS.md)
