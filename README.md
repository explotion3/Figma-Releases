# Figma 像素人物工作台

Windows x64 便携版，用于制作像素人物、装配面片和编辑动作。此独立工具与 Figma, Inc. 无关。

**[下载最新版 Figma.exe](https://github.com/explotion3/Figma-Releases/releases/latest/download/Figma.exe)** · [查看版本记录](https://github.com/explotion3/Figma-Releases/releases)

## 首次使用

1. 下载单个 `Figma.exe`，放在自己有写入权限的文件夹中，保留文件名。下载和更新无需 GitHub 账号。
2. 双击启动。移动程序后，从新位置启动一次即可刷新 `.fp` 人物工程关联。
3. 选「新建人物」从空白面片、烬岳或莓朵开始，或打开已有工程。旧版 `.wcs.json` 工程校验通过后会在原目录改名为 `.fp`，同名文件会保留。

## 更新

V0.6.12 和更早版本需要手动下载一次。自 V0.6.13 起，启动时会自动检查更新，也可以点击版本号手动检查或关闭启动检查。

保存并关闭工程，回到启动页选择「更新并重启」。程序会验证清单签名和下载文件，临时保留旧程序供启动失败时恢复。V0.6.14 起，新版启动成功且旧进程退出后会自动清理本次备份。网络不可用时仍可继续工作。

发布页里的 `latest.json` 供程序读取。手动安装只需下载 `Figma.exe`。
