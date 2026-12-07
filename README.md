# edgecam_ai — RK3588 全离线 AI 影像主控系统（总整合项目）

对标消费级手持/运动智能影像硬件（如影石 Insta360 / 大疆 Osmo 下一代离线 AI 相机主控），在 **Orange Pi 5 Plus（RK3588, 8 GB）** 上将桌面上两个独立深挖的底层子项目整合为一个完整的软硬一体产品：
- **音视频底座（并列目录 `../deskcam/`）**：V4L2 采集/硬件控参 + RK3588 MPP 硬解硬编 + DMA-BUF 零拷贝 + RGA 硬件变焦 + ALSA/降噪/AAC + PTS/DTS 音画同步 + 15 秒环形缓冲有声 MP4 封装 + WebRTC 低延迟图传；
- **端侧 AI 大脑（并列目录 `../edge_slm/`）**：ALSA + Silero VAD + SenseVoice-Small（AI ASR）+ 微调量化 1.5B 端侧小语言模型（`llama.cpp` / `RKLLM` + GBNF 约束解码 + System Prompt KV-Cache 前缀缓存）；
- **本整合项目（`edgecam_ai/`）**：负责双进程统一编排、控制与遥测网关、极简 Web 监看/高光库/性能瀑布图面板，以及**最核心的「30fps 有声硬编录盘 × 突发 SLM 推理」异构并发零掉帧 30 分钟长稳压测**。

> 完整总系统设计见 [PRD](docs/PRD.md)，跨项目统一协议见 [接口契约 protocol.md](docs/protocol.md)，整合推进阶段见 [各阶段环节梳理](docs/各阶段环节梳理.md)。

## 整机硬件与双进程资源总预算（8 GB 红线）

| 进程 / 组件 | 硬件独占与绑核策略 | 内存上限 | 核心职责 |
|---|---|---|---|
| `media_engine`（源自 `deskcam`） | **VPU (MPP) + RGA** + 2×A55 小核（采集/封装/推流） | **≤ 500 MB** | 720p@30fps 零拷贝硬编、WebRTC 图传、15s 环形缓冲切真 MP4、执行真实硬件控参 |
| `ai_runtime`（源自 `edge_slm`） | **NPU (Core 1+2) 或 4×A76 大核**（按模式切换） | **≤ 3.5 GB** | VAD + SenseVoice ASR + 量化微调 1.5B SLM 意图解析与风噪纠错 |
| `gateway` + `mediamtx` + Web UI | 2×A55 小核 | **≤ 300 MB** | HTTP/WebSocket 控制与遥测聚合、WebRTC 转发、静态 Web 面板 |
| Ubuntu 22.04 系统与页缓存 | 共享余量 | ~1.5 GB（预留 ≥ 2 GB 安全余量） | 保障 30 分钟并发零 OOM、无 Swap 抖动 |

## 整合开发路线与进度

| 阶段 | 目录 | 核心内容 | 状态 |
|---|---|---|---|
| **I0** | `s0_env/` | 协议对齐（`docs/protocol.md`）+ 核验两个独立子项目联调前置条件 | ⬜ 待子项目就绪 |
| **I1** | `i1_gateway/` | 轻量控制与遥测网关（粘合 `media_engine` 与 `ai_runtime` 双进程 Unix Socket / HTTP） | ⬜ 未开始 |
| **I2** | `i2_closed_loop/` | 端到端语音真控摄像头闭环：开口调曝光/RGA 变焦/切码率/保存前 15 秒真实有声 MP4 | ⬜ 未开始 |
| **I3** | `i3_web_ui/` | 极简本地 Web 控制台：WebRTC 图传 + 语音动作胶囊 + 高光 MP4 回放 + 5 段延迟瀑布图 & V0/优化版一键对比 | ⬜ 未开始 |
| **I4** | `i4_stress_test/` | **异构核隔离与并发干扰对照压测**（纯视频 vs 无隔离并发 vs 异构硬隔离并发 + 30 分钟长稳报告） | ⬜ 未开始 |

## 目录结构（演进规划）

```text
edgecam_ai/
├── README.md          # 总整合项目总览
├── .gitignore         # 忽略编译产物、MP4、模型与日志
├── docs/              # PRD.md、protocol.md、各阶段环节梳理.md、最终 perf_report.md
├── results/           # 整机并发压测 CSV、长稳日志与对比图表数据
├── s0_env/            # I0 联调前置条件与绑核启动核查清单
└── i1_gateway/ ...    # 按阶段逐步新建的整合模块目录
```

## 仓库管理约定（与 `deskcam`、`edge_slm` 保持一致）

- **三仓独立、协议对齐**：`deskcam`（音视频）、`edge_slm`（端侧大模型优化）、`edgecam_ai`（总整合）在桌面完全并列，各自独立演进，仅通过 `docs/protocol.md` 约定的 JSON 契约对接。
- **按阶段建目录 + Git Tag**：每完成一个整合里程碑打标签（`i0-contract`、`i1-gw`、`i2-loop`、`i3-web`、`i4-stress`）。
- **实验数据落盘**：统一按 `results/<阶段>/<对照组>/<日期_时间>/` 存放，见 [results/README.md](results/README.md)。
