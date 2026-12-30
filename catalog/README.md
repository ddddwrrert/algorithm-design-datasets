# 算法自动设计领域数据集

整理日期：2026-12-30。共 92 项，已下载 88 项，部分下载 4 项，合计约 33.5 GB。

每个条目目录下：`repo/` 为 GitHub 仓库快照，`hf_data/` 为 Hugging Face 数据，`release/`、`zenodo/` 为附加数据包。
完整字段（来源、论文、使用该数据的工作、备注）和文献调研见 `数据集清单.xlsx`。

CO-Bench、FrontierCO、FrontierOR、ALE-Bench 在 `../datasets`；TSPLIB、CVRPLIB、MIPLIB 等经典实例库在 `../benchmark_datasets`。

部分数据集为非商用许可或未声明许可，商用前请核对各仓库的 LICENSE。

## 01_LLM算法与启发式设计基准

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [HeuriGym](https://github.com/cornell-zhang/heurigym) | 已下载 | 1325.1 | 评测LLM为组合优化问题编写启发式算法的智能体基准，含9个来自计算机系统、物流、生物等领域的问题和218个实例，以QYI综合衡量通过率与解质量。 | 实例数据在 hf_data/ |
| [Agentic-AAD (AAD-Finaltest)](https://github.com/Antoniano1963/Agentic-AAD) | 已下载 | 422.6 | 评估编码智能体自动算法设计能力的基准，含PFSP、超大规模TSP及ROADEF 2018/2020/2022五个领域，共173个开发实例和336个留出实例，附任务文档、检查器、提示词、人类参考求解器和智能体产出的求解器。 | 仓库内已含数据划分（部分为 .7z），未重复下载 HF 镜像 Antoniano1963G/AAD-Finaltest。单实例评测时限最长 3600 秒 |
| [LLM4AD task suite](https://github.com/Optima-CityU/LLM4AD) | 已下载 | 59.1 | LLM4AD平台内置的算法设计任务集，覆盖约20个优化任务（TSP、CVRP、VRPTW、装箱、JSSP、QAP、集合覆盖等）、6个控制任务和6个科学发现任务，每个任务含评估器、实例生成器和代码模板。 | 优化实例多由 get_instance.py 生成；llm4ad/task/optimization/co_bench 封装的是 CO-Bench |
| [BLADE (iohblade)](https://github.com/XAI-liacs/BLADE) | 已下载 | 29.2 | LLM驱动自动算法设计的标准化基准套件，覆盖BBOB、MA-BBOB、SBOX-COST等连续黑盒优化，并扩展到AlphaEvolve数学问题、组合优化、物流、AutoML、光子学等；内置LLaMEA、EoH、ReEvo、MCTS-AHD、ShinkaEvolve等方法，默认套件含28个问题并有排行榜。 | 未下载 Zenodo 上约 3.7GB 的排行榜原始运行记录 |
| [DecompGym](https://github.com/SIKAI-C/DecompGym) | 已下载 | 11.0 | 评测编码智能体按指定方法（Benders分解或列生成）编写分解求解器，含9类问题81个实例，检查限时执行、可行性、方法审计及目标值。 | 需要 Gurobi。HF 上的实验记录未下载 |
| [AutoLR](https://github.com/syj5268/AutoLR) | 已下载 | 14.6 | 评测LLM智能体为MILP设计拉格朗日松弛并生成原始可行解恢复与改进启发式的实验平台，含20个MILP基准。 | 需要 Julia、Gurobi 和 C++17 编译器 |
| [LACE](https://github.com/PJ-NTU/LACE) | 已下载 | 469.2 | LACE互补启发式进化框架附带的评测集，含36个CO-Bench经典问题和4个新的港口物流问题，共7109个测试实例。 | 36 个问题与 CO-Bench 重合；新增的是 port_scheduling_problem 和三个 tugboat 目录 |
| [AgentEOS-Bench](https://github.com/YYan99/AgentEOS-Bench) | 已下载 | 99.0 | 多星对地观测调度基准，支持函数级生成和从零开发完整求解器两种模式，评测器返回目标值、约束违反和运行时间。 | 仓库含 30 个开发实例，90 个未见测试实例未公开 |
| [RoutBench](https://github.com/Ahalikai/ARS-Routbench) | 已下载 | 38.6 | 由24个属性组合而成的1000个车辆路径问题变体基准，含简单和复杂各500个，提供自然语言问题描述、25/50/100节点实例数据和约束验证。 | 仅有数据文件，无评测代码；实例派生自 Solomon C103 |
| [DRoC](https://github.com/Summer142857/DRoC) | 已下载 | 44.5 | DRoC发布的48种复杂车辆路径问题评测集，用于评估LLM生成调用OR-Tools或Gurobi的求解程序。 | 与 DRoC 代码耦合 |
| [AFL VRP suite](https://github.com/ZHANG-NI/AFL) | 已下载 | 322.8 | AFL框架使用的60种复杂车辆路径问题实例，要求智能体从原始实例自动生成不依赖外部求解器的求解代码。 | 方法仓库，非独立基准 |
| [dasbench (Distribution-Aware Algorithm Design)](https://github.com/DLFundamentals/distribution-aware-algorithm-design) | 已下载 | 2.2 | 面向分布感知算法设计的生成式基准，7类组合优化问题共21个结构化分布族，提供生成器、评估器和PACE竞赛接口。 | 实例未提交到仓库，需按仓库命令重新生成 |
| [k-server-bench](https://github.com/kibrq/k-server-bench) | 已下载 | 518.5 | 面向k-server猜想势函数自动发现的基准，提供任务目标、提示、评估器和预计算的实例度量数据。 | 领域较窄；metrics/ 为 Git LFS 文件 |
| [BBOWP-Bench](https://github.com/shiralab/bbowp-bench) | 已下载 | 161.5 | 黑盒优化应用题基准，每个实例含自然语言描述、可执行评估环境和人工参考建模，用于评估LLM的搜索空间设计与优化算法选择。 | NeurIPS 2026 Evaluations & Datasets Track |
| [PitBench](https://github.com/Tarseus/PitBench) | 已下载 | 28.3 | 仓库级组合优化求解器改进基准，要求编码智能体修改PyVRP、HiGHS、SCIP、OR-Tools等成熟求解器源码，并在未见实例上验证性能提升。 | 未找到对应论文，关注度很低 |
| [OPT-BENCH](https://github.com/OliverLeeXZ/OPT-BENCH) | 已下载 | 411.1 | 评测LLM智能体在大规模搜索空间中依据反馈迭代改进解的能力，含20个机器学习任务和10个NP难问题。 | 与运筹建模的 OptiBench 不同 |

## 02_开放式算法工程与算法发现

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [FrontierCS](https://github.com/FrontierCS/Frontier-CS) | 已下载 | 2217.6 | 开放式计算机科学问题基准。论文版含156题（107道算法题，覆盖优化、构造、交互三类；49道研究题），按连续分数评分，每题附专家参考解和自动评测器。 | 仓库已扩充到论文版 156 题之外；未重复下载 HF 镜像 |
| [FrontierCS 2](https://github.com/FrontierCS/FrontierCS-2) | 已下载 | 3774.0 | 48个仓库级计算机科学研究任务，覆盖13个领域。每个任务删去一篇论文代码中的核心贡献，要求智能体重新实现并在隐藏负载上超过原作者实现。 | 需要 Linux 和专用容器环境，部分任务需 GPU；另有 100 多个任务未公开 |
| [FrontierSmith](https://github.com/FrontierCS/FrontierSmith) | 已下载 | 1149.6 | 从封闭式竞赛题自动变异生成的200道开放式计分编程题，附测试输入、checker和评测配置，格式与FrontierCS兼容。 | 定位为训练数据，生成流程未公开 |
| [TCSExam (solver engineering & construction tracks)](https://github.com/MoonshotAI/TCSExam) | 已下载 | 108.5 | 理论计算机科学研究基准，共100题。其中30道求解器工程题取自PACE、ROADEF、DIMACS、MaxSAT、QBF、SyGuS、ITC、AHC等竞赛，另有20道数学构造题。 | 最相关的是 tasks/solver 与 tasks/construction；竞赛实例和评测环境由 `tcsexam build` 通过 Docker 从外部获取。带有要求排除出训练语料的 canary 标记 |
| [Frontier-Eng](https://github.com/Einsia/Frontier-Engineering) | 已下载 | 52.1 | 47个真实工程生成式优化任务，覆盖计算与量子、运筹决策、机器人控制、光学通信和工程设计，由仿真器或验证器给出连续奖励并施加可行性约束。 | 部分任务需要额外工具、外部数据或 GPU |
| [ADRS 与 AlphaEvolve 数学任务集（SkyDiscover）](https://github.com/skydiscover-ai/skydiscover) | 已下载 | 303.9 | AI驱动系统研究（ADRS）的系统优化任务集，包括Cloudcast多云传输、EPLB专家负载均衡、LLM-SQL、PRISM和事务调度，每个任务带评估器、初始程序和配置；同仓库还收录14个数学优化任务。 | ADRS-Bench 无独立仓库，SkyDiscover 是事实来源；ADRS 任务依赖的外部数据在 hf_data/。部分任务已被报告接近饱和 |
| [CORAL 任务封装集](https://github.com/Human-Agent-Society/CORAL) | 已下载 | 103.9 | CORAL 多智能体演化框架，examples/ 下封装了 ADRS、数学构造、FrontierCS、FrontierSmith、Frontier-Eng 等任务。 | 与 SkyDiscover 等条目有重合 |
| [AlphaEvolve repository of problems](https://github.com/google-deepmind/alphaevolve_repository_of_problems) | 已下载 | 25.9 | AlphaEvolve大规模数学探索论文的问题库，含67个数学构造问题的描述；多数问题附带Colab笔记本，内含提示词、验证代码、初始程序和最终演化程序。 | 验证代码在 notebook 中，并非每个问题都有 |
| [The Endless Exam](https://github.com/ricolalemon/endless-exam) | 已下载 | 38.6 | 14个参数化数学构造问题族，自动验证并相对已发表前沿给出不封顶的连续质量分，可通过增大规模持续提高难度。 |  |
| [HorizonMath](https://github.com/ewang26/HorizonMath) | 已下载 | 1.8 | 含113个（扩展版131个）以未解问题为主的数学基准，覆盖8个领域，配有自动验证器，用于衡量数学发现能力。 | 只有构造与优化类问题属于连续评分 |
| [SimpleTES tasks](https://github.com/wq-will/SimpleTES) | 已下载 | 85.0 | SimpleTES的跨领域发现任务集（论文28题），包括量子编译、深空轨道设计、Lasso路径求解、ZAPBench、GPU核函数、缩放律发现和数学构造。 | AGPL-3.0；多个任务需要 GPU 或运行时另行下载领域数据 |
| [TTT-Discover tasks](https://github.com/test-time-training/discover) | 已下载 | 4.4 | TTT-Discover使用的发现任务环境，包括数学构造、GPUMode核函数、AtCoder AHC039/058和单细胞去噪。 | AHC 与核函数任务需要额外配置或 GPU |
| [AutoLab](https://github.com/autolabhq/autolab) | 已下载 | 7.5 | 36个长时程闭环优化任务，分为系统优化、谜题挑战、模型开发和CUDA核函数四类，从可行但次优的基线出发在时限内改进。 | 基于 Harbor/Docker；模型开发与 CUDA 任务需要 GPU |
| [EdgeBench](https://github.com/ByteDance-Seed/EdgeBench) | 已下载 | 2089.5 | 134个超长时程真实任务（公开51个），含组合优化类（全集19题），如广告位排布、二维排样、排列优化等，每题可持续运行12小时以上。 | 仅部分任务属于组合优化；运行成本高。6 个任务的大文件在 release/，使用时将 SFORGE_BLOB_URL 指向该目录 |
| [RSI-Exam 1.0](https://github.com/aiming-lab/RSI-Exam) | 部分下载 | 1083.1 | 80个可执行研究任务（公开35个），覆盖六个领域，其中包括“优化与搜索”。智能体改进已有方法，最终在隐藏输入上评分。 | 任务数据在 hf_data/；单任务最长 12 小时；略去两个与算法设计无关的大任务（speaker_diarization、clevr_cogent_grpo_qwen2vl，共约 10GB） |
| [AlgoTune](https://github.com/oripress/AlgoTune) | 已下载 | 75.3 | 154个数学、物理和计算机科学常用数值函数的加速任务，要求输出一致且比参考实现更快。 | 实例需用仓库脚本在本地生成（在线模式从 HF 流式读取） |
| [AlgoEng](https://github.com/GalenChen320/algoeng) | 部分下载 | 3.1 | 取自ALENEX、SEA、ESA工程方向论文的51个算法实现加速任务，允许调优、换语言或替换算法。 | 2026 年 12 月下旬发布，非常新；仅下载了任务清单等元数据，51 个任务压缩包（约 16.5GB）未下载 |
| [EvolveBench](https://github.com/richardcsuwandi/evolvebench) | 已下载 | 6.5 | 在真实开源仓库（CPython、pandas、SymPy、NetworkX 等）上评测 AI 驱动的算法发现与代码优化，每个任务含可编辑程序、正确性检查和性能评测。 | 未找到对应论文，关注度低 |
| [DiscoGen](https://github.com/AlexGoldie/discogen) | 已下载 | 3.1 | 面向机器学习算法自动发现的模块化基准，可程序化生成任务，覆盖贝叶斯优化、强化学习等多个领域。 | 偏机器学习算法发现 |
| [Anthropic performance take-home (kernel builder)](https://github.com/anthropics/original_performance_takehome) | 已下载 | 0.1 | 在模拟VLIW SIMD机器上优化树遍历核函数的周期数，是多智能体发现工作常用的单任务压力测试。 | 单任务 |
| [Google Hash Code Archive](https://github.com/pierreavn/google-hashcode-archive) | 已下载 | 112.1 | 2014-2022年Google Hash Code历届题目存档，包含题面PDF、输入文件和排行榜。 | 社区存档，无官方评分器；附带的 HashCodeArchiveJudges 只覆盖部分题目 |

## 03_端到端运筹智能体基准

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [ORAgentBench](https://github.com/ORAgentBench/ORAgentBench) | 已下载 | 18.5 | 端到端运筹智能体基准，107个人工审核任务，每个任务为含业务描述、多文件数据和提交格式的隔离环境，由隐藏校验器评估可行性与目标质量。 | Harbor 格式任务 |
| [OR-License](https://github.com/NineAbyss/OR-License) | 已下载 | 3424.6 | 来自真实付费运筹项目的端到端基准，含10个工业场景的31个任务，保留原始需求、数据和交付格式，并提供客户模拟器ORSim。 | HF 上的大数据文件已按官方脚本的位置放入 repo/ |
| [FDE-Bench](https://github.com/baidubce/FM-Agent) | 已下载 | 2841.8 | 评测智能体从不完整的真实业务需求出发完成需求澄清与端到端交付，含29个组合优化案例和20个机器学习案例。 | 基准在 FDE-Bench/ 子目录；数据在 GitHub Release。原始客户记录未公开 |
| [OR-Space](https://github.com/0xzhouchenyu/OR-Space) | 已下载 | 9.0 | 面向工业优化智能体的全生命周期工作区基准，100个问题拓扑，各含建模（Build）、修订（Revise）和解释（Explain）三种任务。 | CC BY-NC 4.0（非商用）；使用 Gurobi。仓库自带数据 |
| [Opti-Agent-Bench](https://github.com/xeenjay/Opti-Agent-Bench) | 已下载 | 2.0 | 评测从业务理解、形式化建模、代码实现到报告生成的完整优化研发流程，覆盖整数规划、鲁棒优化、随机规划和非凸优化。 | 规模较小：11 个公开任务 + 1 个留出任务 |
| [ORPick](https://github.com/XianqiCAO/ORPick) | 已下载 | 79.8 | 评测LLM智能体在共享时间预算内实时控制35种参数化求解方案，含13类工业运筹问题的120个评测任务和136个训练任务。 | 智能体调度已有求解器；未找到论文链接 |
| [NLCO](https://github.com/jing12e/nlco) | 已下载 | 416.7 | 自然语言组合优化基准，覆盖43类问题，要求模型不写代码、不调用求解器直接输出离散解，评估可行性、最优性和推理效率。 | 要求模型直接输出解，不写代码 |
| [NP-Bench (Forge / NP-Engine)](https://github.com/OliverLeeXZ/NP-Engine) | 已下载 | 31.4 | 面向LLM的NP难优化训练与评测套件，10类任务、1000个评测实例，衡量成功率与解质量比。 | 只下载仓库内评测集，未下载 HF 训练数据 |
| [InventoryBench](https://github.com/TianyiPeng/InventoryBench) | 已下载 | 14.3 | 多周期库存控制基准，含720个合成实例和600个真实需求实例，考察需求漂移、季节性和不确定提前期下的决策。 | 已略去约 1.5GB 的 empirical_results/ |

## 04_方法论文附带评测数据

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [FunSearch](https://github.com/google-deepmind/funsearch) | 已下载 | 19.7 | FunSearch官方仓库，提供在线装箱评估套件及cap set、可容许集等问题上发现的程序与构造结果。 | 主要是包含已发现程序的 notebook |
| [EoH examples](https://github.com/FeiLiu36/EoH) | 已下载 | 118.9 | EoH官方示例集，含原论文的在线装箱、TSP-GLS、FSSP-GLS训练/测试数据，并扩展到30余个演化算子与启发式设计任务。 |  |
| [ReEvo tasks](https://github.com/ai4co/reevo) | 已下载 | 36.4 | ReEvo的超启发式任务集，含TSP、CVRP、OP、MKP、BPP、去耦电容布局等，支持构造式、ACO、GLS、GA和神经求解器框架及黑盒设定。 | 多数数据由 gen_inst.py 现场生成 |
| [MCTS-AHD tasks](https://github.com/zz1358m/MCTS-AHD-master) | 已下载 | 111.6 | MCTS-AHD的评测任务与预生成数据，覆盖TSP、背包、CVRP、MKP、在线/离线装箱、可容许集和贝叶斯优化采集函数，是后续AHD工作最常用的数据来源之一。 |  |
| [EoH-S datasets](https://github.com/FeiLiu36/EoH-S) | 已下载 | 51.5 | EoH-S用于启发式集合演化的异构实例集，覆盖不同规模和分布的在线装箱、TSP和CVRP。 | 评估器在 code/llm4ad/task/ |
| [MTHS 多任务启发式数据](https://github.com/FeiLiu36/MTHS) | 已下载 | 92.5 | 跨任务自动启发式设计论文（ICML 2026）附带的 TSP、CVRP、FSSP、装箱评测代码、生成的启发式程序及部分实例数据。 |  |
| [HeurAgenix dataset](https://github.com/microsoft/HeurAgenix) | 已下载 | 27.6 | HeurAgenix整理的TSP、CVRP、JSSP、MaxCut、MKP数据划分，另含动态生产订单调度（DPOSP）生成器；问题环境与评估代码在仓库中。 | 数据多为经典实例库的重新划分 |
| [OR-Agent benchmark](https://github.com/qiliuchn/OR-Agent) | 已下载 | 165.0 | OR-Agent整理的12个ReEvo风格运筹任务（含预生成数据、描述和评估器）及协同驾驶仿真任务。 | 已略去实验输出 research_results/ 与 outputs/ |
| [PathWise tasks](https://github.com/oguzhangungordu/PathWise) | 已下载 | 28.1 | PathWise的预生成评测数据，覆盖TSP、背包、CVRP、MKP、OP及在线/离线装箱。 |  |
| [HiFo-Prompt tasks](https://github.com/Challenger-XJTU/HiFo-Prompt) | 已下载 | 240.4 | HiFo-Prompt的评测数据，包括TSP构造与GLS、在线装箱、FSSP-GLS和贝叶斯优化采集函数。 |  |
| [Ballad tasks](https://github.com/idea-iitd/Ballad) | 已下载 | 33.3 | Ballad的五个任务及数据划分：TSP、CVRP、在线/离线装箱和图编辑距离（GED）。 | 四个任务为常见 AHD 问题，图编辑距离是新增任务 |
| [RefineEvo 任务](https://github.com/samwu-learn/RefineEvo) | 已下载 | 0.6 | RefineEvo（ICML 2026）的启发式演化任务与提示词，覆盖 TSP、背包、装箱、CVRP、VRPTW、MKP。 |  |
| [DGA2D 任务框架](https://github.com/BeihangAILab/DGA2D) | 部分下载 | 2.7 | DGA2D 覆盖 12 类组合优化问题的算法设计框架，附任务配置、提示词和数据说明。 | 仓库不含实例，需按 repo/DATASETS.md 从原始发布方获取 |
| [MoH datasets](https://github.com/yiding-s/MoH) | 部分下载 | 0.6 | MoH元优化启发式生成所用的多规模任务数据，仓库含TSP、CVRP、装箱、FSSP、QAP等评估器。 | 数据集托管在 Google Drive，本机无法访问；仅下载了含评估器的仓库 |
| [OpenEvolve examples](https://github.com/algorithmicsuperintelligence/openevolve) | 已下载 | 9.2 | OpenEvolve自带的示例任务与评估器，包括13个AlphaEvolve数学问题、圆填充、信号处理、TSP等。 |  |
| [LLM4AD_Next applications](https://github.com/Optima-CityU/LLM4AD_Next) | 已下载 | 109.6 | LLM4AD_Next的示例应用，含11个AlphaEvolve数学优化案例（各带评估器和演化结果）以及TSP、CVRP、排序等任务。 |  |
| [CodeEvolve problems](https://github.com/inter-co/science-codeevolve) | 已下载 | 6.2 | CodeEvolve整理的AlphaEvolve数学问题和EoH三个任务（在线装箱、TSP-GLS、FSSP-GLS）。 | 与 EoH、OpenEvolve 有重合 |

## 05_优化建模与约束建模

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [MIPLIB-NL](https://github.com/optsuite/MIPLIB-NL) | 已下载 | 360.6 | 从MIPLIB 2017真实MILP逆向构建的工业规模优化建模基准，含223个模型与数据分离的实例及参考求解代码。 | CC BY-SA 4.0；参考脚本多用 Gurobi |
| [LLMMetaSolver 测试集（含 MIPLIB-NL-Fixed）](https://github.com/tokentideAI/LLMMetaSolver) | 已下载 | 388.0 | LLMMetaSolver 发布的修正版 MIPLIB-NL、常用建模测试集、EoH 风格算法设计评测实例及训练数据。 |  |
| [EfficientOpt](https://github.com/ZhongLIFR/EfficientOpt) | 已下载 | 1683.6 | 评估LLM生成的优化模型求解效率的基准，含561个经专家审核的任务，每个任务配有常规与专家两套参考实现。 | 基于 Gurobi；数值实例解压后约 7.5GB，保留为压缩包 |
| [OPT-Engine](https://github.com/Cardinal-Operations/OPTEngine) | 已下载 | 26.8 | 复杂度可控、可扩展的优化建模基准框架，覆盖从线性规划到混合整数规划的10类经典运筹问题。 |  |
| [ORLMBenchmark (SIRL cleaned)](https://github.com/Cardinal-Operations/SIRL) | 已下载 | 27.2 | SIRL团队整理并修正的优化建模测试集合，包含NL4Opt、MAMO、IndustryOR、OptMATH和OptiBench。 |  |
| [LLM4OR cleaned benchmarks](https://github.com/LLM4OR/LLM4OR) | 已下载 | 10.7 | LLM优化建模综述标注错误样本后发布的清洗集合，包含NL4Opt、NL4LP、Mamo、ComplexOR、IndustryOR和ReSocratic。 |  |
| [LLMOPT cleaned testsets](https://github.com/antgroup/LLMOPT) | 已下载 | 3.1 | LLMOPT发布的经纠错的统一格式测试集合，覆盖NL4Opt、NLP4LP、MAMO、IndustryOR、ComplexOR、OptiBench和OptMATH。 |  |
| [OptiMind 清洗集与 MILP-Evolve](https://github.com/microsoft/OptiGuide) | 已下载 | 49.5 | 微软 OptiMind 清洗后的 IndustryOR、MAMO Complex、OptMATH 测试集；同仓库还含 MILP-Evolve（用 LLM 演化生成 MILP 问题类）的代码与材料。 | MILP-Evolve 的完整实例集在 https://huggingface.co/datasets/microsoft/MILP-Evolve，未下载 |
| [LogiOR](https://github.com/ZJU-TSELab/ORThought) | 已下载 | 10.3 | ORThought发布的物流与供应链优化建模基准，含92个问题，附数学模型、Gurobi代码和最优解。 | 同目录还有重新标注的 ComplexOR、IndustryOR、NLP4LP |
| [BWOR](https://github.com/bwz96sco/or_llm_agent) | 已下载 | 6.2 | OR-LLM-Agent构建的教科书级运筹优化建模数据集，用于更一致地区分推理模型的建模能力。 |  |
| [DCP-Bench-Open](https://github.com/DCP-Bench/DCP-Bench-Open) | 已下载 | 186.1 | 由CP-Bench扩展的开放离散组合问题约束建模基准，每个问题含自然语言描述、数据实例和CPMpy参考模型。 | 评测器在 DCP-Rosetta |
| [CP-SynC](https://github.com/Yuliang795/LLMs-CP-CPSynC) | 已下载 | 2.2 | 100个来自CSPLib、PyCSP3和CPEval的约束规划问题，附模型、参数实例和参考解。 |  |

## 06_超启发式_算法选择与黑盒优化

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [HyFlex / CHeSC 2011](https://github.com/seage/hyflex) | 已下载 | 50.7 | 跨领域选择式超启发式的经典基准框架，源自CHeSC 2011竞赛，覆盖SAT、装箱、人员排班、流水车间、TSP和VRP，并收集了参赛超启发式实现。 | Java；seage/hyflex 为第三方整理版 |
| [HyFlex Extension (hyflext)](https://github.com/Steven-Adriaensen/hyflext) | 已下载 | 8.5 | HyFlex基准的扩展集，新增0-1背包、二次分配和最大割三个问题域，并附比较实验的性能数据。 |  |
| [ASlib](https://github.com/coseal/aslib_data) | 已下载 | 225.4 | 算法选择标准基准库，收录SAT、CSP、MIP、QBF、MaxSAT、TSP等领域的算法选择场景，含实例特征与算法运行性能。 |  |
| [AClib](https://bitbucket.org/mlindauer/aclib2) | 已下载 | 437.5 | 算法配置标准基准库，定义由目标算法、实例集和性能指标组成的配置场景，覆盖SAT、MIP、规划、TSP等领域。 | 取自作者的 Bitbucket aclib2 仓库；部分场景需另行下载代理模型 |
| [DACBench](https://github.com/automl/DACBench) | 已下载 | 26.9 | 动态算法配置基准库，提供多个可复现的配置环境和实例集，用于评估在运行中动态调整算法参数的方法。 |  |
| [MetaBox / MetaBox-v2](https://github.com/MetaEvo/MetaBox) | 已下载 | 2187.2 | 元黑盒优化统一基准平台，v2含18类合成与真实任务、1900多个实例，覆盖单目标、多目标、多模态和多任务优化，并复现23个基线。 | HPO-B 与 UAV 数据在 hf_data/，放置位置见 repo/src/config.py |
| [COCO / BBOB](https://github.com/numbbo/coco-experiment) | 已下载 | 12.6 | 连续黑盒优化的标准基准平台，BBOB含24个无噪函数，另有含噪、大规模、双目标、约束和混合整数套件，官方数据档案保存历年算法结果。 | 下载的是基准代码 numbbo/coco-experiment，未下载约 5GB 的历史结果档案 |
| [MA-BBOB](https://github.com/Dvermetten/Many-Affine-BBOB) | 已下载 | 6.2 | 通过对BBOB函数做仿射组合与平移生成大量连续黑盒问题的生成器，配套1000个预定义实例，被GECCO竞赛和多项LLM算法设计工作采用。 | 生成器在 IOHexperimenter 中 |
| [IOHprofiler (IOHexperimenter / IOHdata)](https://github.com/IOHprofiler/IOHexperimenter) | 已下载 | 33.4 | 迭代优化启发式的基准与分析平台，提供PBO伪布尔、BBOB、MA-BBOB等套件；IOHdata保存12个参考算法在23个PBO问题上的结果。 | 未下载 IOHdata 参考结果 |
| [EoB (Evolution of Benchmark)](https://github.com/MetaEvo/EoB) | 已下载 | 3.7 | 由LLM进化生成的黑盒优化基准函数，以景观多样性和算法区分度为目标，提供EoB-BBOB、EoB-HPO、EoB-UAV三组函数。 |  |
| [LLaMEA-BO](https://github.com/Ewendawi/LLaMEA-BO) | 已下载 | 1.2 | 用LLM进化自动生成贝叶斯优化算法的方法及其实验材料，包含生成的算法、BBOB与Bayesmark评估代码和原始日志。 |  |
| [AutoOpt / AutoOptLib](https://github.com/auto4opt/AutoOptLib) | 已下载 | 8.9 | 自动设计元启发式算法的框架，以可执行图表示算法并搜索结构、算子组合与参数，附BBOB和PBO实验面板及结果。 | 以框架为主 |

## 07_演化搜索轨迹数据

| 名称 | 状态 | 大小(MB) | 简介 | 备注 |
|---|---|---|---|---|
| [Finch Collection (Evolution Fine-Tuning)](https://github.com/Open-Galapagos/evolution-fine-tuning) | 已下载 | 3699.0 | 跨领域优化任务上的进化搜索轨迹数据集。论文版为371个任务、15.6万条轨迹，来自FrontierCS、ALE-Bench、AlgoTune、LLM-SRBench等10个基准。 | 仓库提供多基准统一评测封装；轨迹数据在 HF |
| [EvoTrace](https://github.com/ZIB-IOL/EvoReplay) | 已下载 | 1687.5 | 进化式编码智能体的搜索轨迹数据集，覆盖4种进化框架和16个数学与算法设计任务，包含候选程序、谱系、提示、分数及编辑类型标注。 | 轨迹数据在 hf_data/，repo/ 是 EvoReplay 分析代码 |
| [LLM-OpBench](https://zenodo.org/records/23371456) | 已下载 | 79.7 | LLM驱动自动算法设计中提示变异/交叉算子的评测数据，包含在MA-BBOB上生成的全部算法、评估结果和进化轨迹。 |  |
| [Beyond the Hype bin packing data](https://zenodo.org/records/14162744) | 已下载 | 19.2 | 用于重新评估LLM进化装箱启发式的数据，包含多来源原始装箱实例、各启发式性能结果、调参日志和时间序列特征。 |  |
| [BehaveSim](https://github.com/RayZhhh/behavesim) | 已下载 | 8.3 | 带文本、结果、行为三类相似度标注的算法对数据集，用于评估算法相似度度量（ICLR 2026），附算法搜索任务。 |  |

## 文献中常用的数据集

基于本次调研的 97 篇文献粗略统计，样本偏向 2026 年。

| 数据集/任务族 | 篇数 |
|---|---|
| TSP 类（含 TSPLIB） | 27 |
| 装箱（BPP） | 26 |
| VRP 类（含 CVRPLIB） | 23 |
| 数学构造（AlphaEvolve/圆填充等） | 22 |
| 调度（JSP/FSP） | 14 |
| BBOB / MA-BBOB | 12 |
| ALE-Bench | 11 |
| GPU/核函数 | 11 |
| ADRS | 8 |
| FrontierCS | 8 |
| 背包（KP/MKP） | 6 |
| CO-Bench | 5 |
| MIPLIB-NL | 5 |
| IndustryOR | 5 |
| MAMO | 5 |
| OptiBench | 5 |
| OptMATH | 4 |
| NL4Opt | 4 |
| HeuriGym | 4 |
| AtCoder AHC（ALE-Bench 之外） | 4 |
| FrontierOR | 2 |
| ORAgentBench | 2 |
| ROADEF | 2 |
| FrontierCO | 1 |

## 调研到但未下载

- AtCoder Heuristic Contest（ALE-Bench 之后）：没有统一打包的集合，需逐场获取官方工具（https://atcoder.jp/contests/archive?ratedType=4）
- SAT Competition：原始竞赛实例，体量大且无面向智能体的封装（https://satcompetition.github.io/）
- GraphArena：数据仅在 Google Drive，本机无法访问（https://github.com/squareRoot3/GraphArena）
- ML4CO-Bench-101：面向神经组合优化训练，与算法自动设计关联较弱（https://github.com/Thinklab-SJTU/ML4CO-Bench-101）
- KernelBench：GPU 核函数生成，偏离主题（https://github.com/ScalingIntelligence/KernelBench）
- SWE-fficiency / GSO / EffiBench-X / ENAMEL / Mercury：通用代码性能优化，偏离主题（https://github.com/swefficiency/swefficiency）
- MLE-bench / RE-Bench / PostTrainBench / AlgoPerf / MLS-Bench：机器学习工程与 AI 研发，偏离主题且体量很大（https://github.com/openai/mle-bench）
- EvoXBench：官方仓库已 404，数据在 Google Drive/百度网盘（https://pypi.org/project/evoxbench/）
- Balanced Cross-Family AS Benchmark：论文给出的实验仓库 404，未找到划分数据（https://arxiv.org/abs/2612.21132）
- ConstraintBench / CP-SynC-XL / Large-Scale-OR：未找到公开可用的数据
