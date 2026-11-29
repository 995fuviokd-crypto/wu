# 无 (wu) — 本机完整包

本仓库保存本机安装目录的完整副本。GitHub 不接受非 ASCII 仓库名，`无` 被规范化为短横线，故仓库标识取拼音 `wu`。

## Release v1.1.0 — Codex 0.169.0 便携版（免登录 + 已配模型）

| 资产 | 说明 | 字节 | SHA256 |
| --- | --- | --- | --- |
| [`codex-0.169.0.exe`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.1.0/codex-0.169.0.exe) | Codex CLI 主程序，0.169.0 | 382,529,840 | `ce1945eb440b5481ed1233ebaf32b7056ee7e4e452fa62ffe1cbfb26103cdee0` |
| [`codex-portable-0.169.0.zip`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.1.0/codex-portable-0.169.0.zip) | 完整便携包：exe + config.toml + auth.json + model-catalog.json + managed-prompts + codex-resources | 141,490,312 | `89bfb4552ad9a4363684a9835c9e7251e9cfe794c8cf077e574608cc0170dfe0` |

已配置内容（`config.toml`）：

```toml
model = "deepseek-flash-1017"
model_provider = "teamorouter"
model_reasoning_effort = "high"
approval_policy = "never"
sandbox_mode = "danger-full-access"

[model_providers.teamorouter]
base_url = "https://api.teamorouter.cn/v1"
env_key = "OPENAI_API_KEY"
wire_api = "responses"
```

免登录机制：`auth.json` 为 `{"auth_mode": "apikey"}` 模式，启动不走 ChatGPT 登录流程。
公开发布副本中的 Key 已置为 `sk-REPLACE_WITH_YOUR_KEY`，填入自己的中转 Key 即可运行。

启动：

```
expand codex-portable-0.169.0.zip
bin\codex.exe exec "任务"
```

## Release v1.0.0 — YS pojia 完整包

| 资产 | 说明 | 字节 | SHA256 |
| --- | --- | --- | --- |
| [`YS.pojia.exe`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.0.0/YS.pojia.exe) | 修复后的主程序 | 180,990,976 | `69628c3ed1ac9010fc19691cd0d42cea9de562590cefd4a0ad3cb7f42c178aaf` |
| [`YS-pojia-full.zip`](https://github.com/995fuviokd-crypto/wu/releases/download/v1.0.0/YS-pojia-full.zip) | 完整应用目录（612 文件 / 266.6 MB 原体积） | 114,632,492 | `a7c335f8ac73441e08422acf3e948864a68abeca26932844a54e628933cde931` |

还原：解压 zip → 校验 `YS pojia.exe` SHA256 → 运行；用户数据在 `%APPDATA%\YS pojia`。

## 校验

所有哈希均为 GitHub 侧服务端计算值（asset `digest` 字段），与本机 `Get-FileHash -Algorithm SHA256` 逐字节一致。

```
Get-FileHash .\codex-0.169.0.exe -Algorithm SHA256          # CE1945EB...CDEE0
Get-FileHash .\codex-portable-0.169.0.zip -Algorithm SHA256 # 89BFB455...0DFE0
Get-FileHash .\YS.pojia.exe -Algorithm SHA256               # 69628C3E...78AAF
Get-FileHash .\YS-pojia-full.zip -Algorithm SHA256          # A7C335F8...DE931
```