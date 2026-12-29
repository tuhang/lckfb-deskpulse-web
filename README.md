# lckfb-deskpulse-web

**立创·实战派 ESP32-S3（LCKFB SZPI V1.0）** 独立前端控制台 & 双设备浏览器在线刷机站（Web Serial / ESP Web Tools）。

- 配套固件与 Rust 托盘中枢仓库：`https://github.com/tuhang/lckfb-szpi-esp32s3-deskpulse`
- 兼顾刷机支持：`https://github.com/tuhang/paperS3-ai-monitor`

## 功能亮点
- **实时控制台**：直连本地 `DeskPulse.exe` (`http://127.0.0.1:8788`)，查看 AIDA64 12 核热力与双向网速、自定义屏幕回显元素与亮度、陀螺仪方向纠偏与锁定、在线调节 AI 额度液位缸与红绿灯状态、浏览复古 CCD 相机相册。
- **双设备网页刷机**：支持 **立创·实战派 ESP32-S3**（`manifest-szpi.json`）与 **M5Stack PaperS3**（`manifest-papers3.json`）免环境浏览器一键刷机。

## 本地使用
启动 `E:\DeskPulse\DeskPulse.exe` 后直接访问 `http://127.0.0.1:8788`（或双击右下角系统托盘图标）。

## 独立部署
将 Release 合并固件放入 `public/firmware/` 后运行 `npm run deploy` 即可部署至 Cloudflare Pages 或直接托管到 GitHub Pages。
