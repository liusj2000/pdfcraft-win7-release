# PdfCraft（64 位 Windows 7 版）发布包

PdfCraft 是开源的 PDF 阅读和编辑软件。这里提供的是让它能在 **64 位 Windows 7 SP1** 上运行和打印的**非官方修改版**，基于 ArtCraft 团队的 [PdfCraft](https://github.com/storytold/pdfcraft) 0.23.1。ArtCraft 团队没有制作、认可或支持这个版本，遇到问题请不要向原项目反馈。

本仓库只放发布包和说明，不放源码。

## 下载

到 [发布页](https://github.com/liusj2000/pdfcraft-win7-release/releases/latest) 下载最新一版，不需要登录。

| 文件 | 内容 | 谁需要 |
| --- | --- | --- |
| `PdfCraft-portable-…-win-x64.zip` | 图形界面版，解压后双击就能用 | 一般用户下载这个 |
| `PdfCraft-cli-…-win-x64.zip` | 命令行版 | 批量处理、写脚本的人 |
| `PdfCraft-OXR-model-….zip` | OXR 识别模型，1 GB 以上 | 要把扫描件识别成带标题、表格、公式的文字时再下载 |
| `PdfCraft-orientation-model-….zip` | 扫描页方向模型 | 程序包里已经有，单独提供备用 |

每一版的发布页上有这一版的新增内容、安装方法、已知情况和各文件的 SHA256 校验值。模型文件没有变化的版本不重复上传：那一版发布说明的“下载”表里，模型文件名是链接，直接指向已有的同一个文件。

## 第一次使用

1. 把整个 zip 解压到一个文件夹，不要直接在 zip 里运行。
2. 图形界面版双击 `PdfCraft.exe`。Windows 7 上没有安装 VxKex NEXT 时会询问是否安装，按提示完成后重启电脑，再双击一次。
3. 详细说明在解压出来的 `README-zh.txt` 里。

## 许可证

PdfCraft 可任选 MIT 或 Apache 2.0 许可证。第三方软件和模型的许可证在每个包的 `licenses` 文件夹里。OXR 模型使用 OXR Open Source License（Apache 2.0 加附加条款），全文在模型包里，要点见发布页。ArtCraft 是 ArtCraft 团队的商标。
