# vFilm 1.5

> 安装包统一在 [GitHub Releases](https://github.com/shanleiguang/vFilm/releases) 下载（`vFilm-v1.5.deb` / `vFilm-v1.5.zip`），本仓库只保留说明与截图。

iPhone 上的胶片模拟相机（通用包）：**iPhone 4 ~ iPhone 6 Plus**（armv7 + arm64 胖二进制）、iOS 6.1–10.3.x / iOS 12.5.x；手动曝光、15 种胶片、旁轴取景模式、启动模式、直方图、黑白滤镜、胶片日期戳。

![vFilm 界面截图](screenshot.png)

## 实拍样例

以下均为 vFilm 直出成片（iPhone 4，5MP，右下角日期戳 / 拍摄参数）：

![实拍样例](samples.jpg)

## 取景窗（旁轴）模式

底部右侧的镜头按钮改为三态循环：**关闭 → 全屏取景 → 旁轴取景 → 关闭**；也可在 Settings · Startup Mode 设为启动模式。

旁轴界面按**横向双手持机**设计（下图已旋转到横持视角）。竖屏下它是一张竖图，各部件按物理机身展开：

- **荔枝纹贴皮**占住竖屏左侧一大块（= 横持时的**机身底部/握持面**），贴皮边缘带内阴影与压边暗线；**金属上盖**是竖屏右侧窄条（= 横持时的**机身顶板**）；两者之间留一条分界压边线
- 上盖可**蚀刻填漆标题与小字**（默认 `Leitz` / `THE DECISIVE MOMENT`，横持时从上盖顶部往外读）、带**胶片计数器小圆窗**；贴皮可**烫印自己的照片**——见下文「旁轴机身自定义」
- **取景窗**在竖屏右上（= 横持时**上盖左侧**，即取景器位置）：96×128 圆角窗，黑铬斜面金属外框 + 内黑胶圈 + 玻璃反光/暗角，窗内有 Leica 风格 35mm / 50mm 亮框线；进入时默认中心对焦，点窗内可重新选取对焦
- 贴皮中央为 **Leica M6 风格 ISO 拨盘**（横持时位于机身正面中央）：固定数字圈与数字内侧刻度，白色空心三角指针随拖动旋转指出当前 ISO；拨盘中心显示当前胶片的**包装代表区域**（15 款胶片各一张圆形贴图），胶片名沿内圆底部弧线逐字排布；轻点中心打开胶片选项
- **悬浮快门拨盘**在贴皮右下（= 横持时**机身右前角**，右手拇指位置）：外圈钱币纹随拨动转动，内圈快门刻度以分母简化显示（`60 / 125 / 250 / 500 / 1k / 2k / 4k / 8k`），固定短粗横线指示当前档位；拖动外环调快门，中心白色快门键（带快门线螺口拟真细节）轻点拍摄
- **三态开关**在竖屏右下角（= 横持时**机身右下角**）；旁轴模式不显示水平仪与焦距图，直方图缩短显示在贴皮一角
- 旁轴模式隐藏底部工具栏与顶部曝光参数行；退出后恢复原布局

![取景窗模式](finder-mode.png)

## 适用机型与系统

本包内含两片二进制，系统按 CPU 架构自动选择：

| 架构 | 系统 | 机型 |
|---|---|---|
| armv7（iOS 6.1+） | iOS 6.1 – 10.3.x | iPhone 4 / 4S / 5 / 5c（已测 iPhone 4 iOS 6.1.3；iPhone 5 / 5c / 4S 已适配未真机验证） |
| arm64（iOS 12.5） | iOS 12.5 – 12.5.8 | iPhone 5s / 6 / 6+（已测 iPhone 6 iOS 12.5.8） |

| 项目 | 说明 |
|---|---|
| 环境 | iOS 6.1–10.3：已越狱（deb / zip 直接装）；iOS 12.5：需自签侧载（Sideloadly / AltStore） |
| 相机 | 后置单摄（不参与多摄/虚拟焦段）；前摄不参与拍摄 |

## 功能

### 启动模式（Settings · Startup Mode）
- **Lens Off（默认）**：启动后镜头关闭，取景中心显示深灰机械光圈图标，点击底部镜头按钮开启
- **Rangefinder**：启动后直接进入旁轴取景模式
- **Full Screen**：启动后直接进入全屏取景
- 冷启动与从后台返回均直接进入所选模式（无闪屏）；设置保存于 `vf.launchmode`

### 手动曝光
- **armv7 片（iPhone 4 / 4S / 5 / 5c，iOS 6.1–10.3.x）**：固定档位 —— **ISO**：80 / 125 / 250 / 500 / 1000；**快门**：1/1000 / 1/500 / 1/250 / 1/125 / 1/60 / 1/30 / 1/15 / 1/8（8 档）
  - iPhone 4（iOS 6.1.3 / 6.1.x）：切换后约 2 秒生效（需重启采集会话）
  - iPhone 5 / 5c（多停在 iOS 10.3.x）与 4S（iOS 9.x）：iOS 8+ 走公开 `setExposureModeCustom` API，**立即生效**（无需等 2 秒）
- **arm64 片（iPhone 5s / 6 / 6+，iOS 12.5.x）**：ISO / 快门候选由 `activeFormat` 自动探测并过滤（`Device & Lens` 分区可看范围与档数）
  - iPhone 5s / 6 / 6+（已测 iPhone 6）：ISO 32–1600（18 档）/ 快门 1/8000–1/2（13 档）；公开 API 立即生效
- 光圈固定（仅显示）：iPhone 4 f/2.8 · iPhone 4S / 5 / 5c f/2.4 · iPhone 5s / 6 / 6+ f/2.2

### 15 种胶片模拟

| 胶片 | 类型 | 风格 |
|---|---|---|
| Portra 400 | 彩负 | 暖调、低对比、柔和 |
| Superia 400 | 彩负 | 高对比、阴影偏青、颗粒明显 |
| Ektar 100 | 彩负 | 高饱和、冷暖分明 |
| Gold 200 | 彩负 | 暖金、日常感 |
| Velvia 50 | 反转 | 深黑、强对比、高饱和 |
| Provia 100F | 反转 | 中性干净 |
| Kodachrome64 | 反转 | 经典浓郁红黄、深蓝 |
| HP5 Plus | 黑白 | 中对比、明显颗粒 |
| Tri-X 400 | 黑白 | 高对比、深黑、粗颗粒 |
| Delta 100 | 黑白 | 低对比、细腻 |
| FP4+ 125 | 黑白 | 中对比、细腻颗粒 |
| Acros 100 | 黑白 | 平滑影调 |
| Cyanotype | 工艺 | 蓝晒蓝调 |
| Platinum | 工艺 | 铂金暖灰调 |
| VanDyke | 工艺 | 范戴克棕调 |

每款胶片在旁轴 ISO 拨盘中心都有对应的圆形包装/色卡代表图，胶片名沿内弧底部单独排版。

### 直方图
- 左上角直方图图标开关（默认关闭）；镜头关闭时隐藏
- 全屏取景时显示在顶部参数行下方居中；旁轴模式下缩短显示（横持时位于贴皮左下角）；横持时随方向旋转 90°
- 彩色胶片为 RGB 三通道；黑白胶片为单通道亮度
- **Film Look**（Settings，默认开启）：直方图按胶片曲线 + 黑白滤镜计算（反映成片观感）；关闭则为原始取景画面

### 黑白滤镜（Settings · B&W Filter）
- 颜色：`Off / Y / O / G / R`（黄 / 橙 / 绿 / 红）；强度：`L / M / D`（浅 / 中 / 深）
- 仅对黑白胶片有效（HP5 Plus / Tri-X 400 / Delta 100 / FP4+ 125 / Acros 100）
- 成片、Film Preview、直方图三处同步生效
- 开启后右上角显示带颜色的圆点标识（取景窗模式下显示在取景窗下方；强度用透明度区分：浅 50% / 中 75% / 深 100%）

### 其他
- **Film Preview**：取景实时胶片预览（Settings 里开关，默认关闭；开启后取景才显示胶片效果与黑白滤镜效果；更耗电）
- **Date Stamp**：右下角胶片机风格日期时间戳 `2026.12.15 09:54`（Settings · Decoration，默认开启；旁轴取景时隐藏；横拍成片为横屏，戳同样在横片右下角）
- **Shot Info**：日期戳上方打印拍摄参数 `f/2.8  1/60  ISO125 / Portra 400`（Settings · Decoration，默认关闭）
- **保存提示**：按快门后中央显示 `Saving…` → `Saved` / 失败提示
- **快门声**：Settings · Shutter → Shutter Sound 开关（默认开启）
- **Device & Lens**：Settings 顶部显示探测结果（机型/系统、镜头与等效焦距及来源、照片尺寸、ISO / 快门范围与档数、RAW 支持）
- **选项网格**：4.7 吋及以上（宽度 ≥375pt）一行 4 个，小屏（iPhone 4/4s/5）保持 3 个；旁轴模式胶片选项限制在贴皮区域（横持时随方向旋转）
- **点按取景对焦**（顶部参数/按钮区域不触发对焦）
- **镜头开关**：底部右侧光圈按钮三态循环；启动中显示 `Starting…`
- **固定竖屏界面**：顶部参数 `f/2.2  1/60  ISO100`，底部 ISO / 快门 / 快门键 / 胶片 / 镜头
- **Settings**：Device & Lens / Startup Mode / Shutter / Viewfinder / Histogram / B&W Filter / Decoration / Rangefinder（支持 RAW 的机型另有 Capture Format；本包 iPhone 4~6 Plus 均不支持 RAW，不显示该分区）
- **后台省电与稳定**：锁屏 / 来电 / 切出时停止相机会话并释放 GL 预览资源（修复 iOS 6 挂起时 GL shader cache 文件锁导致的后台被杀问题）；返回前台按启动模式恢复

### 旁轴机身自定义（Settings · Rangefinder，仅 Startup Mode = Rangefinder 时显示）

把旁轴界面的金属上盖与饰皮变成你自己的机身：

- **Engraving（蚀刻填漆，默认开）**：上盖标题 + 小字，默认 `Leitz` / `THE DECISIVE MOMENT`。双色偏移阴影模拟蚀刻凹槽的高光与暗边，再填漆；可改文字内容、**4 种字体**（Classic · Didot / Script · Snell / Mono · Courier / Sans · Helvetica）、各自字号、**Stacked / Inline** 排布、**Black / Silver** 填漆色。点字体行循环切换
- **Frame Counter（胶片计数器，默认开）**：上盖小圆窗显示 1–36，金属斜面外圈 + 内凹玻璃刻度盘 + 居中数字；每拍一张自循环
- **Leather Stamp（饰皮烫印）**：从相册选一张照片，方形裁切后做成圆形烫印压在荔枝纹饰皮上（圆形裁切 + 灰度 + 对比度 + 4 级灰阶压缩 + 油墨着色，512×512 落盘到 `Documents/leather_stamp.png`）；**S / M / L** 三档尺寸，烫印可直接在饰皮上拖动定位（位置按饰皮比例保存，横竖屏都稳）；`Remove Stamp` 移除

这三项都只作用于旁轴模式，不影响全屏取景与成片。

## 安装

### 方法一：Cydia / iFile 安装 .deb（越狱设备，iOS 6.1–10.3 / 越狱的 iOS 12.5）
1. 从 Releases 页面下载 `vFilm-v1.5.deb` 并传到手机（iTunes 文件共享 / iFile / scp / Safari 下载）
2. 用 **iFile** 点击 deb 选择 Install，或用 Cydia 的 Filza/终端：
   ```
   dpkg -i vFilm-v1.5.deb
   ```
3. 安装完成后 respring（重启桌面）

### 方法二：zip 手动安装（SSH，越狱设备）
从 Releases 页面下载 `vFilm-v1.5.zip` 后：
```bash
scp vFilm-v1.5.zip root@<手机IP>:/tmp/
ssh root@<手机IP>
cd /tmp && unzip vFilm-v1.5.zip -d /Applications/ \
  && chmod -R 755 /Applications/vFilm.app \
  && su mobile -c uicache && killall SpringBoard
```

### 方法三：Mac 上通过 USB 隧道
```bash
iproxy 2222 22 &
unzip vFilm-v1.5.zip -d /tmp/
scp -O -r /tmp/vFilm.app root@127.0.0.1:/Applications/
ssh -p 2222 root@127.0.0.1 "chmod -R 755 /Applications/vFilm.app && su mobile -c uicache && killall SpringBoard"
```

### 方法四：iOS 12.5+ 未越狱设备（自签侧载）
1. 把 `vFilm-v1.5.zip` 改名为 `vFilm-v1.5.ipa`
2. 用 **Sideloadly** / **AltStore** 以你的 Apple ID 自签安装到 iPhone 5s / 6 / 6+ 等设备（iOS 12.5.x）

安装后桌面出现暖棕色相机图标「vFilm」。

## 已知限制

- RAW 不支持：本版目标机型 iPhone 4 / 4S / 5 / 5c / 5s / **6 / 6 Plus** 硬件均不支持 RAW（**iPhone 6 Plus 与 iPhone 6 相同，不支持 RAW**；RAW 从 iPhone 6s 起才提供，不在本包目标范围内）
- 固定光圈不可调：iPhone 4 f/2.8 · iPhone 4S / 5 / 5c f/2.4 · iPhone 5s / 6 / 6 Plus f/2.2
- iPhone 4（iOS 6.1）手动曝光切换需 ~2 秒（会话重启）；iOS 8+ 立即生效
- 成片处理：iPhone 4 约 3.5–5 秒/张（5MP），iPhone 6 约 1.2 秒/张（8MP）
- 单镜头设备（单摄），无变焦/多摄切换
- 旁轴界面以横向持机为最佳视角（界面固定竖屏，各部件按物理机身展开，详见「取景窗（旁轴）模式」一节）

## 版本
- **v1.5**（2026-12-21）：**旁轴光圈指示**（取景窗下方的光圈图标 + f 值；竖屏在取景窗正下方，横持在取景器正下方贴皮上边靠下一点）；**ISO / 快门持久化修复**（此前 arm64 机型高档位会被旧 index 上限截断、armv7 机型存值后读不回；现统一存值 + 按当前档表就近匹配，旧 index 存档自动迁移）；**拍摄参数水印按机型显示真实光圈**（此前 6 款机型全部硬编码 `f/2.8`，4S/5/5c 应为 f/2.4、5s/6/6+ 应为 f/2.2）；**iPhone 4 补快门声**（Settings · Shutter，与 arm64 片同一开关，默认开）；机型探测表修正（iPhone 4 = iPhone3,1 此前不命中、4S 误报 35mm/8MP）；**旁轴机身自定义**——新增 Settings · Rangefinder 分区（仅旁轴启动模式显示）：① **Engraving** 上盖蚀刻填漆文字（默认 `Leitz` / `THE DECISIVE MOMENT`，4 种字体 Didot/Snell/Courier/Helvetica、独立字号、Stacked/Inline 排布、Black/Silver 填漆，双色偏移阴影模拟蚀刻凹槽）；② **Frame Counter** 上盖胶片计数器小圆窗（1–36 自循环，每拍一张 +1）；③ **Leather Stamp** 饰皮烫印（相册选图 → 方形裁切 → 圆形烫印 + 油墨着色，S/M/L 尺寸，可在饰皮上拖动定位，可移除）；工程侧：版本号收敛到 `packaging/VERSION` 单一来源（`tools/vf-version.sh` 同步三个 Info.plist，构建脚本校验一致），源码入库 git；**横拍方向修复**——快门瞬间 `captureOrientation` 改取物理设备方向（横持 → Landscape 连接），横屏拍摄保存后即为横屏，日期戳 / Shot Info 随之落在横片右下角（此前连接方向恒为 Portrait，成片被烧成竖的）
- **v1.4**（2026-12-19）：同步 Modern 修复——横拍水印按短边归一化（`MIN(w,h)/72`、`/55`）；直方图 Film Look 补全饱和度/高光降饱和/暗角；B&W 滤镜仅作用于黑白胶片（排除蓝晒/铂金/范戴克）；颗粒随机 seed；显式 sRGB 工作色域（iOS 6 安全回退）；Film Preview 重绘保留上一帧避免闪黑；拍摄前确认手动曝光已生效；**修复 deb 打包（去除 macOS PAX/xattr 扩展头），解决 iPhone 4 / 4S iFile/dpkg 安装报 corrupted filesystem tarfile 的问题**
- **v1.3**（2026-12-18）：旁轴取景模式全面升级为 Leica M 风格界面（荔枝纹贴皮、固定刻度 M6 ISO 拨盘 + 15 款胶片包装代表区域 + 弧形片名、钱币纹快门拨盘 + 固定横线指针 + 分母刻度、三态开关；不含水平仪与焦距图）；Settings 新增 **Startup Mode**（Lens Off / Rangefinder / Full Screen，默认 Lens Off；冷启动/后台返回直接进入，无 Lens Off 闪屏）；镜头关闭中心改用新机械光圈图标；旁轴直方图缩短；修复 iOS 6 后台挂起时 GL shader cache 文件锁导致的闪退（dead10cc）；保留 v1.2 全部功能（armv7+arm64 通用包、手动曝光、15 款胶片、黑白滤镜、日期戳/Shot Info、快门声等）
- **v1.2**（2026-12-16）：通用胖包（armv7 iOS 6.1 + arm64 iOS 12.5）；支持 iPhone 5s / 6 / 6+（iOS 12.5+，全屏、4 列选项）；iOS 8+ 公开 API 手动曝光立即生效；ISO/快门候选按设备自动探测；Settings 新增 Device & Lens；保存 toast（Saving… / Saved）；快门声开关；15 款胶片（新增 Gold 200 / Kodachrome64 / FP4+ 125 / Acros 100 / Cyanotype / Platinum / VanDyke）；iOS 10 相册/相机权限文案；状态栏与 4 吋启动图适配；iOS 12 取景窗圆角修复
- **v1.1**（2026-12-15）：取景窗（旁轴）模式；直方图（黑白单通道 / Film Look / 横屏旋转）；黑白滤镜（Y/O/G/R × L/M/D）；Settings 分区改版；Shot Info 拍摄参数戳；省电优化；锁屏停会话
- **v1.0**（2026-12-15）：首个发布版本

## 说明

- 本仓库只保留**说明与截图**，不包含源代码；安装包统一发布在 [GitHub Releases](https://github.com/shanleiguang/vFilm/releases)。
- 隐私政策：[PRIVACY.md](PRIVACY.md)
- 问题反馈：请在 GitHub Issues 留言。

## 赞助支持

<img width="571" height="397" alt="sponsor_new" src="https://github.com/user-attachments/assets/80c023ea-3d52-40b7-95ce-cf45dfa11ace" />
