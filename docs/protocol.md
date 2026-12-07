# 跨项目统一接口契约（`protocol.md`）

> 本契约由三个并列项目共同遵守：
> - **`deskcam`（`media_engine`）**：消费控制命令 JSON、上报媒体遥测 JSON
> - **`edge_slm`（`ai_runtime`）**：产生控制命令 JSON、上报 AI 语音与推理遥测 JSON
> - **`edgecam_ai`（`gateway` + `web_ui`）**：转发命令、聚合状态、可视化展示与模式切换

---

## 1. 服务通信地址约定（本地回环 / Unix Socket）

| 服务 | 默认本地地址 | 说明 |
|---|---|---|
| `media_engine`（`deskcam`） | `http://127.0.0.1:9001`（或 `/tmp/edgecam_media.sock`） | 接收硬件控制命令，提供媒体遥测与高光 MP4 列表 |
| `ai_runtime`（`edge_slm`） | `http://127.0.0.1:9002`（或 `/tmp/edgecam_ai.sock`） | 提供语音/文本推理入口、运行模式切换与 AI 遥测流 |
| `mediamtx` | RTSP `:8554` / WebRTC `:8889/deskcam` | 音视频双轨实时推流与 WebRTC 播放 |
| `gateway`（`edgecam_ai`） | `http://0.0.0.0:8000` + `ws://0.0.0.0:8000/ws` | 对浏览器/局域网暴露统一 REST + WebSocket 与静态 Web 页面 |

---

## 2. 核心相机控制指令协议（6 个标准 Tool Schema）

`ai_runtime` 的端侧 SLM 经 GBNF 约束解码后，**必须**输出如下结构的 JSON；`gateway` 将 `actions` 逐条转发给 `media_engine` 执行：

```json
{
  "request_id": "req_20261215_160102_001",
  "transcript": "太暗了调亮一点，拉近到一点八倍，把刚才十五秒存成高光",
  "actions": [
    {
      "tool": "set_exposure",
      "args": {
        "mode": "low_light",
        "ev": 2
      }
    },
    {
      "tool": "set_zoom",
      "args": {
        "ratio": 1.8
      }
    },
    {
      "tool": "save_highlight",
      "args": {
        "pre_sec": 15,
        "tag": "夜景高光"
      }
    }
  ],
  "reply": "已开启低光增亮，变焦 1.8 倍，并保存最近 15 秒高光片段。"
}
```

### 2.1 6 个工具参数范围与合法性约束

| Tool 名称 | 参数定义与取值范围 | `media_engine` 真实硬件动作 |
|---|---|---|
| `set_exposure` | `mode`: `"auto" \| "manual" \| "low_light"`；`ev`: 整数 `-3` ~ `+3` | 调用 V4L2 `VIDIOC_S_CTRL` 真实调节摄像头曝光模式与亮度/曝光值 |
| `set_zoom` | `ratio`: 浮点数 `1.0` ~ `3.0`（步进 0.1） | 调用 RK3588 **RGA** 硬件按中心区域零拷贝裁剪并缩放到 720p 输出 |
| `set_bitrate` | `kbps`: 整数 `1000` ~ `8000` | 动态调整 RK3588 **MPP** H.264 编码器目标码率 |
| `toggle_record` | `enable`: 布尔 `true \| false` | 开启/停止本地连续分段 MP4 录制 |
| `save_highlight` | `pre_sec`: 整数 `5` ~ `30`（默认 `15`）；`tag`: 字符串（≤ 32 字符） | 从 H.264 + AAC 环形内存缓冲按 **IDR 关键帧对齐**，重排 PTS/DTS 并封装为真实有声 MP4 落盘 |
| `get_status` | `{}`（无参） | 返回当前 FPS、曝光、变焦倍率、码率、录盘状态与高光数量 |

### 2.2 `media_engine` 执行响应格式

```json
{
  "request_id": "req_20261215_160102_001",
  "ok": true,
  "exec_ms": 4.2,
  "results": [
    {"tool": "set_exposure", "ok": true},
    {"tool": "set_zoom", "ok": true},
    {
      "tool": "save_highlight",
      "ok": true,
      "file": "highlights/hl_20261215_160102.mp4",
      "duration_sec": 15.2,
      "av_sync_offset_ms": 8.5
    }
  ]
}
```

---

## 3. 统一遥测数据格式（供 CSV 压测与 Web 实时瀑布图共用）

### 3.1 媒体遥测事件（每秒推送 1 次：`type = "media_metrics"`）

```json
{
  "type": "media_metrics",
  "ts_ms": 1796630462000,
  "fps": 30.0,
  "frame_interval_p50_ms": 33.3,
  "frame_interval_p99_ms": 35.8,
  "decode_p50_ms": 1.5,
  "rga_p50_ms": 0.9,
  "encode_p50_ms": 2.1,
  "drop_frames_total": 0,
  "rss_mb": 142.5,
  "camera_state": {
    "exposure_mode": "low_light",
    "ev": 2,
    "zoom_ratio": 1.8,
    "bitrate_kbps": 4000,
    "recording": true
  }
}
```

### 3.2 AI 语音与推理遥测事件（每次指令触发推送 1 次：`type = "ai_metrics"`）

```json
{
  "type": "ai_metrics",
  "ts_ms": 1796630462650,
  "request_id": "req_20261215_160102_001",
  "profile": "v4_optimized",
  "backend": "rkllm_npu_2core",
  "quant": "w4a16",
  "kv_cache_hit": true,
  "transcript": "太暗了调亮一点，拉近到一点八倍，把刚才十五秒存成高光",
  "vad_ms": 105.0,
  "asr_ms": 82.4,
  "prefill_ms": 36.2,
  "ttft_ms": 41.5,
  "decode_ms": 195.0,
  "exec_ms": 4.2,
  "total_e2e_ms": 422.8,
  "prompt_tokens": 580,
  "cached_tokens": 542,
  "gen_tokens": 46,
  "decode_tps": 23.6,
  "rss_mb": 1820.0
}
```

### 3.3 整机系统遥测事件（每秒推送 1 次：`type = "sys_metrics"`）

```json
{
  "type": "sys_metrics",
  "ts_ms": 1796630462000,
  "cpu_little_pct": 18.4,
  "cpu_big_pct": 31.2,
  "npu_core0_pct": 0,
  "npu_core1_pct": 45,
  "npu_core2_pct": 42,
  "mem_used_mb": 3680,
  "mem_total_mb": 7890,
  "soc_temp_c": 54.5
}
```

---

## 4. 运行模式热切换接口（用于现场 A/B 对比演示）

`POST /api/ai/mode`（由 `gateway` 转发至 `ai_runtime`）：

```json
{
  "profile": "v0_baseline | v4_optimized"
}
```

- `v0_baseline`：纯 CPU 未优化基线（无 KV 前缀缓存、无大核隔离，直观展示高延迟与高 CPU 抢占）
- `v4_optimized`：全套优化模式（微调量化 + GBNF 约束 + KV-Cache 前缀缓存 + 异构绑核）
