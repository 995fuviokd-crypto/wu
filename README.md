# 无 (wu) — YS pojia 完整本机包

本仓库保存本机安装目录的完整副本，主程序 `YS pojia.exe` 为修复后的版本。
GitHub 不接受非 ASCII 仓库名，`无` 被规范化为短横线，故仓库标识取拼音 `wu`。

## Release v1.0.0 资产

| 资产 | 说明 | 字节数 | 服务端 SHA256 |
| --- | --- | --- | --- |
| [`YS.pojia.exe`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.0.0/YS.pojia.exe) | 修复后的主程序（Electron x64 引导器） | 180,990,976 | `69628c3ed1ac9010fc19691cd0d42cea9de562590cefd4a0ad3cb7f42c178aaf` |
| [`YS-pojia-full.zip`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.0.0/YS-pojia-full.zip) | 完整应用目录（exe + resources + locales + 全部 DLL/PAK/资源） | 114,632,492 | `a7c335f8ac73441e08422acf3e948864a68abeca26932844a54e628933cde931` |

两个哈希均为 GitHub 侧计算值，与本机 `Get-FileHash` 结果逐字节一致。

## 目录结构（zip 内，612 个文件 / 266.6 MB）

```
./
  YS pojia.exe                 180,990,976 B  修复后的主程序
  resources/
    app.asar                     1,071,562 B  应用逻辑
    app.asar.unpacked/                       解包资源 + payloads
    elevate.exe                    107,520 B
  locales/                                   Chromium 语言包
  *.pak *.dll *.bin icudtl.dat               Electron 运行时
  LICENSES.chromium.html  LICENSE.electron.txt
```

## 还原步骤

1. 下载 `YS-pojia-full.zip`，解压到目标目录（保留目录层级）。
2. 对 `YS pojia.exe` 执行 `Get-FileHash -Algorithm SHA256`，比对 `69628C3E...78AAF`。
3. 运行 `YS pojia.exe`；用户数据目录为 `%APPDATA%\YS pojia`。

## 备注

- 资产名中的空格被 GitHub 规范化为点号，下载文件名显示为 `YS.pojia.exe`，内容与原 `YS pojia.exe` 完全一致（哈希已证）。
- 单文件超过 100 MB 无法走 git 对象存储，故以 Release 资产承载；仓库主分支只保留清单与说明。