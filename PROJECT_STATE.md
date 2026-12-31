# 项目状态记录

## 当前状态

- 版本：V1.9（2026-12-31）
- 2026-12-31：完成邮件与调度优化
  - 定时任务由每天 3 次改为每天 1 次：`cron: '0 2 * * *'`，UTC 02:00 = 北京时间 10:00
  - 邮件发送与构建解耦：`SEND_EMAIL` 仅对定时任务和手动触发开启，push 触发的构建不发邮件
  - 新增周报邮件推送：每周一在日报之外，单独发送上周周报（`send_weekly_email`）
  - 新增月报邮件推送：每月 1 日在日报之外，单独发送上月月报（`send_monthly_email`）
  - 邮件发送逻辑抽成通用 `_send_mail`，日报 / 周报 / 月报共用
  - Actions 增加 `concurrency`，Commit 步骤改为 `git pull --rebase` + 普通 push（去掉 `--force`），避免并发提交互相覆盖
- 2026-10-31：V1.8 月报上线（`summarize_monthly` + `render_monthly_html`，每月 1 日生成）

## 外部依赖

- DeepSeek API Key（GitHub Secrets: LLM_API_KEY）
- QQ 邮箱授权码（GitHub Secrets: QQ_EMAIL_AUTH_CODE）
- 收件邮箱（Variables: MAIL_TO = 1051414186@qq.com）
- 可选环境变量：LLM_BASE_URL、LLM_MODEL、QQ_EMAIL_USER

## 关键决策

- 用 Python 规则聚类而不是纯 AI 聚类（省钱 + 可控）
- 用 QQ SMTP 而不是 Resend/Brevo（海外 SaaS 封锁 GitHub IP）
- 归档 + 周报 + 月报用 JSON 数据源，不解析 HTML（结构化更可靠）
- 定时任务每天只跑一次（10:00），兼顾成本与使用体验
- push 触发只做构建验证、不发邮件，避免改代码时误发
- 周报 / 月报单独成邮件（周一 / 每月 1 日），不合并进日报
- Commit 用 rebase + 普通 push，配合 concurrency 防止覆盖手动提交

## 已知问题

- 国内 RSS 源（36氪、机器之心、新智元）不稳定，已下线
- Resend/Brevo 在 GitHub Actions 环境下 403，已弃用
- GitHub Actions 的 cron 可能延迟几分钟，10:00 的邮件偶尔会晚到
- 如果某天一条新闻都没抓取到，`main()` 会直接返回，当天的日报、周报 / 月报均不会生成
- `actions/checkout@v4`、`actions/setup-python@v5` 会报 Node.js 20 弃用警告，暂不影响运行

## 待办

- [ ] 游戏行业日报（暂缓）
- [ ] 3 个月后考虑数据入库
- [ ] 可选：升级 actions 版本，消除 Node.js 20 警告

## 近期待验证

- [ ] 2027-01-01 10:00：是否收到「日报 + 2026-12 月报」两封邮件
- [ ] 2027-01-04 10:00：是否收到「日报 + W53 周报」两封邮件
- [ ] push 改动后是否不再发邮件
- [ ] 手动 Run workflow 是否仍可正常发邮件
