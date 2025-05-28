# 流媒体全平台开发计划

## 一、开发目标
- **平台支持**：
  - PC端：Windows x86、Linux x86/ARM
  - 移动端：Android Pad（支持4K@30fps,1080p@60fps硬解）
- **核心功能**：
  - RTMP推拉流/RTSP拉流/webrtc拉流
  - MP4音视频存储
  - 高精度抽帧（JPG）
- **性能指标**：
  - 4K@30fps ≤20Mbps码率
  - 低延时传输小于2s
  - 支持一个pad拉流（限制带宽）

## 二、开发顺序
`Ionic视频插件(RTSP) → 服务器x86 → Web → Linux x86/ARM`

## 三、详细任务排期

### PC端流媒体服务器开发
| 任务ID | 任务描述 | 技术要点 | 耗时 |
|--------|----------|----------|------|
| 1 | Windows拉流(网络视频源) | FFmpeg多协议支持 | 1天 |
| 2 | Windows 流媒体转发 | 流媒体模块集成 | 1天 |
| 3 | MP4音视频录制 | 分段存储/时间戳对齐 | 1.5天 |
| 4 | 抽帧保存 | 关键帧提取/QP控制 | 0.5天 |
| 5 | 跨平台SDK设计、github打包、测试 | CMake多平台编译/GitHub Actions | 1天 |

### Ionic6音视频插件开发
| 任务ID | 任务描述 | 技术要点 | 耗时 |
|--------|----------|----------|------|
| 6 | 开发环境搭建 | Capacitor+Android ionic6 | 0.5天 |
| 7 | Android原生插件开发 |  |  |
| 7.0 | RTSP拉流 | ffmpeg | 1天 |
| 7.1 | H264硬解码 | MediaCodec| 2天 |
| 7.2 | 视频解码渲染 | AAudio/OpenSL ES | 1.5天 |
| 7.3 | OpenGL ES渲染 | EGL上下文传递 | 2天 |
| 7.4 | JPG图片保存 | 质量参数控制(95+) | 1天 |
| 7.5 | MP4存储 | MediaMuxer同步写入 | 1.5天 |
| 7.6 | SDK设计、github打包、测试 | GitHub Actions  AAR包生成 | 1天 |

### Web端开发
| 任务ID | 任务描述 | 技术要点 | 耗时 |
|--------|----------|----------|------|
| 8.1 | 拉流SDK开发 | WebRTC | 2天 |
| 8.2 | SDK设计、github打包、测试 | GitHub Actions  | 1天 |

### 联调测试
| 任务ID | 任务描述 | 交付物 | 耗时 |
|--------|----------|--------|------|
| 9 | 全平台联调 | 接口兼容性报告 | 2天 |
| 10 | 系统自测 | Markdown测试报告 | 1天 |

## 四、交付物清单
1. **代码仓库**：
   - GitHub组织下分库：
     - `media-server`（PC端）
     - `ionic-media-plugin`（移动端）
     - `web-media-sdk`（Web端）
  - 自测报告
  - 接口说明