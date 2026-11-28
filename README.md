# XZ 内容数据面板

给 WordPress 站点做的内容数据面板：从 Nginx 访问日志里算出**文章真实阅读量**，在后台仪表盘直接看哪些文章、哪类内容真正有人在读。

为 [xiaozou123.cn](https://xiaozou123.cn) 而写，但任何 Nginx + WordPress 的站点都能用。

## 它解决什么问题

站点没装统计插件，想知道"哪些文章受欢迎"却无从下手。其实 Web 服务器日志里一直记着每一次访问，只是没人去读。

这个插件把日志读成一张能被决策的排行榜，并且**把脏数据挡在外面**——爬虫、扫描器、刷量会让排行榜彻底失真。

## 界面

**WordPress 后台 → 仪表盘**，顶部第一块就是：

- 有效文章阅读 / 独立访客 / 最能打的类型 / 已剔除异常流量
- 近 12 个月迷你走势
- 「查看完整面板」进入全量排行

**后台 → 仪表盘 → 内容数据 → AI 总结** 配置大模型（可选）。

**后台 → 仪表盘 → 内容数据** 是完整面板：类型表现、文章排行（可筛选、可排序、每页 20 篇分页、点开看单篇月度曲线）、流量来源、设备构成、以及这份数据是怎么算出来的。

## 为什么数字比你想的少

日志里 127 万行请求，真实文章阅读可能只有 2.6 万次。差的那些不是被漏掉，是本来就不该算。清洗分四层，顺序不能乱：

| 层 | 判据 | 典型占比 |
|---|---|---|
| 机器人 UA | UA 含 bot/spider/crawl/exporter 等，或伪装成浏览器的采集器 | 大部分 |
| 扫描器 IP | 日志期内访问过 `wp-login.php` / `xmlrpc.php` / `wp-config.php` / `wp-admin` | ~23% |
| 刷量日 | 单日 PV 超该文日中位数 8 倍，且人均 1 次、几乎无 referer | 视情况 |
| 高频重复 | 同一 IP 单日超 10 次的部分 | 少量 |

面板底部把每一层的剔除量都列出来，数字可核对，不用盲信。

## 安装

```bash
cd wp-content/plugins
git clone https://github.com/dellzou/xz-analytics.git
cd xz-analytics && chmod +x bin/refresh.sh
wp plugin activate xz-analytics
```

然后生成第一份数据（约 1 分钟，取决于日志大小）：

```bash
./bin/refresh.sh
```

数据写到 `wp-content/uploads/xz-analytics/stats.json`，仪表盘立刻就能看到。

### 每日自动刷新

```bash
crontab -e
```

```
30 3 * * * /path/to/wp-content/plugins/xz-analytics/bin/refresh.sh --quiet >> /var/log/xz-analytics.log 2>&1
```

## 数据目录与安全

统计数据和 AI 配置**不放 web 可访问目录**。默认位置是 WordPress 根目录的上一级
（`dirname(ABSPATH)/xz-analytics-data`），可用 `wp-config.php` 覆盖：

```php
define('XZ_ANALYTICS_DATA_DIR', '/www/xz-analytics-data');
```

目录里放 `stats.json`、`posts.json`、`pages.json`、`ai-config.json`，建议权限
`750`、属主为 php-fpm 运行用户（多数是 `www`）。

**若数据目录落在 web 根内**（例如可写权限不足时回退到 `uploads/xz-analytics`），
插件会在后台顶部给出黄色告警——那种情况下任何人都能直接下载你的流量数据和 API key。

**宝塔用户注意**：站点「防跨站攻击」会在根目录生成 `.user.ini`：

```ini
open_basedir=/path/to/wordpress/:/tmp/
```

数据目录不在这个列表里，PHP 就读不到，面板会显示「PHP 没有读取权限」。需要补上：

```ini
open_basedir=/path/to/wordpress/:/tmp/:/www/xz-analytics-data/
```

该文件默认带 `chattr +i` 不可修改属性，改前要 `chattr -i`，改完记得 `chattr +i` 恢复，
并 `systemctl reload php-fpm-83` 让配置生效。

## 安全自查清单

改动本插件前先过一遍：

- [ ] 新增的文件会不会落在 web 可访问路径下？数据、日志、配置一律放 web 根之外
- [ ] 涉及凭据（API key）的地方，是否可能被公网下载、写进 git、或写进 HTML 输出？
- [ ] 后台新增的入口是否做了 `current_user_can()` 与 nonce 校验？
- [ ] 外部输入（URL 参数、POST 内容）是否转义后再输出？
- [ ] 调外部 API 的代码是否设置了超时，失败是否降级而不是白屏？
- [ ] 改了服务器配置（nginx/php）是否先备份，是否记录回滚方式？

## AI 总结（可选）

面板底部「这份数据说明了什么」默认由规则模板生成。配置大模型后，可以改由模型根据统计摘要写结论，**规则模板保留为降级兜底**——没配 key、调用失败、返回不是合法 JSON，都会自动回落。

### 开启

后台 **仪表盘 → 内容数据 → AI 总结**，选服务商、确认 base_url 与模型名、填 API Key，点「测试连接」验证，再勾选启用并保存。

支持任何**兼容 OpenAI 接口格式**的 API。常见可直接接入的：

| 服务商 | base_url | 模型示例 |
|---|---|---|
| DeepSeek | `https://api.deepseek.com/v1` | `deepseek-chat` |
| 通义千问（阿里云百炼） | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |
| 智谱 GLM | `https://open.bigmodel.cn/api/paas/v4` | `glm-4-plus` |
| Kimi | `https://api.moonshot.cn/v1` | `moonshot-v1-8k` |
| 豆包（火山方舟） | `https://ark.cn-beijing.volces.com/api/v3` | 控制台的接入点 ID |
| 文心一言（百度千帆） | `https://qianfan.baidubce.com/v2` | `ernie-4.0-8k` |
| 腾讯混元 | `https://api.hunyuan.cloud.tencent.com/v1` | `hunyuan-turbos-latest` |
| MiniMax | `https://api.minimax.cn/v1` | `MiniMax-Text-01` |
| 硅基流动 | `https://api.siliconflow.cn/v1` | `deepseek-ai/DeepSeek-V3` |
| OpenAI | `https://api.openai.com/v1` | `gpt-4o-mini` |
| 本地 Ollama / vLLM | `http://127.0.0.1:11434/v1` | `qwen2.5:7b` |

模型名更新很快，以上只是常见值，以厂商控制台的模型列表为准，界面上可以直接改写。

配置存在 `ai-config.json`（web 根之外，权限 0600），后台只显示掩码，不回显明文。

### 什么时候生成

跟着数据刷新走：每天 3:30 重新分析日志后生成一次，结果写进 `stats.json`，面板打开时直接读取。同一份数据只算一次，措辞稳定、成本固定，也不依赖浏览器是否还开着。

后台不提供「立即生成」按钮，原因是服务器出于安全考虑禁用了 PHP 执行外部命令的能力（`exec`、`shell_exec`、`proc_open`），这是防止恶意代码执行的常规加固手段。要立刻重算，SSH 上跑一次：

```bash
./bin/refresh.sh
```

调试用：`python3 bin/ai_summary.py --dry-run` 只看提示词；`--mock` 写一份假数据，不花钱也能调前端样式。

### 它拿到的是什么

不是原始日志，也不是完整面板数据，而是 `stats.json` 里的 `digest` 字段——约 1.5K token：总览、六类内容表现、TOP15 文章、近 30 天日序列的异常点、来源结构、设备构成、新文与零流量文清单。

**异常点（暴涨日/断崖日/新文强势）在 Python 里算好**，模型只负责解读，不负责计算。这是刻意的：让模型做算术，它一定会编。

### 输出与校验

模型返回结构化 JSON（`headline` / `findings[]` / `actions[]`），前端按风险等级上色渲染，每条结论都带 `evidence` 数字。

生成后会做一次数字校验：把结论里出现的数字与摘要里的数值比对，对不上的列进 `unverified_numbers`，面板底部会提示「有 N 个数字在原始数据里找不到出处」。不直接丢弃，是怕误杀四舍五入和阈值（比如「60 天」）造成的正常差异。

### 成本

一次约 2K 输入 + 600 输出。DeepSeek 大概 0.002 元/次，每天一次，一个月不到 1 毛。

## 配置

`bin/refresh.sh` 会自动从插件位置推断 WordPress 根目录，无需配置。分析脚本的路径可以用环境变量覆盖：

| 变量 | 默认值 | 说明 |
|---|---|---|
| `XZ_ACCESS_LOG` | `/www/wwwlogs/wordpress.local.log` | Nginx access log，**唯一必须对上的一项** |
| `XZ_POSTS_JSON` | 由 refresh.sh 指定 | 文章元数据 |
| `XZ_PAGES_JSON` | 由 refresh.sh 指定 | 页面 slug 列表 |
| `XZ_STATS_OUT` | 由 refresh.sh 指定 | 输出 JSON |

> 日志路径因面板/系统而异，宝塔是 `/www/wwwlogs/`，LNMP 是 `/home/wwwlogs/`，Debian 系默认 `/var/log/nginx/`。对不上就改 `refresh.sh` 里的默认值或设环境变量。

## 目录结构

```
xz-analytics/
├── xz-analytics.php        # 插件主体：仪表盘小工具、面板页、ajax 输出
├── assets/
│   ├── panel.html          # 面板模板，__DATA__ 由 PHP 注入 JSON
│   ├── admin.css
│   └── admin.js            # iframe 高度自适应
└── bin/
    ├── refresh.sh          # 导出文章元数据 + 跑分析，cron 入口
    ├── xz_stats.py         # 日志分析与四层清洗，产出 digest
    ├── ai_summary.py       # 可选：把 digest 交给大模型写成结论
    └── ai-config.example.json
```

面板本身是零依赖的单文件 HTML（纯 SVG 画图，不加载任何 CDN），所以离线也能开，也不受后台样式干扰。

## 已知局限

- **UV 按 IP 去重**。同一出口 NAT 下的多人会被算成一个，UV 偏低。
- **没有停留时长和会话深度**。日志里有这些信息，但目前没解析。
- **刷量判定是启发式的**。真实爆款也可能触发"人均 1 次"——所以面板把剔除明细列出来了，有疑问可以自己核。
- 每次全量扫描全部日志。日志涨到千万行级别后需要改成增量解析。

## License

MIT
