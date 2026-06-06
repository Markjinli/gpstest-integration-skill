---
name: gpstest-integration
description: |
  基于 GPSTest (barbeau/gpstest) 源码分析，提供 Android 原生 GNSS/GPS 功能集成 Skill。
  覆盖从"仅取经纬度"到"伪距+载波相位+DOP+星历"的全档位代码方案，
  含文件映射表、权限配置、依赖清单、API 级别兼容性和常见陷阱。

  触发词："GPS"、"GNSS"、"定位"、"卫星"、"NMEA"、"伪距"、"载波相位"、
  "gpstest"、"GPSTest"、"GPS Test"、"GpsStatus"、"GnssStatus"、
  "LocationManager"、"原始测量"、"卫星信噪比"、"DOP"、"星历"、"北斗"
---

# GPSTest 源码集成 Skill — 给你的 App 加 GNSS 能力

> 基于 [barbeau/gpstest](https://github.com/barbeau/gpstest) 源码逐文件分析提取
> 分析日期：2026-06-05 | 仓库语言：Kotlin 67% / Java 30%

---

## 🎯 核心发现：GPSTest 用什么方式获取数据？

### 一句话总结

> **纯 Android `LocationManager` API，无 Google Play Services 依赖，用 Kotlin `callbackFlow` 把 6 条回调式管道包装成 `Flow`，任何 AOSP 设备都能跑。**

```
┌──────────────────────────────────────────────────────┐
│              Android LocationManager                  │
│  (android.location.LocationManager)                  │
├──────────────────────────────────────────────────────┤
│                                                      │
│  ┌─ requestLocationUpdates(GPS_PROVIDER)              │
│  │   → Location (经纬度/海拔/速度/方向/精度)          │
│  │                                                    │
│  ┌─ registerGnssStatusCallback()                     │
│  │   → GnssStatus (每颗卫星的星座/SNR/仰角/方位角)    │
│  │                                                    │
│  ┌─ addNmeaListener()                                │
│  │   → NMEA 原始语句 ($GPGGA/$GPRMC/$GPGSV/...)      │
│  │                                                    │
│  ┌─ registerGnssMeasurementsCallback()               │
│  │   → GnssMeasurementsEvent (伪距/载波相位/多普勒)   │
│  │                                                    │
│  ┌─ registerGnssNavigationMessageCallback()          │
│  │   → GnssNavigationMessage (星历/历书)              │
│  │                                                    │
│  └─ registerAntennaInfoListener()  [API 30+]         │
│      → GnssAntennaInfo (天线相位中心/增益)            │
│                                                      │
└──────────────────────────────────────────────────────┘
```

**为什么不用 FusedLocationProviderClient（Google Play Services）？**
- 不需要 Google Play Services → 兼容所有 AOSP 设备（华为鸿蒙、去 GMS 设备、国产 ROM）
- 能拿到 GNSS 原始数据（伪距、载波相位、NMEA），Fused API 只能拿过滤后的 `Location`
- 不依赖外部 APK 更新

---

## 📊 功能清单：你的 App 能加上什么？

| # | 功能 | 数据来源 | 最低 API | 代码量 |
|---|------|---------|----------|--------|
| 1 | 基本定位（经纬度+精度+海拔+速度+方向） | `requestLocationUpdates` | 任意 | ~8 行 |
| 2 | 卫星数 + 首次定位耗时(TTFF) | `GnssStatus.Callback` | 24 (N) | ~12 行 |
| 3 | 每颗卫星详情（SNR/仰角/方位角/星座/是否在用） | `GnssStatus` 逐颗迭代 | 24 (N) | ~20 行 |
| 4 | NMEA 原始语句（GGA/RMC/GSV/GSA） | `addNmeaListener` | 24 (N) | ~25 行 |
| 5 | 原始 GNSS 测量值（伪距率/载波相位/多普勒） | `GnssMeasurementsEvent.Callback` | 24 (N) | ~35 行 |
| 6 | DOP 值（PDOP/HDOP/VDOP） | NMEA `$GPGSA` 解析 | 24 (N) | ~40 行 |
| 7 | 导航电文（星历/历书） | `GnssNavigationMessage.Callback` | 24 (N) | ~45 行 |
| 8 | 天线信息（相位中心偏移/增益校正） | `AntennaInfo.Listener` | 30 (R) | ~50 行 |
| 9 | 双频 GNSS（L1+L5/E5a） | 功能 5 的 `carrierFrequencyHz` 字段 | 26 (O) | 复用功能5 |
| 10 | 设备传感器（方位角/倾角补偿） | `SensorManager` | 任意 | +15 行 |

---

## 🗂️ 文件映射表：哪个文件管什么事？

### 核心数据管道（library/data/）

| 源文件 | 类名 | 管什么数据 | 关键 API |
|--------|------|-----------|---------|
| `SharedLocationManager.kt` | `SharedLocationManager` | Location（定位结果） | `requestLocationUpdates(GPS_PROVIDER, ...)` |
| `SharedGnssStatusManager.kt` | `SharedGnssStatusManager` | 卫星状态列表 | `registerGnssStatusCallback(...)` |
| `SharedNmeaManager.kt` | `SharedNmeaManager` | NMEA 原始语句 | `addNmeaListener(...)` |
| `SharedGnssMeasurementManager.kt` | `SharedGnssMeasurementManager` | 原始 GNSS 测量值 | `registerGnssMeasurementsCallback(...)` |
| `SharedNavMessageManager.kt` | `SharedNavMessageManager` | 导航电文（星历/历书） | `registerGnssNavigationMessageCallback(...)` |
| `SharedAntennaManager.kt` | `SharedAntennaManager` | 天线信息 (API 30+) | `registerAntennaInfoListener(...)` |
| `SharedSensorManager.kt` | `SharedSensorManager` | 方位/倾角传感器 | `SensorManager.registerListener(...)` |
| `LocationRepository.kt` | `LocationRepository` | **门面**：统一暴露所有 Flow | 委托给以上 7 个 Manager |

### 数据模型（library/model/）

| 源文件 | 说明 |
|--------|------|
| `SatelliteStatus.kt` | 单颗卫星快照（从 GnssStatus 提取） |
| `SatelliteGroup.kt` | 按星座（GPS/GLONASS/北斗/Galileo）分组的卫星列表 |
| `Satellite.kt` | 卫星显示模型 |
| `SatelliteMetadata.kt` | 卫星功能特性标记（支持哪些信号等） |
| `SatelliteName.java` | SBAS 卫星名称映射表 |
| `GnssType.java` | GNSS 星座类型枚举（GPS=1, GLONASS=2, ...） |
| `ConstellationType.java` | 星座类型常量 |
| `DilutionOfPrecision.java` | DOP 值模型（PDOP/HDOP/VDOP） |
| `NmeaWithTime.kt` | 带时间戳的 NMEA 句子 |
| `MeasuredError.kt` | 测量误差模型 |
| `AvgError.kt` | 平均误差模型 |
| `Orientation.kt` | 设备朝向模型 |
| `CoordinateType.kt` | 坐标格式枚举 |

### 工具类（library/util/）

| 源文件 | 说明 |
|--------|------|
| `SatelliteUtils.java` | 卫星功能检测（是否支持载波相位/AGC/天线信息） |
| `SatelliteUtil.kt` | Kotlin 版卫星工具（创建唯一卫星键等） |
| `LocationUtils.java` | 定位打印 & 坐标校验 |
| `CarrierFreqUtils.java` | 载波频率标注（L1=1575.42MHz, L5=1176.45MHz, E1, B1 等） |
| `NmeaUtils.java` | NMEA 句子解析工具 |
| `MathUtils.java` | GNSS 数学计算（仰角/方位角转换等） |
| `FormatUtils.kt` | 数值格式化（经纬度/信噪比/频率等） |
| `BenchmarkUtils.kt` | GNSS 芯片能力基准测试 |
| `DateTimeUtils.kt` | GPS 时间 ↔ UTC 转换 |
| `IOUtils.java` | 文件 I/O 辅助 |

### UI 层（GPSTest/ui/ 和 library/ui/）

| 源文件 | 说明 |
|--------|------|
| `GpsTestFragment.kt` | **主界面**：绑定所有 Flow，渲染卫星天顶图 + 信号柱 |
| `GpsStatusFragment.kt` | 卫星状态列表页 |
| `GpsSkyView.kt` | 自定义 View：卫星天顶图（极坐标绘制） |
| `GpsSnrView.kt` | 自定义 View：卫星信噪比柱状图 |
| `MainActivity.kt` | 主 Activity：服务绑定 + 权限处理 |
| `ForegroundOnlyLocationService.kt` | 前台 Service：后台持续采集 GNSS 数据 |

### 关键依赖（Gradle）

```kotlin
// 核心依赖（按需选取）
implementation("androidx.core:core-ktx:1.x")        // LocationListenerCompat
implementation("androidx.lifecycle:lifecycle-service:2.x") // LifecycleService
implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.x") // callbackFlow
implementation("com.google.dagger:hilt-android:2.x") // DI（可选，替换为手动注入）

// GPSTest 还用了这些（非 GNSS 核心）：
// - osmdroid (地图显示)
// - MPAndroidChart (图表)
// - Google Material Design
```

---

## 📝 四个档位：完整可复制代码

> ⚠️ **统一前置条件**：`AndroidManifest.xml` 中声明 `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>`，运行时动态申请权限。

---

### 🥉 第零档（~8 行）— 只要经纬度+精度+海拔+速度

```kotlin
val lm = getSystemService(Context.LOCATION_SERVICE) as LocationManager
lm.requestLocationUpdates(
    LocationManager.GPS_PROVIDER,  // 只取 GPS，不用网络定位
    1000L,                          // 最小更新间隔 1 秒
    0f,                             // 最小位移 0 米（每 1 秒都给）
    { loc: Location ->
        // ★ 可用的字段：
        // loc.latitude          — 纬度 (double)
        // loc.longitude         — 经度 (double)
        // loc.accuracy          — 水平精度，单位 米 (float)
        // loc.altitude          — 海拔高度 (double)，有 GPS 修正
        // loc.speed             — 地面速度 m/s (float)
        // loc.bearing           — 方向角 (float)，0=北 90=东
        // loc.time              — GPS 时间戳 (long, Unix ms)
        // loc.elapsedRealtimeNanos — 开机以来纳秒 (long)，计算 Age 用
        val ageSec = (SystemClock.elapsedRealtimeNanos() - loc.elapsedRealtimeNanos) / 1e9
        print("lat=${loc.latitude} lng=${loc.longitude} ±${loc.accuracy}m " +
              "alt=${loc.altitude}m speed=${loc.speed}m/s age=${ageSec}s")
    },
    mainLooper  // 回调在主线程
)
```

**涉及 GPSTest 源文件**：`SharedLocationManager.kt:29-48`（`requestLocationUpdates` 调用模式）

---

### 🥈 青铜档（~12 行）— 位置 + 卫星数 + TTFF + 定位类型

```kotlin
val lm = getSystemService(Context.LOCATION_SERVICE) as LocationManager

// 管道1：位置（同第零档）
lm.requestLocationUpdates(LocationManager.GPS_PROVIDER, 1000L, 0f,
    { loc -> /* 同上 */ }, mainLooper
)

// 管道2：卫星状态
lm.registerGnssStatusCallback(ContextCompat.getMainExecutor(this),
    object : GnssStatus.Callback() {
        override fun onFirstFix(ttffMillis: Int) {
            // ★ TTFF = Time To First Fix（首次定位耗时）
            print("首次定位完成，耗时 ${ttffMillis / 1000.0}s")
        }

        override fun onSatelliteStatusChanged(status: GnssStatus) {
            var used = 0
            for (i in 0 until status.satelliteCount) {
                if (status.usedInFix(i)) used++
            }
            // status.satelliteCount — 可见卫星总数
            // used — 实际用于定位的卫星数
            print("可见: ${status.satelliteCount} 颗 / 使用: $used 颗")

            // ★ 每颗卫星的基础字段：
            // status.getSvid(i)                — PRN 编号 (int)
            // status.getConstellationType(i)    — 0=Unknown 1=GPS 2=SBAS
            //                                      3=Galileo 5=北斗 6=GLONASS ...
            // status.getCn0DbHz(i)             — 信噪比 dB-Hz (float)
            // status.getElevationDegrees(i)    — 仰角 (float)
            // status.getAzimuthDegrees(i)      — 方位角 (float)
            // status.usedInFix(i)              — 是否参与定位 (boolean)
            // status.hasAlmanacData(i)         — 是否有所书 (boolean)
            // status.hasEphemerisData(i)       — 是否有星历 (boolean)
            // status.getCarrierFrequencyHz(i)  — 载波频率 (float, API 26+)
        }

        override fun onStarted() { print("GNSS 监听已启动") }
        override fun onStopped() { print("GNSS 监听已停止") }
    }
)
```

**涉及 GPSTest 源文件**：`SharedGnssStatusManager.kt`（完整 GnssStatus 回调模式）

---

### 🥇 白银档（~25 行）— 位置 + 每颗卫星详情 + NMEA 原始语句

```kotlin
val lm = getSystemService(Context.LOCATION_SERVICE) as LocationManager

// 管道1：位置（同第零档，略）

// 管道2：卫星详情（同青铜档，展开每颗卫星）
lm.registerGnssStatusCallback(ContextCompat.getMainExecutor(this),
    object : GnssStatus.Callback() {
        override fun onSatelliteStatusChanged(status: GnssStatus) {
            val sats = (0 until status.satelliteCount).map { i ->
                SatelliteSnapshot(
                    svid = status.getSvid(i),
                    constellation = status.getConstellationType(i),
                    cn0DbHz = status.getCn0DbHz(i),
                    elevationDeg = status.getElevationDegrees(i),
                    azimuthDeg = status.getAzimuthDegrees(i),
                    usedInFix = status.usedInFix(i),
                    hasEphemeris = status.hasEphemerisData(i),
                    hasAlmanac = status.hasAlmanacData(i),
                    carrierFreqHz = if (Build.VERSION.SDK_INT >= 26)
                        status.getCarrierFrequencyHz(i) else 0f
                )
            }
            val used = sats.count { it.usedInFix }
            val byConstellation = sats.groupBy { constellationName(it.constellation) }
            // 输出：GPS:5/8used 北斗:3/6used GLONASS:2/3used Galileo:1/2used
            byConstellation.forEach { (name, list) ->
                print("$name:${list.count { it.usedInFix }}/${list.size} ")
            }
        }
    }
)

// 管道3：NMEA 原始语句
lm.addNmeaListener(ContextCompat.getMainExecutor(this)) { timestamp, nmea ->
    when {
        nmea.startsWith("\$GPGGA") -> {
            // ★ $GPGGA — 全球定位系统固定数据
            // 字段：UTC时间, 纬度, 经度, 定位质量(0=无效 1=GPS 2=DGPS),
            //       使用卫星数, HDOP, 海拔高度, 高程异常, DGPS站ID, 校验和
            val parts = nmea.split(",")
            if (parts.size > 9) {
                val quality = parts[6] // "0"/"1"/"2"
                val satsUsed = parts[7]
                val hdop = parts[8]
                print("GGA: quality=$quality sats=$satsUsed hdop=$hdop")
            }
        }
        nmea.startsWith("\$GPRMC") -> {
            // ★ $GPRMC — 推荐最小定位信息
            // 字段：UTC时间, 状态(A=有效/V=无效), 纬度, 经度, 速度(节),
            //       航向, 日期(ddmmyy), 磁偏角, 校验和
            val parts = nmea.split(",")
            if (parts.size > 8) {
                val status = parts[2] // "A" or "V"
                val speedKnots = parts[7]
                print("RMC: status=$status speed=${speedKnots}kt")
            }
        }
        nmea.startsWith("\$GPGSV") -> {
            // ★ $GPGSV — 可见卫星信息（每句最多4颗，可能多句）
            // 字段：总句数, 当前句号, 总卫星数,
            //       [PRN, 仰角, 方位角, SNR] × 1~4, 校验和
        }
        nmea.startsWith("\$GPGSA") -> {
            // ★ $GPGSA — GPS DOP 和活动卫星
            // ★ DOP 值从这里取！(见黄金档)
        }
        nmea.startsWith("\$GPVTG") -> {
            // ★ $GPVTG — 对地航向和速度
        }
    }
}

// 数据类
data class SatelliteSnapshot(
    val svid: Int, val constellation: Int, val cn0DbHz: Float,
    val elevationDeg: Float, val azimuthDeg: Float,
    val usedInFix: Boolean, val hasEphemeris: Boolean,
    val hasAlmanac: Boolean, val carrierFreqHz: Float
)

fun constellationName(type: Int) = when(type) {
    1 -> "GPS"; 2 -> "SBAS"; 3 -> "Galileo"
    4 -> "QZSS"; 5 -> "北斗"; 6 -> "GLONASS"
    7 -> "IRNSS"; else -> "Unknown"
}
```

**涉及 GPSTest 源文件**：
- `SharedNmeaManager.kt`（NMEA 注册模式）
- `NmeaUtils.java` / `NmeaWithTime.kt`（NMEA 封装模式）
- `GnssType.java` / `ConstellationType.java`（星座常量）
- `SatelliteStatus.kt`（卫星快照模型）

---

### 🏆 黄金档（~40 行）— 全部：伪距 + 载波相位 + DOP + 导航电文

```kotlin
val lm = getSystemService(Context.LOCATION_SERVICE) as LocationManager

// 管道1+2：位置 + 卫星详情（同白银档，略）

// 管道3：NMEA（白银档的 $GPGGA/$GPRMC 部分同上，补充 $GPGSA DOP 解析）
lm.addNmeaListener(ContextCompat.getMainExecutor(this)) { _, nmea ->
    if (nmea.startsWith("\$GPGSA")) {
        val parts = nmea.split(",")
        if (parts.size > 17) {
            // ★ $GPGSA 字段：
            // parts[1]  — 模式 (M=手动 A=自动)
            // parts[2]  — 定位类型 (1=无 2=2D 3=3D)
            // parts[3..14] — 使用的卫星 PRN 列表
            // parts[15] — PDOP (Position Dilution of Precision)
            // parts[16] — HDOP (Horizontal DOP)
            // parts[17] — VDOP (Vertical DOP, 去掉*校验和)
            val fixType = parts[2].toIntOrNull() ?: 0
            val pdop = parts[15].toFloatOrNull() ?: 0f
            val hdop = parts[16].toFloatOrNull() ?: 0f
            val vdop = parts[17].split("*")[0].toFloatOrNull() ?: 0f
            // DOP 越小越好：<1=理想, 1-2=优秀, 2-5=良好, 5-10=一般, >10=差
            print("Fix=${fixType}D  PDOP=$pdop  HDOP=$hdop  VDOP=$vdop")
        }
    }
}

// 管道4：原始 GNSS 测量值（伪距率 + 载波相位 + 多普勒）
lm.registerGnssMeasurementsCallback(ContextCompat.getMainExecutor(this),
    object : GnssMeasurementsEvent.Callback() {
        override fun onGnssMeasurementsReceived(event: GnssMeasurementsEvent) {
            // ★ event.clock — GnssClock（接收机钟信息）
            //    .getTimeNanos()         接收机时钟
            //    .getFullBiasNanos()     GPS周内时偏置
            //    .getBiasNanos()         亚纳秒偏置 (API 26+)
            //    .getLeapSecond()        闰秒 (API 26+)

            event.measurements.forEach { m ->
                // ★ GnssMeasurement 关键字段：
                val svid = m.svid                          // 卫星 PRN
                val cn0 = m.cn0DbHz                        // 信噪比 (dB-Hz)
                val constellation = m.constellationType     // 星座类型
                val state = m.state                        // 跟踪状态位掩码
                val timeNanos = m.receivedSvTimeNanos      // 收到卫星信号时刻的卫星时间

                // 伪距率 (m/s) — 可用于多普勒测速
                val prr = if (m.hasPseudorangeRateMetersPerSecond())
                    m.pseudorangeRateMetersPerSecond else 0.0
                // 注：Android 不直接给伪距(米)，需自行计算：
                // pseudorange = (receiverTime - receivedSvTimeNanos) * speedOfLight

                // 载波相位累积值 (米)
                val adr = if (m.accumulatedDeltaRangeState ==
                    GnssMeasurement.ADR_STATE_VALID) {
                    m.accumulatedDeltaRangeMeters
                } else Double.NaN

                // 载波频率 — 判断 L1/L5/E5a/B1 的关键
                val freq = if (m.hasCarrierFrequencyHz())
                    m.carrierFrequencyHz else 0f
                // 常见频率：GPS L1=1.57542e9, L5=1.17645e9
                //          Galileo E1=1.57542e9, E5a=1.17645e9
                //          北斗 B1I=1.561098e9, B2a=1.17645e9

                // 自动增益控制 (dB) (API 26+)
                val agc = if (Build.VERSION.SDK_INT >= 26 && m.hasAutomaticGainControlLevelDb())
                    m.automaticGainControlLevelDb else Float.NaN

                // 多普勒频移 (m/s) (API 26+)
                val doppler = if (Build.VERSION.SDK_INT >= 26 && m.hasCarrierFrequencyHz())
                    m.pseudorangeRateMetersPerSecond else 0.0

                print("SV$svid cn0=$cn0 prr=$prr ADR=$adr freq=${freq/1e6}MHz")
            }
        }
    }
)

// 管道5：导航电文（星历/历书数据）
lm.registerGnssNavigationMessageCallback(ContextCompat.getMainExecutor(this),
    object : GnssNavigationMessage.Callback() {
        override fun onGnssNavigationMessageReceived(msg: GnssNavigationMessage) {
            // ★ GnssNavigationMessage 关键字段：
            // msg.svid                    — 卫星 PRN
            // msg.type                    — 0=Unknown 1=GPS L1 C/A 2=L2-CL ...
            // msg.status                  — 导航消息状态
            // msg.messageId               — 导航消息子帧 ID
            // msg.submessageId            — 子消息 ID
            // msg.data                    — 原始导航电文数据 (byte[])
            val navType = when(msg.type) {
                1 -> "GPS L1 C/A"; 2 -> "GPS L2-CL"; 3 -> "GPS L5-CNAV"
                4 -> "GPS L2-CM"; 5 -> "GPS L5-CNAV2"; 6 -> "GAL I/NAV"
                7 -> "GAL F/NAV"; 8 -> "BDS D1"; 9 -> "BDS D2"
                10 -> "GLO C/A"; 11 -> "QZS L1 C/A"; else -> "Unknown(${msg.type})"
            }
            print("NavMsg SV${msg.svid} type=${navType}")
        }
    }
)

// 管道6：天线信息 (仅 API 30+ / Android 11+)
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    // ★ 需要先检查设备是否支持
    if (SatelliteUtils.isGnssAntennaInfoSupported(lm)) {
        val executor = ContextCompat.getMainExecutor(this)
        val antennaCallback = object : GnssAntennaInfo.Listener {
            override fun onGnssAntennaInfoReceived(antennaInfos: MutableList<GnssAntennaInfo>) {
                antennaInfos.forEach { info ->
                    // info.carrierFrequencyMHz         — 载波频率 (MHz)
                    // info.phaseCenterOffset           — 天线相位中心偏移 (PnPO)
                    // info.phaseCenterVariationCorrections — 相位中心变化校正 (PCV)
                    // info.signalGainCorrections       — 信号增益校正
                    print("天线 info: freq=${info.carrierFrequencyMHz}MHz " +
                          "PCO=${info.phaseCenterOffset}")
                }
            }
        }
        lm.registerAntennaInfoListener(executor, antennaCallback)
    }
}

// ★ DOP 等级判断工具
fun dopQuality(pdop: Float) = when {
    pdop < 1f -> "理想"; pdop < 2f -> "优秀"; pdop < 5f -> "良好"
    pdop < 10f -> "一般"; else -> "差"
}
```

**涉及 GPSTest 源文件**：
- `SharedGnssMeasurementManager.kt`（完整测量值回调 + API 分支）
- `SharedNavMessageManager.kt`（导航电文注册模式）
- `SharedAntennaManager.kt`（天线信息注册模式，API 30+）
- `SatelliteUtils.java`（`isGnssAntennaInfoSupported` 等能力检测）

---

## 🔑 关键时刻：GPSTest 用 `callbackFlow` 包装回调的精髓

GPSTest 最值得学习的设计模式是把 Android 回调 API 转成 Kotlin Flow：

```kotlin
// ★ 核心模式（所有 6 个 Shared*Manager 都用这个）
@ExperimentalCoroutinesApi
private val _dataFlow = callbackFlow {
    val lm = context.getSystemService(Context.LOCATION_SERVICE) as LocationManager
    val callback = /* OnNmeaMessageListener / GnssStatus.Callback / ... */ { data ->
        trySend(data)  // 回调数据 → Flow 发射
    }

    if (!hasPermission()) close()          // 无权限 → 关闭
    lm.registerXxxListener(callback)       // 注册监听

    awaitClose {
        lm.unregisterXxxListener(callback) // Flow 停止 → 自动注销
    }
}.shareIn(externalScope, replay = 0, started = SharingStarted.WhileSubscribed())

fun dataFlow(): Flow<YourData> = _dataFlow
```

**这样做的好处**：
| 问题 | 传统回调方案 | GPSTest Flow 方案 |
|------|-------------|-------------------|
| 内存泄漏 | 忘记 removeListener → 泄漏 | `awaitClose` 自动注销 |
| 生命周期 | Activity/Fragment 手动绑定 | `flowWithLifecycle` 一行绑定 |
| 多消费者 | 需要自己分发 | `shareIn` 一对多广播 |
| 省电 | 需手动启停 | `WhileSubscribed` 无观察者自动停 |
| 线程切换 | Handler/Looper 手动管理 | `flowOn(Dispatchers.Default)` |

---

## ⚠️ 关键注意事项

### 1. API 级别兼容性

| 功能 | 最低 API | 备注 |
|------|---------|------|
| `GnssStatus.Callback` | 24 (N) | 替代已废弃的 `GpsStatus.Listener` |
| `GnssMeasurementsEvent.Callback` | 24 (N) | API 30+ 需用新注册方法 |
| `addNmeaListener` | 24 (N) | API 30+ 用 Executor 版本 |
| `GnssAntennaInfo.Listener` | 30 (R) | 需要 `hasAntennaInfo()` |
| 双频支持检测 | 26 (O) | 通过 `getCarrierFrequencyHz()` 判断 |
| `GnssMeasurementRequest.Builder` | 31 (S) | `setFullTracking()` 强制全星座跟踪 |
| `FOREGROUND_SERVICE_TYPE_LOCATION` | 29 (Q) | 后台定位前台服务类型 |

```kotlin
// ★ GPSTest 的 API 分叉模式（每个 Manager 都用）
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.R) {
    lm.registerGnssStatusCallback(ContextCompat.getMainExecutor(context), callback)
} else {
    lm.registerGnssStatusCallback(callback, Handler(Looper.getMainLooper()))
}
```

### 2. 权限处理

```xml
<!-- AndroidManifest.xml -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<!-- 以下按需添加 -->
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_BACKGROUND_LOCATION" /> <!-- API 29+ -->
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_LOCATION" /> <!-- API 29+ -->
```

```kotlin
// GPSTest 的权限检查模式（SharedLocationManager.kt:39-41）
if (!context.hasPermission(Manifest.permission.ACCESS_FINE_LOCATION) ||
    !context.hasPermission(Manifest.permission.ACCESS_COARSE_LOCATION)) {
    close()  // Flow 直接关闭，不抛异常
}
```

### 3. Provider 选择

GPSTest 只用 `LocationManager.GPS_PROVIDER`，**不用** `LocationManager.NETWORK_PROVIDER` 或 `LocationManager.FUSED_PROVIDER`。原因：
- GPS_PROVIDER → 纯 GNSS 芯片数据，不会被 WiFi/基站污染
- 能拿到 NMEA 和原始测量值（FUSED 不行）
- 适合 GNSS 专业场景（测绘、授时、信号分析）

```kotlin
// ★ GPSTest 的 provider 选择（SharedLocationManager.kt:35）
locationManager.requestLocationUpdates(
    LocationManager.GPS_PROVIDER,  // ← 就是这里
    minTimeMillis(context, prefs),
    minDistance(context, prefs),
    callback,
    context.mainLooper
)
```

### 4. GPS 时间 vs 系统时间

```kotlin
// ★ 计算定位数据的新鲜度
val ageNanos = SystemClock.elapsedRealtimeNanos() - location.elapsedRealtimeNanos
val ageSeconds = ageNanos / 1_000_000_000.0

// GPS 时间戳在 GnssClock 中：
// gpsTimeNanos = clock.timeNanos - clock.fullBiasNanos
// 转换到 Unix epoch 需加闰秒 (通常是 18 秒)
```

### 5. NMEA 校验和验证

```kotlin
// ★ NMEA 校验和（$ 和 * 之间字符的 XOR）
fun isValidNmea(sentence: String): Boolean {
    val starIdx = sentence.lastIndexOf('*')
    if (starIdx < 0) return false
    val expected = sentence.substring(starIdx + 1).toIntOrNull(16) ?: return false
    var checksum = 0
    for (i in 1 until starIdx) checksum = checksum xor sentence[i].code
    return checksum == expected
}
```

### 6. 内存管理

```kotlin
// ❌ 错误：匿名对象可能导致 GC 回收导致回调消失
lm.registerGnssStatusCallback(
    object : GnssStatus.Callback() { /* ... */ }
)  // 这个匿名对象没有强引用，可能被 GC！

// ✅ 正确：保持强引用
private val gnssCallback = object : GnssStatus.Callback() { /* ... */ }
lm.registerGnssStatusCallback(executor, gnssCallback)
// 在 onDestroy 中注销
lm.unregisterGnssStatusCallback(gnssCallback)
```

### 7. UI 必须注意线程

```
LocationManager 回调默认在调用线程 → GPSTest 用 mainLooper 注册
                               → 回调直接到主线程 → 可直接更新 UI
但是！如果用了 Flow 的 flowOn(Dispatchers.Default) → 需切回主线程
```

```kotlin
// ★ 推荐：在 Service/ViewModel 中收集，通过 StateFlow 暴露给 UI
// 模式来自 SharedGnssStatusManager.kt
private val _fixState = MutableStateFlow<FixState>(FixState.NotAcquired)
val fixState: StateFlow<FixState> = _fixState

// UI 中：
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        manager.fixState.collect { state ->
            when (state) {
                is FixState.Acquired -> textView.text = "定位中 (TTFF=${state.ttff}ms)"
                is FixState.NotAcquired -> textView.text = "等待定位..."
            }
        }
    }
}
```

### 8. 国产 ROM 特殊问题

| 问题 | 影响 | 缓解方案 |
|------|------|---------|
| MIUI 后台限制 | Service 被冻结后 GNSS 数据中断 | 前台 Service + startForeground 定时重调 |
| ColorOS 省电 | 熄屏后 LocationManager 停止回调 | 引导用户加白名单 |
| 华为 HMS 设备 | `GpsStatus.Listener` 可能返回空 | 使用新 API `GnssStatus.Callback` + API 24+ |
| 某些设备 NMEA 为 null | `addNmeaListener` 收不到数据 | 先检查 capability，有替代方案 |
| 部分 MTK 芯片 | 伪距/载波相位精度差 | 用 `GnssMeasurement` 的 `state` 位掩码过滤 |

### 9. 省电策略

```kotlin
// ★ GPSTest 的 WhileSubscribed() 策略：
// - 5 秒内无订阅者 → 停止 GPS 监听
// - 新订阅者加入 → 自动恢复
// - 比手动 start/stop 更安全

// 调整为 WhileSubscribed(5000) 即 5 秒延迟
.shareIn(scope, replay = 0, started = SharingStarted.WhileSubscribed(5000))
```

---

## 📦 最小依赖清单

如果要最精简地接入 GPSTest 的 GNSS 功能，你只需要：

```kotlin
// build.gradle.kts
dependencies {
    implementation("androidx.core:core-ktx:1.12.0")     // LocationListenerCompat
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3") // Flow
    // 以上 2 个够了，不需要 Hilt/Play Services/osmdroid/MPAndroidChart
}
```

从 GPSTest 仓库直接复制以下文件即可（无需整个仓库）：

```
library/src/main/java/com/android/gpstest/library/
├── data/
│   ├── SharedLocationManager.kt      ← 定位
│   ├── SharedGnssStatusManager.kt    ← 卫星状态
│   ├── SharedNmeaManager.kt          ← NMEA（可选）
│   ├── SharedGnssMeasurementManager.kt ← 原始测量（可选）
│   ├── SharedNavMessageManager.kt    ← 导航电文（可选）
│   └── SharedAntennaManager.kt       ← 天线（可选, API 30+）
├── model/
│   ├── GnssType.java                 ← 星座类型枚举
│   ├── ConstellationType.java        ← 星座常量
│   ├── NmeaWithTime.kt               ← NMEA 模型
│   └── SatelliteStatus.kt            ← 卫星快照模型
└── util/
    ├── SatelliteUtils.java           ← 卫星能力检测
    └── PermissionUtil.kt             ← 权限检查扩展
```

---

## 🔗 参考链接

| 资源 | 链接 |
|------|------|
| GPSTest 仓库 | https://github.com/barbeau/gpstest |
| Android GNSS 官方文档 | https://developer.android.com/develop/sensors-and-location/sensors/gnss |
| NMEA 协议参考 | https://gpsd.gitlab.io/gpsd/NMEA.html |
| 原始 GNSS 测量值分析工具 | https://github.com/google/gps-measurement-tools |
| RINEX 格式（用于输出原始 GNSS 数据） | https://igs.org/formats-and-standards/ |

---

**⚠️ 以上代码片段基于 GPSTest Apache 2.0 许可证，可自由集成到商业/非商业项目中，需保留版权声明。GPS 定位精度受设备硬件、环境（开阔天空/城市峡谷/室内）、电离层和卫星几何分布影响，测试数据仅供参考。**
