# GPSTest Integration Skill for Claude Code

> 🛰️ 基于 [barbeau/gpstest](https://github.com/barbeau/gpstest) 源码逐文件分析，四档代码方案让你的 App 快速接入 GNSS/GPS 功能。

## 这是什么？

这是一个 **Claude Code Skill**，当你对 Claude Code 说"给我的 App 加 GPS 功能"、"怎么获取卫星信噪比"、"想读 NMEA 原始数据"时，它会自动使用这份知识库，给出可直接复制到项目中的代码。

## 四档代码方案

| 档位 | 代码量 | 能拿到什么 |
|------|--------|-----------|
| 🥉 第零档 | ~8 行 | 经纬度 + 精度 + 海拔 + 速度 + 方向 |
| 🥈 青铜档 | ~12 行 | + 卫星数 + 首次定位耗时(TTFF) + 定位类型 |
| 🥇 白银档 | ~25 行 | + 每颗卫星详情(SNR/仰角/方位角/星座) + NMEA 原始语句 |
| 🏆 黄金档 | ~40 行 | + 伪距率 + 载波相位 + DOP(PDOP/HDOP/VDOP) + 导航电文 |

## 核心发现

GPSTest 使用**纯 Android `LocationManager` API**，不依赖 Google Play Services，通过 Kotlin `callbackFlow` 把 6 条回调式管道包装成 `Flow`：

```
LocationManager
├── requestLocationUpdates(GPS_PROVIDER)     → 定位结果
├── registerGnssStatusCallback()             → 卫星状态
├── addNmeaListener()                        → NMEA 原始语句
├── registerGnssMeasurementsCallback()       → 伪距/载波相位/多普勒
├── registerGnssNavigationMessageCallback()  → 星历/历书
└── registerAntennaInfoListener() [API 30+]  → 天线相位中心
```

## 如何使用

### 方式一：在 Claude Code 中使用（推荐）

1. 将 `gpstest-integration.md` 放入你项目的 `.claude/skills/` 目录
2. 在 `CLAUDE.md` 中添加触发词配置
3. 对 Claude Code 说 "给我的 App 加 GPS 卫星信息显示功能"

### 方式二：直接阅读

打开 `gpstest-integration.md` 即可，文件包含：
- 📊 功能清单（10 项可接入功能）
- 🗂️ 文件映射表（GPSTest 仓库中每个文件管什么）
- 📝 四档完整代码（可直接复制）
- 🔑 callbackFlow 包装模式剖析
- ⚠️ 9 大注意事项（API 兼容性、权限、国产ROM、省电等）
- 📦 最小依赖清单

## 许可

基于 GPSTest [Apache 2.0](https://github.com/barbeau/gpstest/blob/master/LICENSE) 许可证，本 Skill 可自由集成到商业/非商业项目中。

---

🤖 本 Skill 由 Claude Code 根据 [barbeau/gpstest](https://github.com/barbeau/gpstest) 源码分析生成。
