# vFilm 1.5

iPhone 上的胶片模拟相机。**一个包同时支持 iPhone 4 ~ iPhone 6 Plus**：armv7 + arm64 胖二进制，系统按 CPU 架构自动选择切片。

## 本次更新

- **旁轴机身自定义**（Settings · Rangefinder，仅旁轴启动模式显示）
  - **Engraving** — 金属上盖蚀刻填漆文字，默认 `Leitz` / `THE DECISIVE MOMENT`；4 种字体（Didot / Snell / Courier / Helvetica）、独立字号、Stacked / Inline 排布、Black / Silver 填漆，双色偏移阴影模拟蚀刻凹槽
  - **Frame Counter** — 上盖胶片计数器小圆窗，1–36 自循环，每拍一张 +1
  - **Leather Stamp** — 从相册选一张照片做成圆形烫印压在荔枝纹饰皮上（灰度 + 4 级灰阶 + 油墨着色），S / M / L 尺寸，可在饰皮上拖动定位
- **旁轴光圈指示** — 取景窗下方显示光圈图标 + f 值：竖屏在取景窗正下方；横持在取景器正下方、贴皮上边靠下一点
- **ISO / 快门持久化修复** — 此前 arm64 机型高档位被旧 index 上限截断、armv7 机型存值后读不回；现统一存值 + 按当前档表就近匹配，旧存档自动迁移
- **拍摄参数水印按机型显示真实光圈** — 此前 6 款机型全部硬编码 `f/2.8`（4S / 5 / 5c 应为 f/2.4，5s / 6 / 6+ 应为 f/2.2）
- **iPhone 4 补快门声** — Settings · Shutter（默认开启，与 arm64 片同一开关）
- **横拍方向修复** — 快门瞬间按物理设备方向设置连接方向，横屏拍摄保存后即为横屏，日期戳 / Shot Info 随之落在横片右下角
- **机型探测表修正** — iPhone 4 = iPhone3,1 此前不命中靠默认值蒙对；4S 误报 35mm / 8MP

## 功能一览

- **15 款胶片模拟**：彩负（Portra 400 / Superia 400 / Ektar 100 / Gold 200）、反转（Velvia 50 / Provia 100F / Kodachrome64）、黑白（HP5 Plus / Tri-X 400 / Delta 100 / FP4+ 125 / Acros 100）、古典工艺（Cyanotype / Platinum / VanDyke）
- **手动曝光**：iPhone 4 走 AVFoundation 私有接口（固定档位，切换约 2 秒生效）；iOS 8+ 走公开 API 立即生效；arm64 片 ISO / 快门档位按设备自动探测
- **Leica M6 风格旁轴取景**：荔枝纹贴皮、固定刻度 ISO 拨盘（中心显示当前胶片包装代表图 + 弧形片名）、钱币纹快门拨盘、35/50 亮框取景窗
- **直方图**（彩色 RGB / 黑白单通道，可选按胶片曲线计算）、**黑白滤镜**（Y / O / G / R × 浅 / 中 / 深）、**Film Preview** 实时胶片预览
- **日期戳 / Shot Info**、快门声、Saving… / Saved 提示、Device & Lens 探测面板

## 适用机型

| 架构 | 系统 | 机型 |
|---|---|---|
| armv7 | iOS 6.1 – 10.3.x | iPhone 4 / 4S / 5 / 5c（已测 iPhone 4 iOS 6.1.3） |
| arm64 | iOS 12.5 – 12.5.8 | iPhone 5s / 6 / 6+（已测 iPhone 6 iOS 12.5.8） |

## 安装

- **越狱设备**：`dpkg -i vFilm-v1.5.deb`（iFile / Filza / Cydia 均可），装完 respring
- **iOS 12.5 未越狱**：把 `vFilm-v1.5.zip` 改名 `.ipa`，用 Sideloadly / AltStore 自签安装

## 已知限制

目标机型均不支持 RAW；光圈固定不可调（iPhone 4 f/2.8 · 4S/5/5c f/2.4 · 5s/6/6+ f/2.2）；单摄无变焦；iPhone 4 成片约 3.5–5 秒/张（5MP），iPhone 6 约 1.2 秒/张（8MP）。
