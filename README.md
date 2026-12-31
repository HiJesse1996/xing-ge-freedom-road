# 星哥自由之路

我把自己的交易思路做成了一个小工具，主要是 Muse 做的。

输入股票代码，先看怎么做、怎么赚钱、概率多高、最多亏多少，再往下看细节。

免费试用：https://is.gd/okEZFT

## 核心功能

- **开始分析**：输入任意美股代码（含新股），看正股趋势、关键位和综合结论；第一层先讲赚钱、胜率、风险，细节再展开。
- **四种做法**：Sell Put / Sell Call / Buy Call / Buy Put，每种都写清能赚多少、概率多高、最多亏多少、止盈止损线。Sell Call 只做备兑，不裸卖。
- **一图看懂 · 分享给朋友**：结论下方一键生成分享图，结论下有一句匹配状态的价值投资名言提醒。
- **实盘**：真实成交记录。普通用户每月可自选 15 笔实时看，其余延迟 1–2 小时公开；会员可看全部实时实盘。卖的是复盘，不是跟单。
- **热榜 / 回验**：成交额前 20 筛符合策略的票；推荐结果记录下来，到期结算真实胜率。
- **提醒 / 组合**：帮你盯信号和关键位，帮你算组合风险。通知方式自己选：浏览器通知、X 私信或邮件提醒。
- **问答**：结果图后面不懂就问，只按这份报告的数字回答。
- 数据尽量贴真实行情和期权链，来源、时间和时段都标注；模型估算会明说未核链，不拿假数据凑数。

## 社群与私聊

- 免费群：先登记意向，约满 1000 个意向后开放，再用 X 私信确认、自愿加入，不用先注册账号。
- 会员群：付费会员自动加入普通群和会员小群，小群约 20 人一群，满了开新群。群聊和私信依托 X。
- 私聊：会员期内不限次，尽量实时回复；赞赏用户也可私聊（见下）。

## 定价（理性开通，不要盲目买）

先用免费版，觉得适合再考虑付费。

- **免费版 $0**：核心分析、四种做法、结果图、问答、热榜、每月自选 15 笔实时实盘。
- **赞赏 9.9 港币**：一次性支持，可私聊每月 15 次、每次互动一小时；不含群聊和全部实时实盘。
- **支持者 $4.99/月**：全部实时实盘订阅推送、普通群 + 会员小群、私聊不限次。
- **专业版 $9.99/月（年付 $79）**：支持者全部权益，再加多只自选监测、组合风险、回验详情和完整实盘复盘。专业版可先试用 7 天。

支持 / 会员页：https://ko-fi.com/hijesse1996
收款还没开通，现在先别付款；开通后以页面说明为准。会员按月收费，可随时取消。

## 合规提醒

不承诺收益，不喊单，不带跟单。实盘是个人记录、延迟公开，不构成投资建议；概率是模型估算，不是保证。下单前请核对券商实时行情与期权链，买卖决定与风险由你自己承担。

## 联系我

X：[@HiJesse1996](https://x.com/HiJesse1996)

## English Summary

Xing Ge Freedom Road is a small U.S. stock and options analysis tool built around my own trading approach, mainly created with Muse. Enter a ticker and the first layer answers in plain words: what to do, how it makes money, the estimated win probability, and the maximum loss. It covers four options strategies (Sell Put, Sell Call covered only, Buy Call, Buy Put), a one-image share card with a value-investing quote, real trade records (free users pick 15 real-time trades per month, the rest are delayed 1–2 hours; members see all in real time), a turnover hot list, recommendation outcome tracking, alerts, portfolio risk, and follow-up Q&A on the result. Notification channel is user-chosen: browser, X DM, or email. Market and options-chain data are kept as close to real quotes as possible, with source, time and session labelled; model estimates are marked as not chain-checked.

Free version: https://is.gd/okEZFT
Support / membership (payment not yet enabled — please do not pay yet): https://ko-fi.com/hijesse1996

No return is promised. This is analysis support and a personal trade record, not investment advice or copy trading.

## 更新日志

### 2026-12-30（晚）
- 分析入口定名「开始分析」，第一层先讲赚钱、胜率、风险。
- 结果图按钮改「一图看懂 · 分享给朋友」，结论下加价值投资名言。
- 实盘定版：免费每月自选 15 笔实时、其余延迟 1–2 小时，会员全部实时。
- 通知自选：浏览器通知 / X 私信 / 邮件提醒。
- 社群定版：免费群意向约满 1000 确认开放，会员小群约 20 人一群，群聊私信依托 X。
- 赞赏 9.9 港币可私聊每月 15 次、每次一小时；会员私聊不限次、尽量实时回复。
- 加理性开通与合规提醒；收款未开通，先别付款。

## 2026-12-31 更新

- 首页顺序：宏观 → 实盘 → 分析 → 投研；底部四栏：分析 / 实盘 / 热榜 / 会员。
- 访客版与正式版数据对齐：实盘、宏观、热榜不再出现访客版为空或明显过期。
- 实盘到公开时间后自动发布，访客可直接读取；免费层不显示数量。
- 宏观七项多源备用，单源失败时回退上次成功数据并标注时间。
- 新增自检：每小时检查宏观、核心行情、热榜、实盘公开和期权链抽检。
- 分析提速，删除弹窗不再被底部导航遮挡。
- 分析提速：各数据分支时限收紧，目标 10 秒内出完整报告。
- 交互优化：代码/中文名联想、最近与热门一键分析；结果页底部固定分享/问答/提醒/数据反馈，四策略左右滑对比。
- 实盘显示免费实时剩余笔数与解锁倒计时；热榜先出简版结论；历史可搜索筛选并对比上次；会员状态一页看清。
- 可靠性：行情多源自动切换与熔断，宏观按时段判新鲜并明示数据时间；分析等待显示真实秒数，可取消，上一份报告保留。
- 多市场检测：美股带期权四策略；港股、A股、新加坡、韩国、日本做正股趋势检测，期权整块隐藏。热榜六市场切换，各自成交额前20。
- 界面：首屏见分析输入，底栏五格，字号间距圆角全站统一，热榜紧凑行，结果页指标格。
