# 固定恢复入口

最新有效正文仍为 U018。BookFn-A1-04 已完成（父提交 e1e2f9ce1491207e183a2679ffc2cefc0bd56c67，实际 main 为准）。固定正文输入 b43cfd809cd67f52c222e2bdc56d7b394c20fd5d 的18个正文 blob 全部一致；[覆盖清单](reviews/BookFn-A1-manifest.json)、[A1-01](reviews/BookFn-A1-01.md)、[A1-02](reviews/BookFn-A1-02.md)、[A1-03](reviews/BookFn-A1-03.md)、[A1-04](reviews/BookFn-A1-04.md)。累计完整回读 U001–014（含引注），其中 U012–014 三份冻结数学记录重新核算均匹配；U015–018 尚待本轮全书原文审查。历史正文及冻结记录不动。

实际上游 ec19bcd469ca96d629de70b0222fe6cf8d5d8f8a，PTS 0.5.4 / CCP 2.0，继承 KA 来源可靠性/证成职责、EEM/SM、RCC/CYM/RMW、父问题返回；上游未变。不改架构、不发布博客。S01–06 均候选；U011 可作为 S03 反向终检的建议仍未采纳。

下一 **BookFn-A1-05**：先核两仓库最新 HEAD、上游规范及并发，对比全部 18 正文 blob 与固定清单；仅审查档案推进则继续固定输入。读 A1-01–04、manifest、Q09 方向审查及 U015/U016 自审，完整回读 U015–016 正文与引注、A44–49，实际复算 U015-text-units-check.json 与 U016-ascii-domain-check.json，记录当前环境与原记录可比性、未获运行时版本等限制。不把人为选取样例或有限穷举视为发现真实模型盲区。核评价尺度、未知的存在与具体遗漏证据、闭合范围和行动充分性、解决问题与暂缓研究的不同职责；追踪 BF04-5 的接缝、A1-03 的条件限定及 Q07 暂存理由。之后 A1-06 完整回读 U017–018、必要 U017-X/Q17-A1，继承 BF01-1/4、BF03-2、BF04-3；原文覆盖全部完成后再做全书级原始命题、证据/依赖、共同盲区、RCC/CYM、结构与继续/修订/候选收束审查。不自动 U019、不擅改旧正文或采纳正式章节、不提前宣布完成。若并发已完成下一阶段，先复核其实际记录并去重。

A1-04 登记 BF04-1–5：分布/单次预测与有限样本校准措辞；条件期望与实际结果/识别条件；固定规则的真实证据响应与归属；给定反馈协议及固定点存在不等于可找到（补数迭代会交替）；RCC/CER/方向接缝。数学两分布、八策略及八确定性输入输出、概率不动点全部复核匹配；不是模型实证。已核 Binder ICLR 2025、Xiao ICML 2026、Yax v2、Blandfort、Fleming/Lau、Perdomo、KDD selective labels、Crystal/Foote、Ackerman **ICLR 2026 正式发表及 arXiv v3**、MIRROR 摘要、Rummens/Cuypers、Gijsbers/Rummens reply、Oesterheld 等。部分文献限摘要或相关段，未完整复现实验或核所有引注、影响量/更正/撤稿。Q07 暂存，Q09 部分回答，主体性及 Neumann 强异议仍未解决，无新福利、内部状态或读者实验。

CCP §3.1：本阶段关键原文/记录可恢复；持久化、远端复验后及下一重型任务前实际判断 continue/narrow/handoff；容量不可测，不机械迁移，若关键依赖无法可靠恢复或并发不收敛则完整交接。