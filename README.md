# PT Site Rulers (Fresh)

PT 站点域名规则集，适用于 **Mihomo** (Clash Meta) / Clash 内核的代理分流配置。

本仓库是 `maple-zh/pt-site-rulers` 的全新整理版：以 **PT监护室 (savept.icu)** 的实时监测数据为主体重建域名列表，并标注各站点健康状态，同时保留原社区整理的覆盖面。

## 数据来源与时间

- **PT监护室** (https://savept.icu) 快照：`2026-12-30`
- 站点存活状态、当前域名、内/外站类型均取自该监测数据
- 原社区整理 PT 站点配置文件用于补全覆盖

## ⚠️ 重点 · 规则集链接（复制即用）

> **📦 国内PT站点**
> `https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_domestic.list`
>
> **📦 国外PT站点**
> `https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_foreign.list`
>
> 规则集**每日自动更新**（北京时间 08:00）。复制上方链接填入 Mihomo 的 `rule-providers` 即可使用。

> 一张可直接分享的卡片版（点击放大）：
>
> ![PT规则集分享卡片](assets/pt-rule-card.png)

## 文件说明

| 文件 | 分类 | 规则数 |
|---|---|---|
| `pt_domestic.list` | 国内 PT 站点 | 188 |
| `pt_foreign.list` | 国外 / 国际 PT 站点 | 65 |
| **合计** | | **253** |

> 规则均为 `DOMAIN-SUFFIX` 格式（自动匹配子域）。国内列表含主站与备用/API 域名（如 m-team、xingyunge 系列）。

## 健康状态标注

列表内通过行尾注释标注站点健康度，便于识别可清理项：

- `# [已关站]` — 站点已关站 / 死亡（监护室判定的明确关站）
- `# [病危]` — 监控异常、暂不可达，正被抢救（可能恢复）
- `# [状态未知]` — 监护室未收录，状态待确认

> 提示：Mihomo 的 text 规则源支持 `#` 注释，带标注的行可直接保留；若你的站点列表希望更干净，可自行删除 `[已关站]` 行。

## 使用方法

### 1. 添加 rule-providers

在 Mihomo 配置的 `rule-providers` 中添加（替换为你的用户名）：

```
rule-providers:
  pt_domestic:
    type: http
    behavior: classical
    format: text
    interval: 86400
    url: "https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_domestic.list"

  pt_foreign:
    type: http
    behavior: classical
    format: text
    interval: 86400
    url: "https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_foreign.list"
```

### 2. 添加 rules

在 `rules` 中添加匹配规则，**放在 `geolocation-!cn` 之前**，防止 PT 域名被误判走代理：

```
rules:
  # ... 其他规则 ...
  - RULE-SET,pt_domestic,直连
  - RULE-SET,pt_foreign,直连
  # ...
```

### 3. 分流策略说明

- **国内 PT 站点**：直连（国内站点直连访问最快最稳）
- **国外 PT 站点**：直连（避免 IP 变动触发风控）

如果你的某些国内 PT 站无法直连，可单独将 `pt_foreign` 指向代理组：

```
  - RULE-SET,pt_foreign,默认代理
```

## 📦 盒子 / Seedbox IP 集

PT 站点的流量大头来自「盒子」(seedbox)。域名规则只能拦住 tracker 的 announce 和站点页面，**peer 之间是纯 IP:端口，域名规则拦不住**，于是 BT 连接会落到兜底分组被代理，白白吃掉机场流量。这份 IP 集就是为了把盒子 peer 钉死直连。

> **📦 盒子 IP 集**
> `https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_box_ip.list`
>
> 备用格式：[`pt_box_ip_clash.list`](pt_box_ip_clash.list)（Clash/Mihomo 的 `IP-CIDR,xxx,no-resolve`）、[`pt_box_ip.json`](pt_box_ip.json)（sing-box source rule-set）

### 生成口径

- 数据源：路由器上按日聚合的连接记录，取单 IP 下行 ≥ 1 GB（或下行 ≥ 0.3 GB 且连接数 ≥ 500）的目标
- 归属核验：对候选 IP 做反向 DNS，只保留 PTR 指向盒子服务商命名规则的（OVH `ip-x-x-x.net/eu`、Hetzner `clients.your-server.de`、netcup `*.srv.de`、`hostdzire`、`fireapi.de` 等）
- 剔除：Telegram / Google / Cloudflare / Azure / 国内家宽等非盒子网段；无 PTR 的云主机一律不收录
- IPv6 侧按 **/64 前缀**聚合（盒子会轮换接口地址，同一 /64 视为同一台机器），剔除 Cloudflare / Google / Telegram / AWS / Azure 等网段
- 当前规模：**152 条 IPv4 + 129 条 IPv6(/64) = 281 条**，覆盖历史盒子侧下行流量约 **92%**（剩余是家宽 / 小水管 peer，占不到大头）

### 使用方法（Mihomo / Clash）

```
rule-providers:
  pt_box_ip:
    type: http
    behavior: ipcidr
    format: text
    interval: 86400
    url: "https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_box_ip_clash.list"
```

```
rules:
  - RULE-SET,pt_box_ip,直连
  # 放在 geolocation-!cn / 兜底规则之前
```

### 使用方法（sing-box）

```
{
  "type": "remote", "tag": "pt-box-ip", "format": "source",
  "url": "https://raw.githubusercontent.com/xinya585/pt-tracker-rules/main/pt_box_ip.json",
  "update_interval": "24h"
}
```

```
{ "rule_set": ["pt-box-ip"], "outbound": "direct" }
```

### 使用方法（open-box / OpenWrt 面板）

面板原生支持按 IP 段分流，**这是唯一不会被面板覆盖的持久做法**（手改 `config.json` 会在下一次热下发时被抹掉）：

1. 面板 → 分流策略 → 新建策略，名称例如「PT盒子直连」，出站选「直连」
2. 在该策略的 **IP CIDR** 字段里，整段粘贴 `pt_box_ip.list` 的内容（一行一条，281 行）
3. 保存后面板会生成一条 `ip_cidr → 直连` 规则；位置建议放在「PT域名集」之前、`geolocation-!cn` 之类的兜底之后

> 注意：BT 握手多数是加密的，靠协议嗅探识别率很低（实测约 4%），IP 匹配才是可靠手段。盒子会换 IP，建议定期用同样的口径重新生成；IPv6 侧按 /64 聚合，因为盒子会轮换接口地址。

## 致谢

- 站点监测数据：**PT监护室** (https://savept.icu)
- 站点信息参考：社区整理的 PT 站点配置文件
- 项目灵感：`maple-zh/pt-site-rulers`

## 更新

规则集通过 GitHub Actions **每日自动更新**（北京时间 08:00），自动同步 PT监护室 的站点存活状态、当前域名并补全新站，有变化时自动提交推送。也可在仓库 **Actions → Update PT rules → Run workflow** 手动触发更新。
