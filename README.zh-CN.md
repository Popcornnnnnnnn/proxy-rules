# Proxy Rules

[English](README.md) · **简体中文**

面向 macOS、Windows、iOS 与 Android 的公开 Clash 及 Shadowrocket 分流规则。
仓库中**仅**包含规则与无凭据的生成脚本——不含任何代理节点、订阅链接或密钥。

> **事实来源：** 规则在主 MacBook Pro 的 Clash Verge 覆写中维护，并同步至此仓库供各客户端拉取。智能体工作流规范详见 [AGENTS.md](AGENTS.md)。

## 让 AI Agent 帮你配置或同步

直接把下面这段话发给 **Claude Code、Codex、Cursor 或任意编程 Agent**，让它按你的设备/客户端（Clash Verge、Shadowrocket、Windows 或 Android）安全套用并校验规则：

```text
查看 https://github.com/Popcornnnnnnnn/proxy-rules（含 AGENTS.md 与各平台说明）。先问我要配置哪台设备或客户端（macOS Clash Verge、Windows Clash、iOS Shadowrocket 或 Android Clash Meta），然后安全应用或生成规则并完成校验（Mac 上用 `mihomo -t`），确保绝不提交或暴露任何节点与订阅链接。
```

## 同步流向

```mermaid
flowchart LR
    A["主 Mac (Clash 覆写)"] -->|"sync-mac.py --export --write"| B["proxy-rules (GitHub)"]
    B -->|"jsDelivr CDN"| C["Windows · iPhone / iPad"]
    A -->|"SSH (--from-peer)"| D["备用 Mac (全局扩展脚本)"]
    B -->|"sync-mac.py (次要回退路径)"| A
```

## 目录结构

| 路径 | 用途 | 客户端 |
| --- | --- | --- |
| `clash/rules.yaml` | 规范的 Clash 分流规则 | Clash Verge、Clash for Windows、Android 生成器 |
| `shadowrocket/` | Shadowrocket 配置片段 | iPhone / iPad 上的 Shadowrocket |
| `build-android.py` | 将规则与本地私有订阅文件合并 | Android 上的 Clash Meta |

<details>
<summary><strong>手动同步工作流与命令（供 Agent 或手动排查参考）</strong></summary>

## 工作流

### 1. 将主 Mac 变更发布到 GitHub
导出主 Mac 的 Clash 覆写规则，同时剥离仅限本地的规则（`profiles/codex-local-rules.json`）并还原 AI 节点重映射：

```sh
python3 sync-mac.py --export          # 预览差异
python3 sync-mac.py --export --write  # 重写 clash/rules.yaml
git diff -- clash/rules.yaml
git add -- clash/rules.yaml && git commit -m "Update rules" && git push
```

### 2. 通过 SSH 将完整规则镜像到备用 Mac
通过 SSH 读取实时规则与生成规则，更新目标 Mac 的全局扩展脚本（`config.rules`），使用 `mihomo -t` 校验并重载 Clash（若无变化则跳过重载）：

```sh
python3 sync-mac.py --from-peer source-mac --check
python3 sync-mac.py --from-peer source-mac
```

### 3. 将仓库修改应用回主 Mac
仅在直接在 Git 中修改了 `clash/rules.yaml` 时使用：

```sh
git pull --ff-only
python3 sync-mac.py --check           # 使用 mihomo -t 校验
python3 sync-mac.py                   # 合并、备份至 backups-codex 并重载
```

</details>

## 公共 CDN 与已知差异

Windows 与 iOS 客户端通过 jsDelivr 拉取更新（更新后客户端需重新应用配置）：

```text
https://cdn.jsdelivr.net/gh/Popcornnnnnnnn/proxy-rules@main/<file-path>
```

| 流量 | Clash（`clash/rules.yaml`） | Shadowrocket（`shadowrocket.conf`） |
| --- | --- | --- |
| Steam API / 结账 | `DIRECT` | `DIRECT` |
| 其他 Steam 域名 | `PROXY` | 部分为 `DIRECT` |
| `featureassets.org` | `DIRECT` | `🤖AI美国节点` |

各客户端配置说明请参阅 [clash/README.md](clash/README.md)、[shadowrocket/README.md](shadowrocket/README.md) 与 [android/README.md](android/README.md)。
