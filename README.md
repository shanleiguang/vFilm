# vFilm 1.1

iPhone 4 上的胶片模拟相机：手动曝光、8 种胶片、取景窗（旁轴）模式、直方图、黑白滤镜、5MP 成片、胶片日期戳。

![vFilm 界面截图](screenshot.png)

## 实拍样例

以下均为 vFilm 直出成片（iPhone 4，5MP，右下角日期戳 / 拍摄参数）：

![实拍样例](samples.jpg)

| 胶片 | 内容 |
|---|---|
| Velvia 50（反转） | 窗边盆栽 |
| Tri-X 400（黑白） | 窗帘书法 |
| Tri-X 400（黑白） | 框画 |
| Ektar 100（彩负） | 茶盘与花 |

## 取景窗（旁轴）模式

底部右侧的镜头按钮改为三态循环：**关闭 → 全屏取景 → 取景窗（旁轴）→ 关闭**。

取景窗模式把取景画面缩到右上角（⚙ 下方，96×128pt、圆角 8pt），其余区域纯黑，像旁轴相机那样「不通过镜头取景」；窗内带 Leica 风格 35mm / 50mm 四角亮框线。进入时默认中心对焦，点窗内可重新对焦；直方图自动挪到左侧空位；取景窗内不显示日期戳预览。

![取景窗模式](finder-mode.png)

## 适用机型与系统

| 项目 | 要求 |
|---|---|
| 机型 | **iPhone 4**（iPhone3,1 / N90AP） |
| 系统 | **iOS 6.1.3**（10B329）— 其它 iOS 6 版本未测试 |
| 环境 | 已越狱（需安装本 App；普通未越狱设备无法安装） |
| 相机 | 后置 5MP（f/2.8 固定光圈）/ 前摄不参与拍摄 |

## 功能

### 手动曝光（iPhone 4 私有接口）
- **ISO**：80 / 125 / 250 / 500 / 1000
- **快门**：1/1000 / 1/500 / 1/250 / 1/125 / 1/60 / 1/30 / 1/15 / 1/8
- 切换档位后约 2 秒生效（相机硬件限制，需要重启采集会话）
- 光圈固定 f/2.8（仅显示）

### 8 种胶片模拟

| 胶片 | 类型 | 风格 |
|---|---|---|
| Portra 400 | 彩负 | 暖调、低对比、柔和 |
| Superia 400 | 彩负 | 高对比、阴影偏青、颗粒明显 |
| Ektar 100 | 彩负 | 高饱和、冷暖分明 |
| Velvia 50 | 反转 | 深黑、强对比、高饱和 |
| Provia 100F | 反转 | 中性干净 |
| HP5 Plus | 黑白 | 中对比、明显颗粒 |
| Tri-X 400 | 黑白 | 高对比、深黑、粗颗粒 |
| Delta 100 | 黑白 | 低对比、细腻 |

### 直方图
- 左上角直方图图标开关（默认关闭），显示在顶部参数行下方居中；镜头关闭时隐藏
- 彩色胶片为 RGB 三通道；黑白胶片为单通道亮度
- **Film Look**（Settings，默认开启）：直方图按胶片曲线 + 黑白滤镜计算（反映成片观感）；关闭则为原始取景画面
- 设备横持时直方图自动旋转 90°，放在直方图图标旁

### 黑白滤镜（Settings · B&W Filter）
- 颜色：`Off / Y / O / G / R`（黄 / 橙 / 绿 / 红）；强度：`L / M / D`（浅 / 中 / 深）
- 仅对黑白胶片有效（HP5 Plus / Tri-X 400 / Delta 100）
- 成片、Film Preview、直方图三处同步生效
- 开启后右上角显示带颜色的圆点标识（取景窗模式下显示在取景窗下方；强度用透明度区分：浅 50% / 中 75% / 深 100%）

### 其他
- **Film Preview**：取景实时胶片预览（Settings 里开关，默认关闭；开启后取景才显示胶片效果与黑白滤镜效果；更耗电）
- **Date Stamp**：右下角胶片机风格日期时间戳 `2026.12.15 09:54`（Settings · Decoration，默认开启）
- **Shot Info**：日期戳上方打印拍摄参数 `f/2.8  1/60  ISO125 / Tri-X 400`（Settings · Decoration，默认关闭）
- **5MP 成片**：2592×1936 JPEG，直接写入系统相册
- **点按取景对焦**（顶部 30pt 参数/按钮区域不触发对焦）
- **镜头开关**：底部右侧光圈按钮，启动默认关闭；启动中显示 `Starting…`
- **固定竖屏界面**：顶部参数 `f/2.8 1/60 ISO125/Velvia 50`，底部 ISO / 快门 / 快门键 / 胶片 / 光圈
- **Settings**：Viewfinder（Film Preview）/ Histogram（Film Look）/ B&W Filter / Decoration（Date Stamp、Shot Info）
- 锁屏 / 来电 / 切出时立即停止相机会话，回到前台自动恢复

## 安装

> 需要越狱的 iPhone 4（iOS 6）。SSH 默认密码 `alpine`。

### 方法一：Cydia / iFile 安装 .deb（推荐）
1. 把 `vFilm-v1.1.deb` 传到手机（iTunes 文件共享 / iFile / scp / Safari 下载）
2. 用 **iFile** 点击 deb 选择 Install，或用 Cydia 的 Filza/终端：
   ```
   dpkg -i vFilm-v1.1.deb
   ```
3. 安装完成后 respring（重启桌面）

### 方法二：zip 手动安装（SSH）
```bash
scp vFilm-v1.1.zip root@<手机IP>:/tmp/
ssh root@<手机IP>
cd /tmp && unzip vFilm-v1.1.zip -d /Applications/ \
  && chmod -R 755 /Applications/vFilm.app \
  && su mobile -c uicache && killall SpringBoard
```

### 方法三：Mac 上通过 USB 隧道
```bash
iproxy 2222 22 &
unzip vFilm-v1.1.zip -d /tmp/
scp -O -r /tmp/vFilm.app root@127.0.0.1:/Applications/
ssh -p 2222 root@127.0.0.1 "chmod -R 755 /Applications/vFilm.app && su mobile -c uicache && killall SpringBoard"
```

安装后桌面出现暖棕色相机图标「vFilm」。

## 已知限制

- RAW（DNG）**不支持**：iPhone 4 硬件与 iOS 6.1.3 均不提供 RAW 输出
- 光圈不可调（固定 f/2.8）
- 手动对焦不可调数值：只有点按对焦（无镜头位置接口）
- 手动曝光切换需要 ~2 秒（会话重启）
- 成片处理约 3.5 秒/张（5MP 胶片冲洗 + 日期戳）
- 未做前摄切换
- 未开 Film Preview 时取景为系统原始画面（不含胶片色调/滤镜效果）

## 版本
- **v1.1**（2026-12-15）：取景窗（旁轴）模式；直方图（黑白单通道 / Film Look / 横屏旋转）；黑白滤镜（Y/O/G/R × L/M/D）；Settings 分区改版；Shot Info 拍摄参数戳；省电优化；锁屏停会话
- **v1.0**（2026-12-15）：首个发布版本

## 说明

- 本仓库只发布**安装包**与说明，不包含源代码。
- 问题反馈：请在 GitHub Issues 留言。

## 赞助支持

<img width="571" height="397" alt="sponsor_new" src="https://github.com/user-attachments/assets/80c023ea-3d52-40b7-95ce-cf45dfa11ace" />
