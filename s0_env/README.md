# I0 联调前置条件检查（`s0_env/`）

在启动 `edgecam_ai` 整合之前，需确认桌面上两个并列子项目已满足以下准入条件：

## 1. 音视频子项目（`../deskcam/`）准入 Checklist
- [ ] V2（DMA-BUF 零拷贝）+ V3（多线程有界丢旧队列）已通过实测，稳 30.0 fps
- [ ] 已支持 V4L2 动态控曝光、RGA 硬件裁剪变焦、MPP 动态调码率
- [ ] 已打通 ALSA 音频采集 + 轻量降噪 + AAC/Opus 编码 + PTS/DTS 音画同步
- [ ] 已实现 15 秒内存环形缓冲，支持按 IDR 关键帧对齐封装真实有声 MP4
- [ ] 已暴露本地控制接口（Unix Socket `/tmp/edgecam_media.sock` 或 HTTP `127.0.0.1:9001`），严格对齐 `docs/protocol.md`

## 2. 端侧模型子项目（`../edge_slm/`）准入 Checklist
- [ ] 1.5B 微调 + GBNF 约束解码 + 量化（CPU `llama.cpp` / NPU `RKLLM`）+ KV-Cache 前缀缓存已通过评测
- [ ] AI 语音链路（Silero VAD + SenseVoice-Small）已跑通，语音端到端延迟达标
- [ ] 已封装常驻服务 `ai_runtime`，暴露本地控制与遥测接口（`/tmp/edgecam_ai.sock` 或 `127.0.0.1:9002`），支持运行时切换 V0/优化版模式

## 3. 整机运行检查命令

```bash
# 检查 mediamtx 端口 (RTSP 8554 / WebRTC 8889) 与网关端口 (8000) 是否空闲
ss -tulnp | grep -E "8554|8889|8000|9001|9002"

# 检查整机可用内存（启动前建议 ≥ 6.0 GB 空闲）
free -h

# 检查 SoC 温度传感器路径
head -n 1 /sys/class/thermal/thermal_zone*/type /sys/class/thermal/thermal_zone*/temp
```
