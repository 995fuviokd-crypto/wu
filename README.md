# 无 (wu) — YS pojia 完整本机包

本仓库对应本机安装目录的完整副本，`YS pojia.exe` 为修复后的可执行文件。

## 资产（Release v1.0.0）

| 资产 | 说明 | 大小 |
| --- | --- | --- |
| `YS pojia.exe` | 修复后的主程序（Electron x64 引导器） | 180,990,976 B (172.6 MB) |
| `YS-pojia-full.zip` | 完整应用目录（exe + resources + locales + 全部 DLL/PAK/资源） | 114,632,492 B (109.3 MiB) |

## 校验

`
YS pojia.exe        SHA256 69628C3ED1AC9010FC19691CD0D42CEA9DE562590CEFD4A0AD3CB7F42C178AAF
YS-pojia-full.zip   SHA256 A7C335F8AC73441E08422ACF3E948864A68ABECA26932844A54E628933CDE931
`

## 目录结构（zip 内）

`
./
  YS pojia.exe                 172.6 MB  修复后的主程序
  resources/
    app.asar                    1.02 MB  应用逻辑
    app.asar.unpacked/                   解包资源 + payloads
    elevate.exe               105 KB
  locales/                               Chromium 语言包
  *.pak, *.dll, *.bin, icudtl.dat        Electron 运行时
  LICENSES.chromium.html, LICENSE.electron.txt
`

## 还原步骤

1. 下载 `YS-pojia-full.zip` 并解压到目标目录。
2. 校验 `YS pojia.exe` 的 SHA256 与上表一致。
3. 运行 `YS pojia.exe`；用户数据目录为 `%APPDATA%\\YS pojia`。

## 说明

- 源目录：本机安装路径（占位符 APP_DIR），612 个文件，未压缩 266.6 MB。
- 仓库名 `无` 被 GitHub 规范化为 ASCII，故取拼音 `wu` 作为仓库标识。