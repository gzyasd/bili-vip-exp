# bili-vip-exp

B站大会员「每日看视频 1 分钟领 10 经验」自动领取脚本，支持本地运行、GitHub Actions 定时任务以及阿里云函数计算。

> 本项目与哔哩哔哩官方无关，仅供学习与自动化实践。请只在你拥有或获授权操作的账号上使用，并遵守哔哩哔哩的用户协议、活动规则及适用法律法规；请勿将本项目用于绕过安全验证、批量滥用接口、获取不当利益或其他违法用途。脚本依赖平台接口与活动规则，它们变更时脚本可能失效，不保证长期可用。

## 许可与使用

本项目采用 [MIT License](LICENSE) 开源。**任何人均可免费使用、复制、修改、合并、发布、分发、再许可或销售本项目，包括用于商业用途**，只需保留原始版权声明和许可声明。完整条款以 [LICENSE](LICENSE) 为准。

许可证只授予版权及相关权利，不豁免适用法律法规、平台规则或他人权利；软件按「现状」提供，不附带任何明示或默示担保。

## 功能

- 随机选择一个热门视频上报观看心跳，随后调用大会员每日经验领取接口。
- 区分领取成功、已领取、登录失效、csrf 校验失败、请求频繁等情况。
- 可选通过钉钉、Server酱或 PushPlus 推送结果与凭证失效提醒。

## 使用方式

### GitHub Actions

1. Fork 本仓库，或在你自己的仓库中创建同样的文件。
2. 在**你自己的仓库**中进入 `Settings → Secrets and variables → Actions`，新建 Secrets：`SESSDATA`、`BILI_JCT`（必填），以及可选的 `NOTIFY_TYPE`、`DINGTALK_WEBHOOK`、`NOTIFY_ON_SUCCESS`。
3. 在 `Actions` 页面选择「B站每日大会员经验领取」，可以手动点击 `Run workflow` 试运行。定时任务默认每天 UTC 00:00（北京时间 08:00）运行。

示例 workflow 只传递了上面列出的 Secrets。若要使用 Server酱或 PushPlus，需要在 `.github/workflows/bili_vip_exp.yml` 中把对应的环境变量传给脚本。Fork 不会复制 Secrets，请不要把登录凭证发给仓库作者或其他人。

仓库内的「仓库保活」workflow 使用 `KEEPALIVE_PAT` Secret 推送时间戳，供维护者按需使用；这不是领取经验所必需的，在 Fork 中请自行决定是否启用并配置。

### 本地运行

程序只使用 Python 标准库，可使用 Python 3.10+：

```bash
python bili_vip_exp.py
```

本地调试可在脚本同目录新建 `config.json`（该文件已被 `.gitignore` 忽略，**不要提交**）：

```json
{
  "sessdata": "请替换为你的实际值",
  "bili_jct": "请替换为你的实际值"
}
```

也可以像云端一样通过环境变量提供配置。环境变量优先于 `config.json`。

### 阿里云函数计算

脚本入口为 `handler(event, context)`，并在环境变量中配置 `SESSDATA`、`BILI_JCT` 等值即可。

## 配置项

| 名称 | 必填 | 说明 |
| --- | --- | --- |
| `SESSDATA` | 是 | B站登录凭证，仅填在你自己的本地环境或仓库 Secrets 中 |
| `BILI_JCT` | 是 | B站 csrf 值 |
| `NOTIFY_TYPE` | 否 | `none`（默认）、`serverchan`、`dingtalk` 或 `pushplus` |
| `SERVERCHAN_KEY` | 否 | 使用 Server酱时的 SendKey |
| `DINGTALK_WEBHOOK` | 否 | 钉钉自定义机器人的完整 webhook 地址；当前消息前缀为 `【GZY】`，请自行配置匹配的关键词 |
| `PUSHPLUS_TOKEN` | 否 | 使用 PushPlus 时的 token |
| `NOTIFY_ON_SUCCESS` | 否 | 设为 `true` 时成功领取也推送，默认 `false` |

## 注意

- `SESSDATA`、`BILI_JCT` 是登录凭证，`config.json` 和各类通知密钥都不要写入代码或提交到仓库。若曾误提交，请立即在对应平台撤销或更换。
- 本项目不提供也不保证任何收益；使用前请自行确认账号操作与自动化方式符合平台规则及你所在地的法律。

## 许可证

[MIT License](LICENSE) © 2026 gzyasd
