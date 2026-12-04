# ESP32 网页烧录工具（本地）

**单文件、完全离线**的 ESP32 烧录工具，整个工具都在浏览器里运行。
选择本地 `.bin`，通过 Web Serial 连接，即可烧录。无需服务器、无需上传、无需安装。

**语言：** [English](README.md) · 中文

**在线打开：** <https://boker7788.github.io/ESP32-WebFlasher-locally/>

![中文界面](preview-zh.png)

## 功能

- 本地选择 `.bin`，支持拖拽
- 解析 ESP 镜像头（Flash 模式 / 大小 / 频率），显示文件大小和 SHA-256
- 自动设置烧录地址：`merged` → `0x0`，`app` → `0x10000`，也可手动修改
- 连接后显示芯片型号、MAC、Flash 大小
- 波特率可选，可选全片擦除
- 实时进度条、运行日志、MD5 校验和清晰的错误提示
- 右上角 **中文 / EN** 一键切换
- 加载后完全离线：没有外部资源、没有接口请求，bin 不会上传

## 快速开始

1. 用 **Chrome / Edge 桌面版** 打开在线页面（或下载 `index.html` 后双击）
2. 选择 `.bin`：
   - 合并全量镜像 → `0x0`
   - 仅 app 镜像 → `0x10000`
3. 点“连接 ESP32”，选择板子的串口
4. 点“烧录固件”

连接失败时：按住 **BOOT**，点一下 **RESET**，松开 **BOOT**，再重新连接。

## 浏览器支持

Web Serial 只支持 **Chrome / Edge 桌面版**。Firefox、Safari 和手机浏览器不支持，页面会自动提示。

如果 Chrome 在 `file://` 下拒绝串口权限，请在本目录启动本地服务器：

```bash
python3 -m http.server 8000
# 然后打开 http://localhost:8000/
```

## 注意

- 烧录合并镜像会写入从 `0x0` 开始的区域，很多分区布局下会覆盖 NVS，请先备份需要的数据。
- 烧录过程中不要拔 USB、不要关闭页面。
- 工具是通用的，支持任意 ESP32 `.bin`。
- 页面里的 MG-OFFICE 说明是 `MG-OFFICE-AP.FULLFLASH.merged.bin` 的示例。

## 文件

| 文件 | 用途 |
|---|---|
| `index.html` | 完整烧录工具（HTML + esptool-js + 应用逻辑，无外部资源） |
| `preview-en.png` / `preview-zh.png` | 界面截图 |
| `THIRD_PARTY_NOTICES.txt` | 内置开源组件的许可证 |

## 许可证

本项目使用 MIT。HTML 内置了 [esptool-js](https://github.com/espressif/esptool-js)（Apache-2.0）、[pako](https://github.com/nodeca/pako)（MIT AND Zlib）和 [js-md5](https://github.com/emn178/js-md5)（MIT），详见 `THIRD_PARTY_NOTICES.txt`。
