# vFilm 1.2

iPhone 上的胶片模拟相机（通用包）：**iPhone 4 ~ iPhone 6 Plus**（armv7 + arm64 胖二进制）、iOS 6.1–10.3.x / iOS 12.5.x；手动曝光、15 种胶片、旁轴取景模式、直方图、黑白滤镜、胶片日期戳。

![vFilm 界面截图](screenshot.png)

## 实拍样例

以下均为 vFilm 直出成片（iPhone 4，5MP，右下角日期戳 / 拍摄参数）：

![实拍样例](samples.jpg)

## 取景窗（旁轴）模式

底部右侧的镜头按钮改为三态循环：**关闭 → 全屏取景 → 旁轴取景 → 关闭**。

旁轴取景模式把取景画面缩放到右上角，其余区域纯黑，模拟旁轴取景；取景窗内绘制 35mm / 50mm 取景框，进入时默认中心对焦，点窗内可重新选取对焦。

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

### 直方图
- 左上角直方图图标开关（默认关闭），显示在顶部参数行下方居中；镜头关闭时隐藏
- 彩色胶片为 RGB 三通道；黑白胶片为单通道亮度
- **Film Look**（Settings，默认开启）：直方图按胶片曲线 + 黑白滤镜计算（反映成片观感）；关闭则为原始取景画面

### 黑白滤镜（Settings · B&W Filter）
- 颜色：`Off / Y / O / G / R`（黄 / 橙 / 绿 / 红）；强度：`L / M / D`（浅 / 中 / 深）
- 仅对黑白胶片有效（HP5 Plus / Tri-X 400 / Delta 100 / FP4+ 125 / Acros 100）
- 成片、Film Preview、直方图三处同步生效
- 开启后右上角显示带颜色的圆点标识（取景窗模式下显示在取景窗下方；强度用透明度区分：浅 50% / 中 75% / 深 100%）

### 其他
- **Film Preview**：取景实时胶片预览（Settings 里开关，默认关闭；开启后取景才显示胶片效果与黑白滤镜效果；更耗电）
- **Date Stamp**：右下角胶片机风格日期时间戳 `2026.12.15 09:54`（Settings · Decoration，默认开启）
- **Shot Info**：日期戳上方打印拍摄参数 `f/2.8  1/60  ISO125 / Tri-X 400`（Settings · Decoration，默认关闭）
- **保存提示**：按快门后中央显示 `Saving…` → `Saved` / 失败提示
- **快门声**：Settings · Shutter → Shutter Sound 开关（默认开启）
- **Device & Lens**：Settings 顶部显示探测结果（机型/系统、镜头与等效焦距及来源、照片尺寸、ISO / 快门范围与档数、RAW 支持）
- **选项网格**：4.7 吋及以上（宽度 ≥375pt）一行 4 个，小屏（iPhone 4/4s/5）保持 3 个
- **点按取景对焦**（顶部参数/按钮区域不触发对焦）
- **镜头开关**：底部右侧光圈按钮三态循环，启动默认关闭；启动中显示 `Starting…`
- **固定竖屏界面**：顶部参数 `f/2.2  1/60  ISO100`，底部 ISO / 快门 / 快门键 / 胶片 / 镜头
- **Settings**：Device & Lens / Capture Format / Shutter / Viewfinder / Histogram / B&W Filter / Decoration
- 锁屏 / 来电 / 切出时立即停止相机会话，回到前台自动恢复

## 安装

### 方法一：Cydia / iFile 安装 .deb（越狱设备，iOS 6.1–10.3 / 越狱的 iOS 12.5）
1. 把 `vFilm-v1.2.deb` 传到手机（iTunes 文件共享 / iFile / scp / Safari 下载）
2. 用 **iFile** 点击 deb 选择 Install，或用 Cydia 的 Filza/终端：
   ```
   dpkg -i vFilm-v1.2.deb
   ```
3. 安装完成后 respring（重启桌面）

### 方法二：zip 手动安装（SSH，越狱设备）
```bash
scp vFilm-v1.2.zip root@<手机IP>:/tmp/
ssh root@<手机IP>
cd /tmp && unzip vFilm-v1.2.zip -d /Applications/ \
  && chmod -R 755 /Applications/vFilm.app \
  && su mobile -c uicache && killall SpringBoard
```

### 方法三：Mac 上通过 USB 隧道
```bash
iproxy 2222 22 &
unzip vFilm-v1.2.zip -d /tmp/
scp -O -r /tmp/vFilm.app root@127.0.0.1:/Applications/
ssh -p 2222 root@127.0.0.1 "chmod -R 755 /Applications/vFilm.app && su mobile -c uicache && killall SpringBoard"
```

### 方法四：iOS 12.5+ 未越狱设备（自签侧载）
1. 把 `vFilm-v1.2.zip` 改名为 `vFilm-v1.2.ipa`
2. 用 **Sideloadly** / **AltStore** 以你的 Apple ID 自签安装到 iPhone 5s / 6 / 6+ 等设备（iOS 12.5.x）

安装后桌面出现暖棕色相机图标「vFilm」。

## 已知限制

- RAW 不支持：本版目标机型 iPhone 4 / 4S / 5 / 5c / 5s / **6 / 6 Plus** 硬件均不支持 RAW（**iPhone 6 Plus 与 iPhone 6 相同，不支持 RAW**；RAW 从 iPhone 6s 起才提供，不在本包目标范围内）
- 固定光圈不可调：iPhone 4 f/2.8 · iPhone 4S / 5 / 5c f/2.4 · iPhone 5s / 6 / 6 Plus f/2.2
- iPhone 4（iOS 6.1）手动曝光切换需 ~2 秒（会话重启）；iOS 8+ 立即生效
- 成片处理：iPhone 4 约 3.5 秒/张（5MP），iPhone 6 约 1.2 秒/张（8MP）
- 单镜头设备（单摄），无变焦/多摄切换

## 版本
- **v1.2**（2026-12-16）：通用胖包（armv7 iOS 6.1 + arm64 iOS 12.5）；支持 iPhone 5s / 6 / 6+（iOS 12.5+，全屏、4 列选项）；iOS 8+ 公开 API 手动曝光立即生效；ISO/快门候选按设备自动探测；Settings 新增 Device & Lens；保存 toast（Saving… / Saved）；快门声开关；15 款胶片（新增 Gold 200 / Kodachrome64 / FP4+ 125 / Acros 100 / Cyanotype / Platinum / VanDyke）；iOS 10 相册/相机权限文案；状态栏与 4 吋启动图适配；iOS 12 取景窗圆角修复
- **v1.1**（2026-12-15）：取景窗（旁轴）模式；直方图（黑白单通道 / Film Look / 横屏旋转）；黑白滤镜（Y/O/G/R × L/M/D）；Settings 分区改版；Shot Info 拍摄参数戳；省电优化；锁屏停会话
- **v1.0**（2026-12-15）：首个发布版本

## 说明

- 本仓库只发布**安装包**与说明，不包含源代码。
- 问题反馈：请在 GitHub Issues 留言。

## 赞助支持

<img width="571" height="397" alt="sponsor_new" src="https://github.com/user-attachments/assets/80c023ea-3d52-40b7-95ce-cf45dfa11ace" />
