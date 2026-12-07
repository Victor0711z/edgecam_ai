# results

本目录用于存放 `edgecam_ai` 整机整合与并发压测的定量实测数据，命名约定与 `deskcam`、`edge_slm` 保持一致：

```text
results/<阶段>/<对照组或版本>/<日期_时间>/
例：results/i4/video_only/20261228_1400/
    results/i4/concurrent_no_pin/20261228_1500/
    results/i4/concurrent_pinned_30min/20261228_1600/
```

每次并发压测目录建议包含：
1. `media_stats.csv`：每秒视频 FPS、帧间隔 p50/p99、编解码耗时、音画同步偏差、媒体进程 RSS
2. `ai_stats.csv`：每次语音/SLM 请求的 `vad_ms / asr_ms / prefill_ms / ttft_ms / decode_ms / tps / rss_mb`
3. `sys_thermal.csv`：整机内存、各核 CPU 利用率、NPU 利用率、SoC 温度与频率曲线
4. `note.txt`：一句话记录本次绑核/模式配置与核心结论

> 大体积 MP4 高光录像与模型权重不要放进 Git，`.gitignore` 已排除。
