# Daily Stock Analysis (`daily_stock_analysis`)

> LLM 驱动的多市场股票智能分析系统：多源行情 + 实时新闻 + 决策仪表盘 + 策略问股 + 自动推送。

- **原项目仓库**：https://github.com/ZhuLinsen/daily_stock_analysis
- **开源协议**：MIT
- **收录版本**：`v3.35.0`（Windows 免安装便携版）
- **分类标签**：`AI 投研` `A股/港股/美股` `决策仪表盘` `Agent 问股`
- **归档日期**：2026-12-05

## 本地部署信息（已验证运行）

- **桌面端便携版**：
  - 安装包保存路径：`C:\Users\ZHOU\Downloads\daily-stock-analysis-windows-noinstall-v3.35.0.zip`
  - 本地部署目录：`C:\EXE\daily_stock_analysis`
  - 主程序入口：`C:\EXE\daily_stock_analysis\Daily Stock Analysis.exe`
  - 桌面快捷方式：`C:\Users\ZHOU\Desktop\Daily Stock Analysis.lnk`
- **Antigravity MCP 直连与看板集成（免外部大模型 API）**：
  - Python 源码与虚拟环境：`C:\EXE\dsa`（`.venv` Python 3.12 + `mcp 1.30.0`）
  - Antigravity 插件目录：`C:\Users\ZHOU\.gemini\config\plugins\stock-dashboard`
  - 本地行情缓存：`C:\EXE\dsa\data\dashboard_cache.json`
  - 自动定时刷新：Windows 计划任务 `StockDashboardAutoRefresh`（工作日 `15:10` 收盘后及开机登录后自动静默更新行情与指标）
  - 数据源加速优化：已将 `TENCENT_PRIORITY=0`、`BAOSTOCK_PRIORITY=1` 设为优先，规避东财直连 SSL 超时阻塞。

## 核心功能与覆盖范围

1. **多市场覆盖**：支持 A股（`600519`）、港股（`hk00700`）、美股（`AAPL`）、日股（`7203.T`）、韩股（`005930.KS`）、台股（`2330.TW`）、ETF 及显式登记指数。
2. **输出形态**：
   - **个股决策仪表盘**：核心结论、综合评分、趋势研判、买卖参考点位、风险警报、利好催化与操作检查清单。
   - **每日大盘复盘**：主要指数涨跌、涨跌家数、涨停/跌停统计与领涨/领跌板块。
   - **Agent 策略问股（`/chat`）**：内置均线金叉、缠论、波浪理论、多头趋势、事件驱动、成长质量等策略。
3. **双模式运行**：
   - **本地桌面版 / WebUI**：双击桌面快捷方式打开图形界面即可配置自选股、API Key、定时任务与查看历史报告。
   - **GitHub Actions 零成本云端托管**：Fork 原仓库后配置 Secrets，即可在每个工作日北京时间 `18:00` 自动运行并推送至企业微信、飞书、Telegram、Discord、Slack 或邮箱。

## 关键配置与避坑提示

- **AI 模型配置**：支持任意 OpenAI 兼容接口、DeepSeek、通义千问、Gemini、Claude 或本地 Ollama（无需强行使用 README 中赞助商中转站）。
- **行情数据源**：默认 AkShare / Baostock / YFinance 可零配置启动，但免费源易受限流或接口变更影响；长期稳定分析建议补充 `TUSHARE_TOKEN`、`TICKPLUS_API_KEY`（A 股）或 `Longbridge`（港美股）。
- **新闻搜索源**：至少配置一个搜索服务（如博查 `BOCHA_API_KEYS`、Tavily `TAVILY_API_KEYS`、SerpAPI 或自建 SearXNG），否则消息面与催化因素深度会明显降低。
- **版本说明**：若 `v3.35.0` 打包版在特定模板渲染或飞书通知遇到兼容性问题，可关注官方后续 Release 或直接通过源码短路径（如 `C:\dsa`）运行最新 `main` 分支。
- **风险提示**：所有评分与点位仅供数据研究参考，不构成真实投资建议。
