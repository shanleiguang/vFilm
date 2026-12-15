# vFilm 1.0

iPhone 4 上的胶片模拟相机：手动曝光、8 种胶片、5MP 成片、胶片日期戳。

![vFilm 界面截图](screenshot.png)

## 实拍样例

以下均为 vFilm 直出成片（iPhone 4，5MP，右下角日期戳）：

![实拍样例](samples.jpg)

| 胶片 | 内容 |
|---|---|
| Velvia 50（反转） | 窗边盆栽 |
| Tri-X 400（黑白） | 窗帘书法 |
| Tri-X 400（黑白） | 框画 |
| Ektar 100（彩负） | 茶盘与花 |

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

### 其他
- **Film Preview**：取景实时胶片预览（设置里开关，默认关闭；更耗电）
- **Date Stamp**：右下角胶片机风格日期时间戳 `2026.12.15 09:54`（设置里开关，默认开启）
- **5MP 成片**：2592×1936 JPEG，直接写入系统相册
- **点按取景对焦**
- **直方图**：左上角直方图图标开关（默认关闭），在顶部参数下方居中显示实时 RGB 直方图
- **镜头开关**：底部右侧光圈按钮，启动默认关闭；启动中显示 `Starting…`
- **固定竖屏界面**：顶部参数 `f/2.8 1/60 ISO125/Velvia 50`，底部 ISO / 快门 / 快门键 / 胶片 / 光圈
- 顶部右上角 ⚙ 设置（Film Preview / Date Stamp）

## 安装

> 需要越狱的 iPhone 4（iOS 6）。SSH 默认密码 `alpine`。

### 方法一：Cydia / iFile 安装 .deb（推荐）
1. 把 `vFilm-v1.0.deb` 传到手机（iTunes 文件共享 / iFile / scp / Safari 下载）
2. 用 **iFile** 点击 deb 选择 Install，或用 Cydia 的 Filza/终端：
   ```
   dpkg -i vFilm-v1.0.deb
   ```
3. 安装完成后 respring（重启桌面）

### 方法二：zip 手动安装（SSH）
```bash
scp vFilm-v1.0.zip root@<手机IP>:/tmp/
ssh root@<手机IP>
cd /tmp && unzip vFilm-v1.0.zip -d /Applications/ \
  && chmod -R 755 /Applications/vFilm.app \
  && su mobile -c uicache && killall SpringBoard
```

### 方法三：Mac 上通过 USB 隧道
```bash
iproxy 2222 22 &
unzip vFilm-v1.0.zip -d /tmp/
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

## 版本
- **v1.0**（2026-12-15）：首个发布版本

## 说明

- 本仓库只发布**安装包**与说明，不包含源代码。
- 问题反馈：请在 GitHub Issues 留言。

## 赞助支持

<img width="571" height="397" alt="sponsor_new" src="https://github.com/user-attachments/assets/80c023ea-3d52-40b7-95ce-cf45dfa11ace" />

