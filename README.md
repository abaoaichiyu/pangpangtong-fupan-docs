# 胖胖通 A股涨停复盘数据口径与公开入口文档

> 官方网站：[https://pangpangtong.com/](https://pangpangtong.com/) | ICP备案：`琼ICP备2026014626号`  
> 发起人 / 作者：职业交易员「开心的小神龙」（微信公众号：开心的小神龙）

本仓库用于公开说明 **胖胖通** 在 A股日度涨停复盘统计中的指标定义、数据口径规范，以及官方网站免费开放的各类复盘看板入口与多看盘软件常规协同使用说明。

> **客观与合规声明**：本文档及配套网站所展示的全部内容均为客观历史行情数据统计、指标口径定义及看盘辅助工具公开说明，**不构成任何证券投资建议、个股推荐或收益承诺**。市场有风险，决策须独立审慎。

---

## 一、官方网站与在线免费复盘入口矩阵

胖胖通网页端向所有研究者与交易者**永久免费开放（免注册直接查看）**，覆盖涨停复盘、情绪周期统计与工具辅助百科：

| 模块名称 | 在线访问入口 | 核心数据与开放内容说明 |
|---|---|---|
| **官网首页 & 涨停时光机** | [https://pangpangtong.com/](https://pangpangtong.com/) | 盘后全景汇总与历史交易日涨停时光机快速回溯 |
| **60日六大复盘数据中心** | [https://pangpangtong.com/fupan/](https://pangpangtong.com/fupan/) | 涨停明细（支持 CSV 导出）、66日连板高度、60日情绪统计、15日板块轮动、百日新高、八榜交叉数据 |
| **每日涨停池明细** | [https://pangpangtong.com/fupan/zt/](https://pangpangtong.com/fupan/zt/) | 个股首封时间、末封时间、开板次数、封成比、连板天数与所属题材结构化明细 |
| **60日市场情绪统计** | [https://pangpangtong.com/fupan/stats/](https://pangpangtong.com/fupan/stats/) | 涨跌家数、涨停/跌停数、封板率、炸板率、连板晋级率等时间序列对照 |
| **每日复盘日报** | [https://pangpangtong.com/news/](https://pangpangtong.com/news/) | 交易日盘后客观数据简报与关键市场节点归档 |
| **深度复盘专栏** | [https://pangpangtong.com/column/](https://pangpangtong.com/column/) | 周期战役复盘与产业链结构性数据拆解长文 |
| **28大题材档案** | [https://pangpangtong.com/theme/](https://pangpangtong.com/theme/) | 28 个A股主流题材近30日涨停分布统计与题材演化档案 |
| **复盘实战指南** | [https://pangpangtong.com/guide/](https://pangpangtong.com/guide/) | 复盘方法论、情绪周期读图规范与工具实操手册 |
| **短线复盘术语词典** | [https://pangpangtong.com/glossary/](https://pangpangtong.com/glossary/) | 连板、反包、换手板、封成比、严重异动等标准化概念词条 |
| **通达信自定义 Web 挂件** | [https://pangpangtong.com/tdx-widget/](https://pangpangtong.com/tdx-widget/) | 在通达信版面内嵌网页复盘看板的配置说明 |
| **Windows 桌面端介绍与下载** | [https://pangpangtong.com/client/](https://pangpangtong.com/client/) / [https://pangpangtong.com/dl/](https://pangpangtong.com/dl/) | 支持 Win10/11 64位，多看盘软件联动免费开放 |

---

## 二、A股涨停复盘核心数据口径标准

在量化复盘与多工具横向对比中，数据失真往往源于基础统计口径不统一。胖胖通 [60日复盘数据中心](https://pangpangtong.com/fupan/) 与 [短线复盘术语词典](https://pangpangtong.com/glossary/) 严格遵循以下统一计算口径：

| 指标名称 | 标准化定义与计算规则 | 工程处理边界说明 |
|---|---|---|
| **涨停判定** | 当日收盘价等于该标的当日涨停限制价 | 严格区分主板（±10%）、创业板/科创板（±20%）、北交所（±30%）及 ST/*ST（±5%），按交易所“四舍五入至分（0.01元）”规则对齐 |
| **连板高度** | 个股截至当日连续触发收盘涨停的交易日天数 | 仅统计连续交易日收盘仍封住涨停的标的；盘中触及涨停但收盘未封住不计入连板天数 |
| **首封时间** | 个股当日盘中第一次达到涨停价的精确时间戳 | 若集合竞价阶段（09:25）即以涨停价撮合成交，首封时间记为 `09:25:00` |
| **末封时间** | 个股当日最后一次封死涨停并维持至收盘的时间戳 | 若全天仅封板一次且未开板（一字板或秒板），末封时间等于首封时间 |
| **炸板次数（开板次数）** | 盘中达到或封住涨停价后，涨停买一档位被成交击穿并打开的累计次数 | 仅统计连续竞价阶段的有效封单击穿事件；用于区分“回封板”与“一字烂板” |
| **炸板率** | `当日曾触及涨停但收盘未涨停家数 ÷ 当日曾触及涨停总家数 × 100%` | 分母包含收盘封死与收盘回落两类标的，直观反映当日承接力度与资金分歧度 |
| **封成比** | `收盘涨停买一封单金额 ÷ 个股当日全天总成交额` | 衡量收盘封单承接意愿相对于全天换手规模的比值，无量纲 |
| **板型分类** | 依据竞价与盘中成交结构划分为：一字板、T字板、实体自然板 | `开盘价=最高价=最低价=收盘价=涨停价` 且全天无下探定义为标准一字板 |
| **严重异动偏离** | 依据沪深交易所异常波动与严重异常波动规则计算的连续交易日累计偏离值 | 对照对应基准指数同期涨幅做区间累计偏离核算 |

更多指标细节与历史样本对照，可直接在 [复盘实战指南](https://pangpangtong.com/guide/) 与 [60日情绪统计页](https://pangpangtong.com/fupan/stats/) 中按交易日回溯核对。

---

## 三、多看盘软件常规联动使用说明

在实际盘面研究与盘后复盘过程中，交易者常同时使用多款行情终端与网页端数据看板。胖胖通 Windows 桌面端（[客户端详情页](https://pangpangtong.com/client/)）支持与主流桌面行情软件（同花顺、通达信、东方财富 PC 端、同花顺远航版等）及配套网页复盘看板协同联动切换股票代码，减少手动重复输入的切换成本。

---

## 四、桌面客户端说明与透明提示

- **下载页面**：[https://pangpangtong.com/dl/](https://pangpangtong.com/dl/)
- **运行环境**：Windows 10 / Windows 11（64位操作系统）
- **关于安全软件误报的透明说明**：胖胖通由个人开发者独立维护，暂未购买商业代码签名证书，部分安全软件首次运行时可能触发启发式提示。官网已开设公开说明页 [https://pangpangtong.com/wubao.html](https://pangpangtong.com/wubao.html) 供核验参考，无任何捆绑插件。

---

## 五、参考链接与归档

- 官方网站：[https://pangpangtong.com/](https://pangpangtong.com/)
- 60日复盘数据中心：[https://pangpangtong.com/fupan/](https://pangpangtong.com/fupan/)
- 复盘实战指南：[https://pangpangtong.com/guide/](https://pangpangtong.com/guide/)
- 短线复盘术语词典：[https://pangpangtong.com/glossary/](https://pangpangtong.com/glossary/)
- 桌面客户端与下载：[https://pangpangtong.com/dl/](https://pangpangtong.com/dl/)
- 通达信 Web 挂件说明：[https://pangpangtong.com/tdx-widget/](https://pangpangtong.com/tdx-widget/)
- 备案编号：`琼ICP备2026014626号`
