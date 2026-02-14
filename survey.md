# 调研
## 数据
### Multi-domain Coreference (MuDoCo) dataset
（原资源地址发布于github）
This is a dataset of authored short dialogs between an imagined user and an imagined conversational assistant. 
[Our LREC 2020 paper](http://www.lrec-conf.org/proceedings/lrec2020/pdf/2020.lrec-1.13.pdf) has more details
about the structure of the data and annotations.

* Data format
    
$~~~~$At the top level is the domain name, then each dialog (or "thread") is listed by its unique identifier. Eachdialog is tagged by split, either 'train', 'test', or 'eval'.Within each dialog the turns are listed individually, with the turn's number, text, and any related annotations contained within the turn itself. The named entity, reference, and link annotations all contain the text of the mention along with the start and end character indices of the mention and the turn number where the mention occurrs (for redundancy). 


An example from dialog `0000f044-7e8e-c435-23f2-339d1432d27c` in the 'calling' domain:
```json
{
    "domain": "calling",
    "dialogs": {
        "0000f044-7e8e-c435-23f2-339d1432d27c": {
            "split": "test",
            "turns": [
                {
                    "number": 1,
                    "utterance": "Did Paula call me ?",
                    "named_entities": {
                        "person": [
                            {
                                "turn_id": 1,
                                "span": {
                                    "start": 4,
                                    "end": 9
                                },
                                "text": "Paula"
                            },
                            {
                                "turn_id": 1,
                                "span": {
                                    "start": 15,
                                    "end": 17
                                },
                                "text": "me"
                            }
                        ]
                    },
                    "references": {
                        "personal_pronoun": [
                            {
                                "turn_id": 1,
                                "span": {
                                    "start": 15,
                                    "end": 17
                                },
                                "text": "me"
                            }
                        ]
                    },
                    "links": []
                },
                {
                    "number": 2,
                    "utterance": "No sir , she didn't .",
                    "named_entities": {
                        "person": [
                            {
                                "turn_id": 2,
                                "span": {
                                    "start": 9,
                                    "end": 12
                                },
                                "text": "she"
                            }
                        ]
                    },
                    "references": {
                        "personal_pronoun": [
                            {
                                "turn_id": 2,
                                "span": {
                                    "start": 9,
                                    "end": 12
                                },
                                "text": "she"
                            }
                        ]
                    },
                    "links": [
                        [
                            {
                                "turn_id": 1,
                                "span": {
                                    "start": 4,
                                    "end": 9
                                },
                                "text": "Paula"
                            },
                            {
                                "turn_id": 2,
                                "span": {
                                    "start": 9,
                                    "end": 12
                                },
                                "text": "she"
                            }
                        ]
                    ]
                },
                {
                    "number": 3,
                    "utterance": "Just thought I'd check .",
                    "named_entities": {
                        "person": [
                            {
                                "turn_id": 3,
                                "span": {
                                    "start": 13,
                                    "end": 14
                                },
                                "text": "I"
                            }
                        ]
                    },
                    "references": {
                        "personal_pronoun": [
                            {
                                "turn_id": 3,
                                "span": {
                                    "start": 13,
                                    "end": 14
                                },
                                "text": "I"
                            }
                        ]
                    },
                    "links": [
                        [
                            {
                                "turn_id": 1,
                                "span": {
                                    "start": 15,
                                    "end": 17
                                },
                                "text": "me"
                            },
                            {
                                "turn_id": 3,
                                "span": {
                                    "start": 13,
                                    "end": 14
                                },
                                "text": "I"
                            }
                        ]
                    ]
                }
            ]
        }
    }
}

```
### REWRITE
（本地资源）
来自于文章 `Improving Multi-turn Dialogue Modelling with Utterance ReWriter`。

该数据集是通过抓取中国流行社交媒体平台上的多轮对话，并由人工对最后一轮对话进行重写标注生成的。规模与 MuDoCo 相当，其所有的目标语句（target/重写后的句子）都与源语句（source utterances）不同。数据规模：包含约 20,000 条样本（训练集 18k，验证集 1k，测试集 1k）。
### RESTORATION
（原资源地址失效）
`Improving Open-Domain Dialogue Systems via Multi-Turn Incomplete Utterance Restoration`

* 来自腾讯AIlab，总计约 20.4 万 条样本。
* 平均包含 6 轮 对话。
* 上下文平均长度约为 38.36 个 token（REWRITE 约为 18.63 个），且变化方差更大 。
* RESTORATION 中约有 40% 的样本不需要进行任何修改（即原始回复已经是完整的），而 REWRITE 数据集中的所有样本都需要重写 。这使得该数据集更具挑战性，因为模型不仅要学会重写，还要学会判断“何时不需要重写”。
### CANARD
(原资源地址失效)
源自文章 `Can You Unpack That?Learning to Rewrite Questions-in-Context`

CANARD 是一个用于上下文问题重写的数据集，它包含一系列问题，每个问题都置于一个对话上下文中，并附有与上下文无关的重写版本。每个问题的上下文指的是问题之前的对话语句。CANARD 可用于评估处理重要语言现象（例如共指和省略消解）的问题重写模型。CANARD 基于 QuAC（Choi 等人，2018） ——一个对话式阅读理解数据集，其中答案选自维基百科文章的给定章节。QuAC 中的一些问题无法用给定的章节作答。对于这类问题，我们使用“我不知道”作为答案。

**Example**

```
"History": [

            "Ara Parseghian",

            "First national title",

            "When did ara parseghian win his first title.",

            "In 1966,"

          ],

"Question": "what was their record for that year?",

"Rewrite": "what was Ara Parseghian's record for 1966?",

"QuAC_dialog_id": "C_4ae4e1bbf2534dd18304f05d7f88a440_0",

"Question_no": 2
```
### QuAC
来自文章`QuAC : Question Answering in Context`

[QuAC网址](https://quac.ai/)

情境问答数据集用于建模、理解和参与信息寻求对话。数据实例包含两名众包工作者之间的交互式对话：（1）一名学生 （1）提出一系列自由形式问题，以尽可能多地了解隐藏的维基百科文本；（2）一位老师 QuAC 要求参与者提供文本中的简短摘录（段落）来回答问题。QuAC 引入了现有机器理解数据集所不具备的挑战：它的问题通常更加开放，难以回答，或者只有在对话上下文中才有意义。
### ESCI
文章`Shopping Queries Dataset: A Large-Scale ESCI Benchmark for Improving Product Search`

[github地址](https://github.com/amazon-science/esci-data)

我们推出“购物查询数据集”，这是一个包含大量复杂搜索查询的数据集，旨在促进查询与产品语义匹配领域的研究。对于每个查询，该数据集提供最多 40 个潜在相关结果，并附有 ESCI 相关性判断（完全匹配、替代、互补、不相关），以表明产品与查询的相关性。每个查询-产品对都附带附加信息。该数据集支持多种语言，包含英语、日语和西班牙语的查询。

发布此数据集的主要目的是为构建新的排名策略创建基准，并同时识别可用于改善客户产品搜索体验的有趣结果类别（例如，替代品）。文献中使用此购物查询数据集研究的三个不同任务（参见 https://amazonkddcup.github.io/ ）是：

* **任务1** 查询产品排名 ：给定用户指定的查询和匹配的产品列表，此任务的目标是对产品进行排名，使相关的产品排名高于不相关的产品。
* **任务2** 多类产品分类 ：给定一个查询和为此查询检索到的产品结果列表，此任务的目标是将每个产品分类为与查询完全匹配、替代、互补或不相关。
* **任务3** 产品替代品识别 ：此任务将衡量系统识别给定查询结果列表中的替代产品的能力。


## 序列标注与基于编辑的方法
### QuAC : Question Answering in Context
#### 方法
QuAC 是一个面向信息检索式对话（information-seeking dialog）的大规模数据集，采用 student–teacher 的收集范式：student 在只看到章节标题（和文章开头）的情况下提出连续问题，teacher 在全文章节中选取连续的短文本片段作为答案，并给出对话动作（如是否继续、是否为 Yes/No/No answer 等）。数据收集强调上下文依赖性、开放性问题与不可答问题，从而使得后续建模必须显式利用对话历史与段落结构。
#### 实验
作者提供了针对 QuAC 的强基线（在 SQuAD 上表现良好的 BiDAF++ 的扩展版），并把上下文信息以不同长度（k-turn）输入模型来测试上下文增益。实验用词级 F1、HEQ（human equivalence）等指标评估，结果表明：引入历史上下文能明显提升性能，但最好的模型仍落后于人类约 20 F1，说明该任务存在明显的研究空间。

### FANDA: A Novel Approach to Perform Follow-up Query Analysis
#### 方法
FANDA 针对数据库问答中的紧接式 follow-up 查询提出结构化的两层分析：先把自然语言中与分析相关的词（列、数值、聚合、比较等）匿名化为符号，再按预定义的组合规则把符号合成为“segment”（类 SQL 子句片段）。将 segment 序列映射为 IOB 风格的 tag 序列，并用双向 LSTM+CRF 做 ranking，通过弱监督的 max-margin 学习选出最合理的 segment 序列；同时把 intent（Refine / Append）视为特殊 segment 处理，最后根据冲突/替换/追加规则生成融合后的完整查询。
#### 实验
作者构建了 FollowUp 数据集（1000 个三元组，120 张表），以 Symbol Accuracy、BLEU 与将生成查询转为 SQL 的 Execution Accuracy 评估。与多种基线（SEQ2SEQ、CopyNet、拼接/端到端核心指代方法）比较，FANDA 在 symbol 准确率与执行准确率上显著领先，消融显示匿名化和 ranking 模块对性能贡献较大；借助少量人工标注做预训练可进一步收敛并提高效果。

### Improving Multi-turn Dialogue Modelling with Utterance ReWriter
#### 方法
该工作把不完整或省略的多轮对话话语重写为完整句子的任务形式化，提出基于 Transformer 的 encoder–decoder 架构并引入 pointer/copy 机制与门控（如 λ-gating）来平衡生成与复制，通过对话上下文编码帮助恢复省略与指代。训练使用人工重写对作为监督，关注生成的保留/替换策略以提高下游理解能力。
#### 实验
作者基于自采集的数据（约 40k 标注重写对）在 BLEU/ROUGE/Exact-Match 等指标上评估重写质量，并在若干下游任务（如意图识别、检索/回复质量）上进行 A/B 在线测试：结果显示重写模型在标准自动度量上优于 seq2seq 基线，并能在线上服务中提升若干业务指标（例如意图识别准确率或对话成功率）。

### RA ST: Domain-Robust Dialogue Rewriting as Sequence Tagging
#### 方法
RA ST 将对话重写视作序列标注问题——通过预测对原始话语的插入/删除/替换等编辑标签来构建重写，从而避免大规模生成搜索空间。模型通常以 BERT 类编码器为主干，配合标注头与可选的解码器/拷贝机制；作者还探索把 BLEU 或基于 GPT-2 的流畅性度量作为强化学习奖励注入训练，提升生成的自然性与流畅度。
#### 实验
在 REWRITE、RESTORATION 等多个数据集上做跨域鲁棒性评测，序列标注方法相比纯生成模型在覆盖率和稳定性上更优；注入 RL 奖励能在流畅性（perplexity/GPT-2 评分）和 BLEU 等指标上带来额外提升，且在 domain-transfer 评估中表现更稳健。

### CREAD: Combined Resolution of Ellipses and Anaphora in Dialogues
#### 方法
CREAD 提出联合学习框架，把省略 (ellipsis) 与共指 (anaphora/coreference) 的解析与重写任务耦合：管道通常包括 mention detection、reference resolution（二元或多元判定）、是否需要 rewrite 的二分类，以及最终的重写生成（例如用 GPT-2 微调做条件生成）。通过共享表征与联合损失，模型能利用核心指代信息指导重写决策。
#### 实验
作者在扩充的 MuDoCo 等对话理解语料上进行评测，结果显示联合训练相比独立训练在 rewrite 质量与 coref 准确率上都有提升，说明把解析与重写放在同一模型内互相补偿能改善上下文理解与重写准确性。

### EO-IUR: Incomplete Utterance Rewriting with Editing Operation Guidance and Utterance Augmentation (EMNLP 2024)
#### 方法
EO-IUR 提出以编辑操作为引导的多任务框架：在 token 级别预测编辑操作标签（如保留/插入/替换/删除等），并构造 heterogeneous token-level 图（将说话人、话轮、伪共指等节点与多种边连接），同时引入两类数据增强策略（基于编辑操作的增强与利用 LLM 生成的历史增强）以扩大训练覆盖度。训练流程包含 supervised warm-up 与后续的强化学习微调以优化端到端任务目标。
#### 实验
在 REWRITE、RES200K、TASK 等公开基准上，EO-IUR 超越此前 SOTA，消融实验表明编辑操作监督与两类增强对性能贡献明显；在细粒度指标（如编辑操作 F1、最终重写的 BLEU/ROUGE/EM）上均有实证提升。

### Hierarchical Context Tagging for Utterance Rewriting (HCT)
#### 方法
HCT 提出层次化的 slot/rule + 多跨度标注器设计：先用基于 LCS 的对齐与规则聚类自动抽取结构化规则，再用 multi-span tagger（MST）进行候选 span 识别，并通过半自回归/注意力机制预测最终插入/替换内容。该方法在保持搜索空间小的同时提升覆盖率，兼顾工程可部署性与准确度。
#### 实验
在 CANARD、MuDoCo、REWRITE 等基准上进行评测，HCT 在覆盖率（更多正确片段被识别）与最终重写质量上有显著改善；作者还报告了规则抽取与聚类对少样本场景的帮助作用。

### CANARD: Can You Unpack That? Learning to Rewrite Questions-in-Context
#### 方法
CANARD 是一个数据集与基线分析工作：通过对 QuAC 的对话问题进行 crowdsourcing，将上下文相关的问题重写为独立可答的问题（standalone question），并提供详细的标注规范与质量控制手段。作为数据贡献，作者还对常见的指代/省略类型进行归类，便于后续方法开发。
#### 实验
基于 CANARD 的重写任务，作者评估了若干基线（包括 Seq2Seq 与 BLEU 评分），报告数据集规模、人工上限与基线性能，并做错误分析（代词、指代、信息丢失等为主要错误来源），指出纯生成模型在捕捉上下文省略与复杂共指时仍存在明显短板。
## 生成式重写与大语言模型与强化学习

### RL-based Query Rewriting with Distilled LLM for online E-Commerce Systems
#### 方法
本文提出了一种混合流水线，将离线知识蒸馏与在线强化学习结合，用于在电商搜索中实现高效且可自适应的查询重写。作者首先用大语言模型（LLM）生成高质量的重写示例并对其进行人工或自动筛选，然后通过知识蒸馏训练一个轻量级的学生模型以满足在线延迟与成本约束。在此基础上，作者设计了基于实时反馈的在线强化学习阶段，通过将 LLM 用作可扩展的“模拟人类反馈”来得到奖励信号，从而避免大规模人工标注的昂贵代价。整个方法旨在在保证重写质量的同时，提升系统对新信息的适应能力和在线运行效率。
#### 实验
作者在 Amazon ESCI 数据集上进行了离线与在线模拟实验。离线评估对比了蒸馏前后的生成质量、重写多样性以及检索/召回性能，结果表明蒸馏后的学生模型在延迟显著降低的同时仍保留了较高的重写质量；采用 LLM 作为模拟反馈的强化学习步骤进一步提升了重写的相关性和多样性。实验报告了与基线（传统判别式模型与直接使用 LLM 的生成方法）相比的定量提升，并通过消融分析验证了蒸馏与 RL 两个阶段的独立贡献。

### MAAQR: An LLM-based Multi-Agent Framework for Adaptive Query Rewriting in Alipay Search
#### 方法
MAAQR 提出了一套面向电商搜索的多智能体重写框架，包含知识增强微调与多智能体协同重写两大核心模块。其先对 LLM 进行知识增强的监督微调，利用行业/小程序关键词等领域知识以及多任务（如关键词预测与查询重写）构造训练信号；随后采用四类专门化 agent（文本相关性侧重的重写 agent、意图侧重的重写 agent、检索反馈的适配 agent 与决策 agent）协同产生并筛选候选重写，决策 agent 综合用户行为与业务指标选择最终输出。该框架注重将检索端的反馈（检索到的商品关键词等）融入重写过程以提升适配性。
#### 实验
作者在真实的支付宝小程序搜索流量与多种离线集上进行了评估。离线对比包括工业判别式重写模型和基于 GPT-4 的方法，采用检索召回量与重写相关性的多项指标评估，结果显示 MAAQR 在召回数量与质量上均优于基线。更重要的是，MAAQR 在真实线上 A/B 测试中取得显著业务提升：降低零命中率、提高点击率与交易额，同时仅带来极小的延迟上升。消融实验表明关键词预测任务与检索反馈机制对性能贡献明显。

### Complicated Semantic Alignment for Long-Tail Query Rewriting in Taobao Search Based on Large Language Model
#### 方法
该工作针对电商场景中长尾、语义复杂的查询提出了 CSA-QR 框架，用以缓解用户表达与商家商品描述之间的语义差异。CSA-QR 包含三阶段流程：首先用通用 LLM 生成重写候选并通过人工标注与检索增强的生成（RAG）来构建高质量的监督微调（SFT）数据；然后将反馈解耦为“用户语义一致性”与“商家表达一致性”两维，构建多维对齐数据集；最后基于二元反馈（将优/劣重写视作正负样本）训练奖励模型，并用 PPO 等策略优化方法对模型进行对齐训练。作者用二元反馈替代成对评分，降低了配对冲突与样本不平衡问题。
#### 实验
在离线实验中，作者展示了 CSA-QR 在改善检索召回与商品检索率方面的效果提升，并通过一系列消融实验验证了多维反馈与二元奖励建模的有效性。在线 A/B 测试表明该方法在淘宝真实流量上显著提升了点击率、转化率和交易额等关键业务指标，且在部署上采用离线批处理结合在线推理的混合策略，通过模型蒸馏和量化来满足实时性要求。


## 数据集对比
以下是Apple开源的开放域问答数据集，给出文章中的related work章节，该章节包含了较全面的问答数据集
### Open-Domain Question Answering Goes Conversational via Question Rewriting

QReCC 在三个公开数据集的基础上构建，并进一步将其扩展到开放域对话式问答（conversational QA）场景：QuAC（Question Answering in Context，Choi et al., 2018）、TREC Conversational Assistant Track（CAsT，Dalton et al., 2019）和 Natural Questions（NQ，Kwiatkowski et al., 2019）。QReCC 是首个支持问题重写（QR）、段落检索（passage retrieval）和阅读理解（reading comprehension）任务的大规模数据集（数据集对比见表1）。

**开放域问答（Open-domain QA）。** 近年来，阅读理解（RC）方法被扩展以加入检索子任务（Chen et al., 2017; Yang et al., 2019; Lee et al., 2019）。这一任务也被称为大规模机器阅读（machine reading at scale，Chen et al., 2017）或端到端问答（end-to-end QA，Yang et al., 2019）。在这种设置中，阅读理解组件之前有一个文档检索组件。从给定的文档集合中检索文档后，提取答案跨度。端到端开放域问答的标准流程是：(1) 使用高效过滤方法（通常基于词袋表示的 BM25）将候选段落缩减到最相关的 top-k 个；(2) 使用更精细的方法（如基于向量表示的 BERT）对 top-k 段落进行重排序（Yang et al., 2019）。

**对话式问答（Conversational QA）。** 与端到端问答独立发展的是，阅读理解任务被扩展到对话式场景，其中答案提取不仅依赖于当前问题，还依赖于之前的对话轮次（Choi et al., 2018; Reddy et al., 2019）。将信息检索（IR）任务扩展到对话式场景的首次尝试是最近的 TREC CAsT 2019 任务（Dalton et al., 2019）。该任务要求根据对话历史中的输入问题，对段落集合中的段落按相关性排序。CAsT 2019 的段落集合规模为 3840 万个段落，需要高效的 IR 方法。由于高效检索方法基于词袋表示，无法端到端训练以利用对话上下文的潜在表示，因此需要另一种方式处理对话上下文。解决这一计算瓶颈的方案是问题重写（QR）模型，它在问答前作为预处理步骤，从对话上下文中采样标记。

**问题重写（Question Rewriting）。** CANARD（Elgohary et al., 2019）为 QuAC 数据集中的对话式问题提供了重写版本。QR 有效地修改所有后续问题，使其在脱离对话上下文的情况下也能被正确理解。这一扩展在允许检索模型融入对话上下文方面尤其有用（Voskarides et al., 2020; Vakulenko et al., 2020; Lin et al., 2020）。

最近，Qu et al. 引入了 OR-QuAC 数据集，该数据集通过自动方式从 QuAC 和 CANARD 构建而成。OR-QuAC 使用了 QuAC 和 CANARD 提供的相同重写和答案。与 OR-QuAC 不同，QReCC 中的答案不局限于单一维基百科页面，答案可能分布在多个网页上。QReCC 的段落集合也更大、更多样：OR-QuAC 使用 1100 万个维基百科段落，而 QReCC 使用 5400 万个来自 CommonCrawl 的段落。OR-QuAC 的答案是单个跨度，而 QReCC 的答案由人工标注者生成，他们被要求模仿自然对话式答案，可能包含同一网页不同部分的多个跨度。

TREC CAsT 2019 为检索式对话问答铺平了道路，但存在几个重要局限：(1) 缺乏训练数据；(2) 没有答案跨度。首先，CAsT 数据集仅包含 80 个对话，规模远不足以训练机器学习模型。这也是 CANARD 尽管是为阅读理解任务收集的，却在检索方法开发中发挥重要作用的原因。其次，TREC CAsT 2019 的任务是对话式段落检索而非抽取式问答，因为预期输出是排序后的段落而非文本跨度。我们设计 QReCC 的目的正是为了克服这两个局限。

QReCC 数据集的规模与其他大规模对话式问答数据集相当（见表1）。与我们工作最相关的是 Ren et al. 的同期工作，他们通过众包答案跨度扩展了 TREC CAsT 数据集。由于该数据集规模不足以训练机器学习模型，仅适用于评估，作者改为在非对话式问答数据集 MS MARCO 上训练模型（Bajaj et al., 2016）。他们的评估结果显示，由于缺乏对话式训练数据，性能显著下降。TREC CAsT 将在未来继续进行，而 QReCC 数据集为训练和评估新型对话式问答方法提供了宝贵的基准。

**表1：** QReCC 扩展到开放域对话式问答的数据集（QuAC、CAsT 和 NQ），以及与 QReCC 互补的数据集（CANARD 和 SaaC）。RC - 阅读理解，PR - 段落检索，QR - 问题重写。

| 数据集                  | #对话数   | #问题数 | 任务              | 来源证明    |
|-------------------------|-----------|---------|-------------------|-------------|
| QuAC (Choi et al., 2018) | 13.6K    | 98K    | RC               | -          |
| NQ (Kwiatkowski et al., 2019) | 0       | 307K   | RC               | -          |
| CAST (Dalton et al., 2019) | 80      | 748    | PR               | -          |
| CANARD (Elgohary et al., 2019) | 5.6K   | 41K    | QR               | QuAC       |
| OR-QuAC (Qu et al., 2020) | 5.6K    | 41K    | PR+RC            | QuAC+CANARD|
| SaaC (Ren et al., 2020)  | 80       | 748    | QR+PR+RC         | CAST       |
| QReCC (本工作)           | 13.7K    | 81K    | QR+PR+RC         | QuAC+NQ+CAST|
