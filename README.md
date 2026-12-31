# algorithm-design-datasets

组合优化、数学规划与算法自动设计相关公开基准的快照归档，采集于 2026-12-30。共收录 162 个数据集条目，548,012 个文件，还原后 156.9 GiB，下载量 49.0 GiB。

- `benchmark_datasets`：66 个经典组合优化与数学规划实例库条目，其中 60 个已下载实例数据，并附开发集/测试集划分。
- `benchmark_datasets_reduced`：从完整基准中抽出的缩减子集。
- `benchmark_datasets_devtest`：最新缩减子集，开发集:测试集约 1:3 或 1:4，开发集数量尽量为 40–60。
- `datasets` 与 `aad_datasets`：原有 96 个算法自动设计、算法工程与运筹智能体基准。

数据以压缩包形式存放在 [Release v2026.12.30](https://github.com/ddddwrrert/algorithm-design-datasets/releases/tag/v2026.12.30)。`git clone` 只会取回清单和还原脚本，运行 `restore.py` 才会下载数据。

## benchmark_datasets_reduced

缩减后的基准子集，整理于 2026-12-31。共 55 个数据集目录，外加索引文件。还原后 7.18 GiB，下载量 2735.0 MiB。

压缩包在 [Release v2026.12.31-reduced](https://github.com/ddddwrrert/algorithm-design-datasets/releases/tag/v2026.12.31-reduced)。

```bash
python restore.py --out ./data benchmark_datasets_reduced
python restore.py --out ./data 01_tsp_tsplib
```

还原后的结构为 `data/benchmark_datasets_reduced/...`。入选规则和清单在该目录的 `README.txt`、`selected_instances.csv` 与 `selected_instances_classic.csv` 中。

## benchmark_datasets_devtest

最新缩减子集，整理于 2026-12-31。开发集:测试集约 1:3 或 1:4，开发集数量尽量为 40–60。共 55 个数据集目录，外加索引文件。还原后 10.79 GiB，下载量 3604.8 MiB。

压缩包在 [Release v2026.12.31-devtest](https://github.com/ddddwrrert/algorithm-design-datasets/releases/tag/v2026.12.31-devtest)。

```bash
python restore.py --out ./data benchmark_datasets_devtest
```

还原后的结构为 `data/benchmark_datasets_devtest/...`。入选规则和清单在该目录的 `README.txt`、`selected_instances.csv` 与 `selected_instances_classic.csv` 中。此前发布的 `benchmark_datasets_reduced` 仍保留在 [Release v2026.12.31-reduced](https://github.com/ddddwrrert/algorithm-design-datasets/releases/tag/v2026.12.31-reduced)。

## 下载与还原

需要 Python 3.8 及以上版本。

```bash
git clone https://github.com/ddddwrrert/algorithm-design-datasets.git
cd algorithm-design-datasets
pip install zstandard

python restore.py --list                               # 查看可下载的内容
python restore.py --out ./data 01_tsp_tsplib HeuriGym  # 只下载指定数据集
python restore.py --out ./data benchmark_datasets      # 下载整个目录
python restore.py --out ./data benchmark_datasets_reduced
python restore.py --out ./data benchmark_datasets_devtest
python restore.py --out ./data aad_datasets
python restore.py --out ./data                         # 下载全部
```

脚本会校验每个分卷的 SHA-256，中断后重新运行即可续传。还原后的结构为 `data/benchmark_datasets/...`、`data/benchmark_datasets_reduced/...`、`data/benchmark_datasets_devtest/...`、`data/datasets/...` 和 `data/aad_datasets/...`。

`benchmark_datasets` 的压缩包（`bench__*`）里，内容相同的文件只存一份，其余副本记录在包内的 `_restore_copies.json`，由 `restore.py` 还原成独立文件。请用 `restore.py` 解压这部分，例如 `bench__01_tsp_dimacs`。只下载单个数据集时，如需总划分表，再加上 `bench__index`。

`datasets` 与 `aad_datasets` 的压缩包也可以手动解压：

```bash
cat aad__03__FDE-Bench.tar.zst.* | zstd -d | tar -x     # 多分卷
zstd -dc aad__01__HeuriGym.tar.zst | tar -x             # 单文件
```

Windows 下，`CO-Bench/Vehicle routing: period routing` 中的冒号会按 WSL 的方式映射为私有区字符。

## 文件说明

- `manifest.json`：各压缩包、分卷大小与校验值
- `SHA256SUMS`：分卷校验值
- `sources.csv`：每个数据集的来源、上游提交号、许可和参考资料
- `catalog/benchmark_catalog.json`、`catalog/benchmark_split_summary.json`：`benchmark_datasets` 的来源说明与划分统计
- `catalog/README.md`、`catalog/数据集清单.xlsx`：`aad_datasets` 的详细清单与文献调研
- `数据集下载来源.docx`：`aad_datasets` 以及 ALE-Bench、CO-Bench、FrontierCO、FrontierOR 的原始下载地址（后四项的数据不在本仓库中）

## 许可与署名

本仓库是第三方公开资料的非官方镜像，与原作者无隶属关系。所有内容的权利归原作者所有，各项内容分别适用其上游许可，原始 LICENSE 文件保留在对应压缩包内。使用时请引用原论文，并以原始来源为准。

下表中的许可来自 GitHub、Hugging Face、Zenodo 的元数据或上游页面，仅供参考，同一项目内的代码和数据可能适用不同许可。部分内容仅限非商用或禁止演绎，另有部分内容上游未声明许可或许可尚未核实。若权利人希望移除相关内容，请提交 Issue。

## benchmark_datasets

```
benchmark_datasets/
  original/<数据集>/raw/              下载到的原始文件
  original/<数据集>/instances/        整理后的实例
  original/<数据集>/meta.json         来源、规模与说明
  original/<数据集>/instances.jsonl   实例清单
  split/<数据集>/dev/  test/          开发集与测试集
  split/manifest.csv                  全部实例的划分表
  _tools/                             下载整理与划分脚本
```

开发集 68,086 个实例，测试集 17,025 个实例。重复或同源的实例（包括跨数据集的）分在同一侧。未单独下载的条目在表中注明为别名或未找到数据，压缩包中只保留说明文件。

### 1.路线规划（Routing）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `01_tsp_tsplib` | 旅行商问题（TSP） | TSPLIB | 111 | 89 / 22 | 3.7 MiB | [官方](https://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/) | 未核实 / unverified |
| `01_tsp_dimacs` | 旅行商问题（TSP） | DIMACS TSP | 90 | 72 / 18 | 331.9 MiB | [官方](https://archive.dimacs.rutgers.edu/Challenges/TSP/) | 未核实 / unverified |
| `01_tsp_national` | 旅行商问题（TSP） | National TSP | 27 | 22 / 5 | 1.8 MiB | [官方](https://www.math.uwaterloo.ca/tsp/world/countries.html) | 未核实 / unverified |
| `01_tsp_vlsi` | 旅行商问题（TSP） | VLSI TSP | 102 | 82 / 20 | 22.4 MiB | [官方](https://www.math.uwaterloo.ca/tsp/vlsi/index.html) | 未核实 / unverified |
| `02_cvrp_cvrplib` | 带容量车辆路径（CVRP） | CVRPLIB | 10,376 | 8,301 / 2,075 | 25.9 MiB | [官方](https://galgos.inf.puc-rio.br/cvrplib/index.php/en/cvrp) | 未核实 / unverified |
| `02_cvrp_vrplib` | 带容量车辆路径（CVRP） | VRPLIB | 101 | 81 / 20 | 0.2 MiB | [官方](https://site.unibo.it/operations-research/en/research/library-of-codes-and-instances-1) | 未核实 / unverified |
| `03_vrptw_solomon` | 带时间窗车辆路径（VRPTW） | Solomon | 56 | 45 / 11 | 0.0 MiB | [第三方镜像](https://galgos.inf.puc-rio.br/cvrplib/index.php/en/vrptw) | 未核实 / unverified |
| `03_vrptw_homberger` | 带时间窗车辆路径（VRPTW） | Gehring-Homberger | 300 | 240 / 60 | 1.7 MiB | [第三方镜像](https://galgos.inf.puc-rio.br/cvrplib/index.php/en/vrptw) | 未核实 / unverified |
| `04_pdptw_lilim` | 取送货车辆路径（VRPPD） | Li & Lim PDPTW | 354 | 283 / 71 | 1.6 MiB | [第三方镜像](https://github.com/rogalski-wmii-uni-lodz-pl/vrp-benchmarks) | Unlicense（镜像仓库标注） |
| `04_darp_cordeau` | 取送货车辆路径（VRPPD） | Cordeau DARP | 68 | 54 / 14 | 0.1 MiB | [官方](https://chairelogistique.hec.ca/data/darp/) | 未核实 / unverified |

### 2.排程与调度（Scheduling）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `05_jsp_orlib` | 作业车间调度（JSP） | OR-Library（FT/LA/ABZ/ORB/TA） | 82 | 66 / 16 | 0.0 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/jobshopinfo.html) | MIT |
| `05_jsp_taillard` | 作业车间调度（JSP） | Taillard | 80 | 64 / 16 | 0.2 MiB | [官方](https://mistic.iict-heig-vd.ch/taillard/problemes.dir/ordonnancement.dir/ordonnancement.html) | 未核实 / unverified |
| `05_jsp_jsplib` | 作业车间调度（JSP） | JSBLIB | 162 | 130 / 32 | 0.3 MiB | [官方](https://github.com/tamy0612/JSPLIB) | 未核实 / unverified |
| `06_fsp_taillard` | 流水车间调度（FSP） | Taillard | 120 | 96 / 24 | 0.2 MiB | [官方](https://mistic.iict-heig-vd.ch/taillard/problemes.dir/ordonnancement.dir/ordonnancement.html) | 未核实 / unverified |
| `06_fsp_demirkol` | 流水车间调度（FSP） | Demirkol | 200 | 160 / 40 | 0.3 MiB | [第三方镜像](https://github.com/yasuoman/ShopSchedulingBenchmarkProblems) | 未核实 / unverified |
| `07_fjsp_brandimarte` | 柔性作业车间调度（FJSP） | Brandimarte | 15 | 12 / 3 | 0.0 MiB | [第三方镜像](https://github.com/ScheduleOpt/benchmarks/tree/main/flexible-jobshop/instances/fjsp/Brandimarte1993) | CC-BY-SA-4.0（镜像仓库标注） |
| `07_fjsp_hurink` | 柔性作业车间调度（FJSP） | Hurk | 198 | 159 / 39 | 0.4 MiB | [第三方镜像](https://people.idsia.ch/~monaldo/fjsp.html) | 未核实 / unverified |
| `07_fjsp_barnes` | 柔性作业车间调度（FJSP） | Barnes | 21 | 14 / 7 | 0.2 MiB | [第三方镜像](https://people.idsia.ch/~monaldo/fjsp.html) | 未核实 / unverified |
| `08_rcpsp_psplib` | 资源受限项目调度（RCPSP） | PSPLIB（J30-J120） | 2,040 | 1,632 / 408 | 4.4 MiB | [官方](https://www.om-db.wi.tum.de/psplib/getdata.php?mode=sm) | 未核实 / unverified |
| `08_rcpsp_mmlib` | 资源受限项目调度（RCPSP） | MMLIB | 4,320 | 3,456 / 864 | 26.7 MiB | [官方](https://github.com/MarioVanhoucke/MMLIB-Multi-Mode-Resource-Constrained-Project-Library) | 未核实 / unverified |
| `08_rcpsp_rg300` | 资源受限项目调度（RCPSP） | RG300 | 480 | 384 / 96 | 6.6 MiB | [官方](https://github.com/MarioVanhoucke/RCPLIB-Resource-Constrained-Project-Library) | 未核实 / unverified |
| `09_roster_itc2007` | 排班：护士排班 | ITC2007 | 57 | 46 / 11 | 1.1 MiB | [第三方镜像](http://www.cs.qub.ac.uk/itc2007/) | 未核实 / unverified |
| `09_roster_xhstt` | 排班：护士排班 | XHSTT | 49 | 39 / 10 | 2.9 MiB | [官方](https://www.utwente.nl/en/eemcs/dmmp/hstt/archives/) | 未核实 / unverified |
| `09_roster_inrc2` | 排班：护士排班 | INRC-II | 43 | 34 / 9 | 2.6 MiB | [官方](https://mobiz.vives.be/inrc2/?page_id=20) | 未核实 / unverified |

### 3.装箱与下料（Packing & Cutting）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `10_bpp_bpplib` | 一维装箱（1D Bin Packing） | BPPLIB（Falkenauer、Scholl、Schwerin、Hard28） | 1,598 | 1,278 / 320 | 0.8 MiB | [官方](https://github.com/mdelorme2/BPPLIB) | CC-BY-NC-ND-4.0 |
| `11_pack_bpplib2d3d` | 二维、三维装箱、条带装箱 | BPPLIB 2D/3D | 3,070 | 2,456 / 614 | 4.4 MiB | [2DPackLib 官方，GCUT、VU 为补齐来源](https://site.unibo.it/operations-research/en/research/2dpacklib) | GCUT: MIT；packingsolver 仓库: MIT；其余未核实 |
| `11_pack_orlib` | 二维、三维装箱、条带装箱 | OR-Library | 1,892 | 1,514 / 378 | 0.7 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/info.html) | MIT |
| `12_cut_orlib` | 下料问题（Cutting Stock） | OR-Library cutting stock | 688 | 550 / 138 | 1.7 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/info.html) | MIT |
| `12_cut_csplib` | 下料问题（Cutting Stock） | CSPLIB | 28 | 22 / 6 | 0.0 MiB | [官方](https://www.csplib.org/Problems/) | CC-BY-4.0 |
| `13_kp_orlib` | 背包问题（Knapsack） | OR-Library knapsack | 325 | 260 / 65 | 4.1 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/mknapinfo.html) | MIT |
| `13_kp_pisinger` | 背包问题（Knapsack） | Pisinger | 31,800 | 25,440 / 6,360 | 939.7 MiB | [第三方镜像](https://hjemmesider.diku.dk/~pisinger/codes.html) | 未核实 / unverified |
| `13_kp_sac94` | 背包问题（Knapsack） | SAC-94 | 55 | 44 / 11 | 0.0 MiB | [官方](https://www.cs.cmu.edu/Groups/AI/areas/genetic/ga/test/sac/0.html) | 未核实 / unverified |
| `14_nest_esicup` | 二维不规则排样（Nesting） | ESICUP | 1,078 | 862 / 216 | 6.2 MiB | [官方](https://github.com/ESICUP/datasets/tree/main/2d_irregular) | CC0-1.0；sparrow: MIT |

### 4.设施选址（Facility Location）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `15_fl_orlib` | 无容量、有容量选址（UFL / CFLP） | OR-Library (cap41–cap134) | 49 | 37 / 12 | 3.7 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/capinfo.html) | MIT |
| `15_fl_beasley` | 无容量、有容量选址（UFL / CFLP） | Beasley | — | 同 `15_fl_orlib` | — | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/capinfo.html) | — |
| `16_pmed_orlib` | p-中值、p-中心 | OR-Library pmed1–pmed40 | 40 | 32 / 8 | 0.8 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/pmedinfo.html) | MIT |
| `17_hub_orlib` | Hub 选址 | OR-Library hub | 2 | 1 / 1 | 0.1 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/phubinfo.html) | MIT |
| `17_hub_cab` | Hub 选址 | CAB | 1 | 未划分 | 0.0 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/phubinfo.html) | MIT |
| `17_hub_ap` | Hub 选址 | Australia Post | 1 | 未划分 | 0.2 MiB | [官方](https://github.com/andreas-ernst/Mathprog-ORlib/blob/HEAD/info/readmeAP.md) | 未核实 / unverified |
| `18_mclp_orlib` | 最大覆盖选址 | OR-Library | — | 未找到数据 | — | [未知](https://people.brunel.ac.uk/~mastjjb/jeb/info.html) | — |

### 5.分配问题（Assignment）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `19_lap_orlib` | 线性分配（LAP） | OR-Library assignment | 12 | 10 / 2 | 3.8 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/assigninfo.html) | MIT |
| `20_qap_qaplib` | 二次分配（QAP） | QAPLIB | 136 | 109 / 27 | 0.8 MiB | [QAPLIB 现托管主页](https://coral.ise.lehigh.edu/data-sets/qaplib/) | 未核实 / unverified |
| `21_gap_orlib` | 广义分配（GAP） | OR-Library gap | 84 | 67 / 17 | 0.1 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/gapinfo.html) | MIT |

### 6.图与网络（Graph & Network）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `22_mis_dimacs` | 最大独立集、最大团、顶点覆盖（MIS, Max Clique, Vertex Cover） | DIMACS | 80 | 64 / 16 | 30.8 MiB | [官方](https://archive.dimacs.rutgers.edu/Challenges/) | 未核实 / unverified |
| `22_mis_bhoslib` | 最大独立集、最大团、顶点覆盖（MIS, Max Clique, Vertex Cover） | BHOSLIB | 41 | 33 / 8 | 19.0 MiB | [第三方镜像](https://rb-bench.github.io/benchmarks/hidden-opt-graph.html) | 未核实 / unverified |
| `22_mis_frontierco` | 最大独立集、最大团、顶点覆盖（MIS, Max Clique, Vertex Cover） | FrontierCO | 73 | 58 / 15 | 20.6 MiB | [官方](https://huggingface.co/datasets/CO-Bench/FrontierCO) | MIT |
| `23_cut_gset` | 最大割（MaxCut）、二次无约束 0/1 优化 | Gset | 71 | 57 / 14 | 3.2 MiB | [官方](https://web.stanford.edu/~yyye/yyye/Gset/) | 未核实 / unverified |
| `23_cut_bigmaq` | 最大割（MaxCut）、二次无约束 0/1 优化 | Big Mac | 343 | 274 / 69 | 12.2 MiB | [官方](https://biqmac.aau.at/biqmaclib.html) | 未核实 / unverified |
| `23_cut_mqlib` | 最大割（MaxCut）、二次无约束 0/1 优化 | MQLib | 3,396 | 2,717 / 679 | 10,183.3 MiB | [官方](https://github.com/MQLib/MQLib) | MIT（MQLib 仓库标注） |
| `24_col_dimacs` | 图着色（Graph Coloring） | DIMACS | 91 | 73 / 18 | 15.3 MiB | [官方](https://mat.tepper.cmu.edu/COLOR/instances.html) | 未核实 / unverified |
| `24_col_color02` | 图着色（Graph Coloring） | COLOR02/04 | 119 | 95 / 24 | 5.6 MiB | [官方](https://mat.tepper.cmu.edu/COLOR02/) | 未核实 / unverified |
| `24_col_itc` | 图着色（Graph Coloring） | ITC | — | 未找到数据 | — | — | — |
| `25_stp_steinlib` | 斯坦纳树（Steiner Tree） | SteinLib | 1,377 | 1,103 / 274 | 670.7 MiB | [官方](https://steinlib.zib.de/steinlib.php) | 未核实 / unverified |
| `26_net_dimacs` | 网络设计与流（Network Design & Flow） | DIMACS | 14,240 | 11,392 / 2,848 | 1,768.7 MiB | [官方](https://dimacs11.zib.de/downloads.html) | 未核实 / unverified |
| `26_net_miplib` | 网络设计与流（Network Design & Flow） | MIPLIB | 55 | 44 / 11 | 39.8 MiB | [官方](https://miplib.zib.de/tag_collection.html) | 未核实 / unverified |
| `26_net_sndlib` | 网络设计与流（Network Design & Flow） | SNDlib | 26 | 21 / 5 | 2.0 MiB | [官方](https://sndlib.put.poznan.pl/networks.overview.action) | 未核实 / unverified |
| `26_net_steinlib` | 网络设计与流（Network Design & Flow） | SteinLib | — | 同 `25_stp_steinlib` | — | [官方](https://steinlib.zib.de/steinlib.php) | — |

### 7.集合问题（Set Problems）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `27_scp_orlib` | 集合覆盖（Set Cover） | OR-Library | 87 | 70 / 17 | 60.9 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/scpinfo.html) | MIT |
| `27_scp_beasley` | 集合覆盖（Set Cover） | Beasley | — | 同 `27_scp_orlib` | — | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/scpinfo.html) | — |
| `28_spp_orlib` | 集合打包（Set Packing） | OR-Library | 60 | 48 / 12 | 27.1 MiB | [官方](https://people.brunel.ac.uk/~mastjjb/jeb/orlib/sppinfo.html) | MIT |
| `29_mc_orlib` | 最大覆盖（Max Coverage） | OR-Library | — | 未找到数据 | — | [未知](https://people.brunel.ac.uk/~mastjjb/jeb/info.html) | — |

### 8.通用数学规划（MIP / MINLP）

| 目录名 | 问题 | 数据集 | 实例数 | dev / test | 下载大小 | 来源 | 许可 |
|---|---|---|---|---|---|---|---|
| `30_milp_miplib2017` | 混合整数线性规划（MILP） | MIPLIB 2017 | 1,065 | 852 / 213 | 7,114.2 MiB | [官方](https://miplib.zib.de/) | 未核实 / unverified |
| `31_qp_qplib` | 二次规划、混合整数二次规划（QP, MIQP） | QPLIB | 453 | 362 / 91 | 108.5 MiB | [官方](https://qplib.zib.de/) | CC-BY-4.0 |
| `31_qp_miqp` | 二次规划、混合整数二次规划（QP, MIQP） | MIQP 实例 | 25 | 20 / 5 | 5.3 MiB | [官方](https://plato.asu.edu/sub/testcases.html) | 未核实 / unverified |
| `32_nlp_minlplib` | 非线性、混合整数非线性规划（NLP, MINLP） | MINLPLIB | 1,633 | 1,306 / 327 | 264.7 MiB | [官方](https://www.minlplib.org/) | CC-BY-4.0 |
| `32_nlp_cutest` | 非线性、混合整数非线性规划（NLP, MINLP） | CUTEst | 1,567 | 1,254 / 313 | 572.3 MiB | [官方](https://github.com/ralna/SIF) | BSD-3-Clause |

## datasets

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `ALE-Bench` | 178 MiB | [HF](https://huggingface.co/datasets/SakanaAI/ALE-Bench) | cc-by-nd-4.0 | 40 道 AtCoder 启发式竞赛题的算法工程基准。压缩包内同时保留原始 zip 和解压后的同名目录。 |
| `CO-Bench` | 204 MiB | [HF](https://huggingface.co/datasets/CO-Bench/CO-Bench) | 未声明 / unspecified | 36 类经典组合优化问题，评测 LLM 智能体的算法搜索能力。 |
| `FrontierCO` | 1,886 MiB | [HF](https://huggingface.co/datasets/CO-Bench/FrontierCO) | mit | 面向真实与超大规模组合优化问题的评测基准。 |
| `FrontierOR` | 7,851 MiB | [HF](https://huggingface.co/datasets/frontieror/FrontierOR) | cc-by-4.0 | 180 个源自文献的运筹优化任务（frontieror/FrontierOR 版本，上游为 SmartOR/FrontierOR）。 |

## aad_datasets

### 01_LLM算法与启发式设计基准

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `HeuriGym` | 22 MiB | [GitHub](https://github.com/cornell-zhang/heurigym) [HF](https://huggingface.co/datasets/heurigen/heurigen-data) | Apache-2.0 ; cc-by-4.0 | 评测LLM为组合优化问题编写启发式算法的智能体基准，含9个来自计算机系统、物流、生物等领域的问题和218个实例，以QYI综合衡量通过率与解质量。 |
| `Agentic-AAD` | 309 MiB | [GitHub](https://github.com/Antoniano1963/Agentic-AAD) | MIT | 评估编码智能体自动算法设计能力的基准，含PFSP、超大规模TSP及ROADEF 2018/2020/2022五个领域，共173个开发实例和336个留出实例，附任务文档、检查器、提示词、人类参考求解器和智能体产出的求解器。 |
| `LLM4AD` | 22 MiB | [GitHub](https://github.com/Optima-CityU/LLM4AD) | BSD-2-Clause | LLM4AD平台内置的算法设计任务集，覆盖约20个优化任务（TSP、CVRP、VRPTW、装箱、JSSP、QAP、集合覆盖等）、6个控制任务和6个科学发现任务，每个任务含评估器、实例生成器和代码模板。 |
| `BLADE` | 12 MiB | [GitHub](https://github.com/XAI-liacs/BLADE) | MIT | LLM驱动自动算法设计的标准化基准套件，覆盖BBOB、MA-BBOB、SBOX-COST等连续黑盒优化，并扩展到AlphaEvolve数学问题、组合优化、物流、AutoML、光子学等；内置LLaMEA、EoH、ReEvo、MCTS-AHD、ShinkaEvolve等方法，默认套件含28个问题并有排行榜。 |
| `DecompGym` | 3 MiB | [GitHub](https://github.com/SIKAI-C/DecompGym) | MIT | 评测编码智能体按指定方法（Benders分解或列生成）编写分解求解器，含9类问题81个实例，检查限时执行、可行性、方法审计及目标值。 |
| `AutoLR` | 8 MiB | [GitHub](https://github.com/syj5268/AutoLR) | MIT | 评测LLM智能体为MILP设计拉格朗日松弛并生成原始可行解恢复与改进启发式的实验平台，含20个MILP基准。 |
| `LACE` | 180 MiB | [GitHub](https://github.com/PJ-NTU/LACE) | MIT | LACE互补启发式进化框架附带的评测集，含36个CO-Bench经典问题和4个新的港口物流问题，共7109个测试实例。 |
| `AgentEOS-Bench` | 16 MiB | [GitHub](https://github.com/YYan99/AgentEOS-Bench) | BSD-2-Clause | 多星对地观测调度基准，支持函数级生成和从零开发完整求解器两种模式，评测器返回目标值、约束违反和运行时间。 |
| `RoutBench` | 31 MiB | [GitHub](https://github.com/Ahalikai/ARS-Routbench) | 未声明 / unspecified | 由24个属性组合而成的1000个车辆路径问题变体基准，含简单和复杂各500个，提供自然语言问题描述、25/50/100节点实例数据和约束验证。 |
| `DRoC` | 5 MiB | [GitHub](https://github.com/Summer142857/DRoC) | MIT | DRoC发布的48种复杂车辆路径问题评测集，用于评估LLM生成调用OR-Tools或Gurobi的求解程序。 |
| `AFL` | 115 MiB | [GitHub](https://github.com/ZHANG-NI/AFL) | 未声明 / unspecified | AFL框架使用的60种复杂车辆路径问题实例，要求智能体从原始实例自动生成不依赖外部求解器的求解代码。 |
| `dasbench` | 0 MiB | [GitHub](https://github.com/DLFundamentals/distribution-aware-algorithm-design) | 未声明 / unspecified | 面向分布感知算法设计的生成式基准，7类组合优化问题共21个结构化分布族，提供生成器、评估器和PACE竞赛接口。 |
| `k-server-bench` | 57 MiB | [GitHub](https://github.com/kibrq/k-server-bench) | MIT | 面向k-server猜想势函数自动发现的基准，提供任务目标、提示、评估器和预计算的实例度量数据。 |
| `BBOWP-Bench` | 93 MiB | [GitHub](https://github.com/shiralab/bbowp-bench) | MIT | 黑盒优化应用题基准，每个实例含自然语言描述、可执行评估环境和人工参考建模，用于评估LLM的搜索空间设计与优化算法选择。 |
| `PitBench` | 5 MiB | [GitHub](https://github.com/Tarseus/PitBench) | BSD-3-Clause | 仓库级组合优化求解器改进基准，要求编码智能体修改PyVRP、HiGHS、SCIP、OR-Tools等成熟求解器源码，并在未见实例上验证性能提升。 |
| `OPT-BENCH` | 125 MiB | [GitHub](https://github.com/OliverLeeXZ/OPT-BENCH) [HF](https://huggingface.co/datasets/OPT-Bench/OPT-Bench) | 未声明 / unspecified ; apache-2.0 | 评测LLM智能体在大规模搜索空间中依据反馈迭代改进解的能力，含20个机器学习任务和10个NP难问题。 |

### 02_开放式算法工程与算法发现

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `FrontierCS` | 636 MiB | [GitHub](https://github.com/FrontierCS/Frontier-CS) | MIT | 开放式计算机科学问题基准。论文版含156题（107道算法题，覆盖优化、构造、交互三类；49道研究题），按连续分数评分，每题附专家参考解和自动评测器。 |
| `FrontierCS-2` | 2,026 MiB | [GitHub](https://github.com/FrontierCS/FrontierCS-2) | CC-BY-4.0 | 48个仓库级计算机科学研究任务，覆盖13个领域。每个任务删去一篇论文代码中的核心贡献，要求智能体重新实现并在隐藏负载上超过原作者实现。 |
| `FrontierSmith` | 480 MiB | [GitHub](https://github.com/FrontierCS/FrontierSmith) | 未声明 / unspecified | 从封闭式竞赛题自动变异生成的200道开放式计分编程题，附测试输入、checker和评测配置，格式与FrontierCS兼容。 |
| `TCSExam` | 19 MiB | [GitHub](https://github.com/MoonshotAI/TCSExam) | Apache-2.0 | 理论计算机科学研究基准，共100题。其中30道求解器工程题取自PACE、ROADEF、DIMACS、MaxSAT、QBF、SyGuS、ITC、AHC等竞赛，另有20道数学构造题。 |
| `Frontier-Eng` | 33 MiB | [GitHub](https://github.com/Einsia/Frontier-Engineering) | 未声明 / unspecified | 47个真实工程生成式优化任务，覆盖计算与量子、运筹决策、机器人控制、光学通信和工程设计，由仿真器或验证器给出连续奖励并施加可行性约束。 |
| `SkyDiscover_ADRS_Math` | 28 MiB | [GitHub](https://github.com/skydiscover-ai/skydiscover) [HF](https://huggingface.co/datasets/f20180301/adrs-data) [HF](https://huggingface.co/datasets/abmfy/eplb-openevolve) | Apache-2.0 ; 未声明 / unspecified ; mit | AI驱动系统研究（ADRS）的系统优化任务集，包括Cloudcast多云传输、EPLB专家负载均衡、LLM-SQL、PRISM和事务调度，每个任务带评估器、初始程序和配置；同仓库还收录14个数学优化任务。 |
| `CORAL` | 70 MiB | [GitHub](https://github.com/Human-Agent-Society/CORAL) | Apache-2.0 | CORAL 多智能体演化框架，examples/ 下封装了 ADRS、数学构造、FrontierCS、FrontierSmith、Frontier-Eng 等任务。 |
| `AlphaEvolve_Problems` | 13 MiB | [GitHub](https://github.com/google-deepmind/alphaevolve_repository_of_problems) | Apache-2.0 | AlphaEvolve大规模数学探索论文的问题库，含67个数学构造问题的描述；多数问题附带Colab笔记本，内含提示词、验证代码、初始程序和最终演化程序。 |
| `EndlessExam` | 6 MiB | [GitHub](https://github.com/ricolalemon/endless-exam) | MIT | 14个参数化数学构造问题族，自动验证并相对已发表前沿给出不封顶的连续质量分，可通过增大规模持续提高难度。 |
| `HorizonMath` | 1 MiB | [GitHub](https://github.com/ewang26/HorizonMath) | 未声明 / unspecified | 含113个（扩展版131个）以未解问题为主的数学基准，覆盖8个领域，配有自动验证器，用于衡量数学发现能力。 |
| `SimpleTES` | 39 MiB | [GitHub](https://github.com/wq-will/SimpleTES) | AGPL-3.0 | SimpleTES的跨领域发现任务集（论文28题），包括量子编译、深空轨道设计、Lasso路径求解、ZAPBench、GPU核函数、缩放律发现和数学构造。 |
| `TTT-Discover` | 2 MiB | [GitHub](https://github.com/test-time-training/discover) | MIT | TTT-Discover使用的发现任务环境，包括数学构造、GPUMode核函数、AtCoder AHC039/058和单细胞去噪。 |
| `AutoLab` | 4 MiB | [GitHub](https://github.com/autolabhq/autolab) | Apache-2.0 | 36个长时程闭环优化任务，分为系统优化、谜题挑战、模型开发和CUDA核函数四类，从可行但次优的基线出发在时限内改进。 |
| `EdgeBench` | 1,701 MiB | [GitHub](https://github.com/ByteDance-Seed/EdgeBench) [HF](https://huggingface.co/datasets/ByteDance-Seed/EdgeBench) | Apache-2.0 ; cc-by-4.0 | 134个超长时程真实任务（公开51个），含组合优化类（全集19题），如广告位排布、二维排样、排列优化等，每题可持续运行12小时以上。 |
| `RSI-Exam` | 869 MiB | [GitHub](https://github.com/aiming-lab/RSI-Exam) [HF](https://huggingface.co/datasets/RSI-Exam/RSI-Exam-1.0) | MIT ; mit | 80个可执行研究任务（公开35个），覆盖六个领域，其中包括“优化与搜索”。智能体改进已有方法，最终在隐藏输入上评分。 |
| `AlgoTune` | 13 MiB | [GitHub](https://github.com/oripress/AlgoTune) | MIT | 154个数学、物理和计算机科学常用数值函数的加速任务，要求输出一致且比参考实现更快。 |
| `AlgoEng` | 2 MiB | [GitHub](https://github.com/GalenChen320/algoeng) [HF](https://huggingface.co/datasets/GalenChen430/AlgoEng) | MIT ; 未声明 / unspecified | 取自ALENEX、SEA、ESA工程方向论文的51个算法实现加速任务，允许调优、换语言或替换算法。 |
| `EvolveBench` | 1 MiB | [GitHub](https://github.com/richardcsuwandi/evolvebench) | Apache-2.0 | 在真实开源仓库（CPython、pandas、SymPy、NetworkX 等）上评测 AI 驱动的算法发现与代码优化，每个任务含可编辑程序、正确性检查和性能评测。 |
| `DiscoGen` | 1 MiB | [GitHub](https://github.com/AlexGoldie/discogen) | MIT | 面向机器学习算法自动发现的模块化基准，可程序化生成任务，覆盖贝叶斯优化、强化学习等多个领域。 |
| `Anthropic_Kernel` | 0 MiB | [GitHub](https://github.com/anthropics/original_performance_takehome) | 未声明 / unspecified | 在模拟VLIW SIMD机器上优化树遍历核函数的周期数，是多智能体发现工作常用的单任务压力测试。 |
| `GoogleHashCode` | 52 MiB | [GitHub](https://github.com/pierreavn/google-hashcode-archive) [GitHub](https://github.com/qiqetes/HashCodeArchiveJudges) | 未声明 / unspecified ; 未声明 / unspecified | 2014-2022年Google Hash Code历届题目存档，包含题面PDF、输入文件和排行榜。 |

### 03_端到端运筹智能体基准

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `ORAgentBench` | 3 MiB | [GitHub](https://github.com/ORAgentBench/ORAgentBench) | MIT | 端到端运筹智能体基准，107个人工审核任务，每个任务为含业务描述、多文件数据和提交格式的隔离环境，由隐藏校验器评估可行性与目标质量。 |
| `OR-License` | 1,738 MiB | [GitHub](https://github.com/NineAbyss/OR-License) [HF](https://huggingface.co/datasets/OR-License/OR-License) | Apache-2.0 ; apache-2.0 | 来自真实付费运筹项目的端到端基准，含10个工业场景的31个任务，保留原始需求、数据和交付格式，并提供客户模拟器ORSim。 |
| `FDE-Bench` | 2,801 MiB | [GitHub](https://github.com/baidubce/FM-Agent) | MIT | 评测智能体从不完整的真实业务需求出发完成需求澄清与端到端交付，含29个组合优化案例和20个机器学习案例。 |
| `OR-Space` | 3 MiB | [GitHub](https://github.com/0xzhouchenyu/OR-Space) | CC-BY-NC-4.0 (compatible) | 面向工业优化智能体的全生命周期工作区基准，100个问题拓扑，各含建模（Build）、修订（Revise）和解释（Explain）三种任务。 |
| `Opti-Agent-Bench` | 0 MiB | [GitHub](https://github.com/xeenjay/Opti-Agent-Bench) | Apache-2.0 / CC-BY-4.0 | 评测从业务理解、形式化建模、代码实现到报告生成的完整优化研发流程，覆盖整数规划、鲁棒优化、随机规划和非凸优化。 |
| `ORPick` | 33 MiB | [GitHub](https://github.com/XianqiCAO/ORPick) | Apache-2.0 / CC-BY-4.0 | 评测LLM智能体在共享时间预算内实时控制35种参数化求解方案，含13类工业运筹问题的120个评测任务和136个训练任务。 |
| `NLCO` | 173 MiB | [GitHub](https://github.com/jing12e/nlco) [HF](https://huggingface.co/datasets/summer142857jiang/NLCO) | 未声明 / unspecified ; mit | 自然语言组合优化基准，覆盖43类问题，要求模型不写代码、不调用求解器直接输出离散解，评估可行性、最优性和推理效率。 |
| `NP-Bench` | 11 MiB | [GitHub](https://github.com/OliverLeeXZ/NP-Engine) | 未声明 / unspecified | 面向LLM的NP难优化训练与评测套件，10类任务、1000个评测实例，衡量成功率与解质量比。 |
| `InventoryBench` | 3 MiB | [GitHub](https://github.com/TianyiPeng/InventoryBench) | MIT | 多周期库存控制基准，含720个合成实例和600个真实需求实例，考察需求漂移、季节性和不确定提前期下的决策。 |

### 04_方法论文附带评测数据

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `FunSearch` | 1 MiB | [GitHub](https://github.com/google-deepmind/funsearch) | Apache-2.0 | FunSearch官方仓库，提供在线装箱评估套件及cap set、可容许集等问题上发现的程序与构造结果。 |
| `EoH` | 49 MiB | [GitHub](https://github.com/FeiLiu36/EoH) | MIT | EoH官方示例集，含原论文的在线装箱、TSP-GLS、FSSP-GLS训练/测试数据，并扩展到30余个演化算子与启发式设计任务。 |
| `ReEvo` | 18 MiB | [GitHub](https://github.com/ai4co/reevo) | MIT | ReEvo的超启发式任务集，含TSP、CVRP、OP、MKP、BPP、去耦电容布局等，支持构造式、ACO、GLS、GA和神经求解器框架及黑盒设定。 |
| `MCTS-AHD` | 92 MiB | [GitHub](https://github.com/zz1358m/MCTS-AHD-master) | MIT | MCTS-AHD的评测任务与预生成数据，覆盖TSP、背包、CVRP、MKP、在线/离线装箱、可容许集和贝叶斯优化采集函数，是后续AHD工作最常用的数据来源之一。 |
| `EoH-S` | 35 MiB | [GitHub](https://github.com/FeiLiu36/EoH-S) | 未声明 / unspecified | EoH-S用于启发式集合演化的异构实例集，覆盖不同规模和分布的在线装箱、TSP和CVRP。 |
| `MTHS` | 48 MiB | [GitHub](https://github.com/FeiLiu36/MTHS) | 未声明 / unspecified | 跨任务自动启发式设计论文（ICML 2026）附带的 TSP、CVRP、FSSP、装箱评测代码、生成的启发式程序及部分实例数据。 |
| `HeurAgenix` | 10 MiB | [GitHub](https://github.com/microsoft/HeurAgenix) [HF](https://huggingface.co/datasets/VictorYXL/HeurAgenixDataset) | MIT ; 未声明 / unspecified | HeurAgenix整理的TSP、CVRP、JSSP、MaxCut、MKP数据划分，另含动态生产订单调度（DPOSP）生成器；问题环境与评估代码在仓库中。 |
| `OR-Agent` | 116 MiB | [GitHub](https://github.com/qiliuchn/OR-Agent) | Apache-2.0 | OR-Agent整理的12个ReEvo风格运筹任务（含预生成数据、描述和评估器）及协同驾驶仿真任务。 |
| `PathWise` | 23 MiB | [GitHub](https://github.com/oguzhangungordu/PathWise) | 未声明 / unspecified | PathWise的预生成评测数据，覆盖TSP、背包、CVRP、MKP、OP及在线/离线装箱。 |
| `HiFo-Prompt` | 143 MiB | [GitHub](https://github.com/Challenger-XJTU/HiFo-Prompt) | MIT | HiFo-Prompt的评测数据，包括TSP构造与GLS、在线装箱、FSSP-GLS和贝叶斯优化采集函数。 |
| `Ballad` | 28 MiB | [GitHub](https://github.com/idea-iitd/Ballad) | MIT | Ballad的五个任务及数据划分：TSP、CVRP、在线/离线装箱和图编辑距离（GED）。 |
| `RefineEvo` | 0 MiB | [GitHub](https://github.com/samwu-learn/RefineEvo) | 未声明 / unspecified | RefineEvo（ICML 2026）的启发式演化任务与提示词，覆盖 TSP、背包、装箱、CVRP、VRPTW、MKP。 |
| `DGA2D` | 2 MiB | [GitHub](https://github.com/BeihangAILab/DGA2D) | MIT | DGA2D 覆盖 12 类组合优化问题的算法设计框架，附任务配置、提示词和数据说明。 |
| `MoH` | 0 MiB | [GitHub](https://github.com/yiding-s/MoH) | MIT | MoH元优化启发式生成所用的多规模任务数据，仓库含TSP、CVRP、装箱、FSSP、QAP等评估器。 |
| `OpenEvolve` | 3 MiB | [GitHub](https://github.com/algorithmicsuperintelligence/openevolve) | Apache-2.0 | OpenEvolve自带的示例任务与评估器，包括13个AlphaEvolve数学问题、圆填充、信号处理、TSP等。 |
| `LLM4AD_Next` | 70 MiB | [GitHub](https://github.com/Optima-CityU/LLM4AD_Next) | BSD-3-Clause | LLM4AD_Next的示例应用，含11个AlphaEvolve数学优化案例（各带评估器和演化结果）以及TSP、CVRP、排序等任务。 |
| `CodeEvolve` | 3 MiB | [GitHub](https://github.com/inter-co/science-codeevolve) | Apache-2.0 | CodeEvolve整理的AlphaEvolve数学问题和EoH三个任务（在线装箱、TSP-GLS、FSSP-GLS）。 |

### 05_优化建模与约束建模

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `MIPLIB-NL` | 57 MiB | [GitHub](https://github.com/optsuite/MIPLIB-NL) | 未声明 / unspecified | 从MIPLIB 2017真实MILP逆向构建的工业规模优化建模基准，含223个模型与数据分离的实例及参考求解代码。 |
| `LLMMetaSolver_TestData` | 79 MiB | [GitHub](https://github.com/tokentideAI/LLMMetaSolver) | 未声明 / unspecified | LLMMetaSolver 发布的修正版 MIPLIB-NL、常用建模测试集、EoH 风格算法设计评测实例及训练数据。 |
| `EfficientOpt` | 1,525 MiB | [GitHub](https://github.com/ZhongLIFR/EfficientOpt) [zenodo](https://zenodo.org/records/23093476) | 未声明 / unspecified ; cc-by-4.0 | 评估LLM生成的优化模型求解效率的基准，含561个经专家审核的任务，每个任务配有常规与专家两套参考实现。 |
| `OPT-Engine` | 8 MiB | [GitHub](https://github.com/Cardinal-Operations/OPTEngine) [HF](https://huggingface.co/datasets/chenyitian-shanshu/OPTEngine) | 未声明 / unspecified ; 未声明 / unspecified | 复杂度可控、可扩展的优化建模基准框架，覆盖从线性规划到混合整数规划的10类经典运筹问题。 |
| `ORLMBenchmark_SIRL` | 20 MiB | [GitHub](https://github.com/Cardinal-Operations/SIRL) | 未声明 / unspecified | SIRL团队整理并修正的优化建模测试集合，包含NL4Opt、MAMO、IndustryOR、OptMATH和OptiBench。 |
| `LLM4OR_Cleaned` | 3 MiB | [GitHub](https://github.com/LLM4OR/LLM4OR) | 未声明 / unspecified | LLM优化建模综述标注错误样本后发布的清洗集合，包含NL4Opt、NL4LP、Mamo、ComplexOR、IndustryOR和ReSocratic。 |
| `LLMOPT_Cleaned` | 1 MiB | [GitHub](https://github.com/antgroup/LLMOPT) | 未声明 / unspecified | LLMOPT发布的经纠错的统一格式测试集合，覆盖NL4Opt、NLP4LP、MAMO、IndustryOR、ComplexOR、OptiBench和OptMATH。 |
| `OptiMind_MILP-Evolve` | 7 MiB | [GitHub](https://github.com/microsoft/OptiGuide) | MIT | 微软 OptiMind 清洗后的 IndustryOR、MAMO Complex、OptMATH 测试集；同仓库还含 MILP-Evolve（用 LLM 演化生成 MILP 问题类）的代码与材料。 |
| `LogiOR` | 6 MiB | [GitHub](https://github.com/ZJU-TSELab/ORThought) | 未声明 / unspecified | ORThought发布的物流与供应链优化建模基准，含92个问题，附数学模型、Gurobi代码和最优解。 |
| `BWOR` | 3 MiB | [GitHub](https://github.com/bwz96sco/or_llm_agent) | 未声明 / unspecified | OR-LLM-Agent构建的教科书级运筹优化建模数据集，用于更一致地区分推理模型的建模能力。 |
| `DCP-Bench-Open` | 19 MiB | [GitHub](https://github.com/DCP-Bench/DCP-Bench-Open) [GitHub](https://github.com/DCP-Bench/DCP-Rosetta) | Apache-2.0 ; Apache-2.0 | 由CP-Bench扩展的开放离散组合问题约束建模基准，每个问题含自然语言描述、数据实例和CPMpy参考模型。 |
| `CP-SynC` | 0 MiB | [GitHub](https://github.com/Yuliang795/LLMs-CP-CPSynC) | 未声明 / unspecified | 100个来自CSPLib、PyCSP3和CPEval的约束规划问题，附模型、参数实例和参考解。 |

### 06_超启发式_算法选择与黑盒优化

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `HyFlex_CHeSC2011` | 14 MiB | [GitHub](https://github.com/seage/hyflex) | custom (see LICENSE.md) | 跨领域选择式超启发式的经典基准框架，源自CHeSC 2011竞赛，覆盖SAT、装箱、人员排班、流水车间、TSP和VRP，并收集了参赛超启发式实现。 |
| `HyFlex_Extension` | 2 MiB | [GitHub](https://github.com/Steven-Adriaensen/hyflext) | MIT | HyFlex基准的扩展集，新增0-1背包、二次分配和最大割三个问题域，并附比较实验的性能数据。 |
| `ASlib` | 29 MiB | [GitHub](https://github.com/coseal/aslib_data) | 未声明 / unspecified | 算法选择标准基准库，收录SAT、CSP、MIP、QBF、MaxSAT、TSP等领域的算法选择场景，含实例特征与算法运行性能。 |
| `AClib2` | 139 MiB | [bitbucket](https://bitbucket.org/mlindauer/aclib2/get/master.zip) | 未声明 / unspecified | 算法配置标准基准库，定义由目标算法、实例集和性能指标组成的配置场景，覆盖SAT、MIP、规划、TSP等领域。 |
| `DACBench` | 3 MiB | [GitHub](https://github.com/automl/DACBench) | Apache-2.0 | 动态算法配置基准库，提供多个可复现的配置环境和实例集，用于评估在运行中动态调整算法参数的方法。 |
| `MetaBox-v2` | 811 MiB | [GitHub](https://github.com/MetaEvo/MetaBox) [HF](https://huggingface.co/datasets/GMC-DRL/MetaBox-HPO-B) [HF](https://huggingface.co/datasets/GMC-DRL/MetaBox-uav) | BSD-3-Clause ; 未声明 / unspecified ; mit | 元黑盒优化统一基准平台，v2含18类合成与真实任务、1900多个实例，覆盖单目标、多目标、多模态和多任务优化，并复现23个基线。 |
| `COCO_BBOB` | 4 MiB | [GitHub](https://github.com/numbbo/coco-experiment) | BSD-3-Clause (with exceptions) | 连续黑盒优化的标准基准平台，BBOB含24个无噪函数，另有含噪、大规模、双目标、约束和混合整数套件，官方数据档案保存历年算法结果。 |
| `MA-BBOB` | 2 MiB | [GitHub](https://github.com/Dvermetten/Many-Affine-BBOB) | BSD-3-Clause | 通过对BBOB函数做仿射组合与平移生成大量连续黑盒问题的生成器，配套1000个预定义实例，被GECCO竞赛和多项LLM算法设计工作采用。 |
| `IOHexperimenter` | 16 MiB | [GitHub](https://github.com/IOHprofiler/IOHexperimenter) | BSD-3-Clause | 迭代优化启发式的基准与分析平台，提供PBO伪布尔、BBOB、MA-BBOB等套件；IOHdata保存12个参考算法在23个PBO问题上的结果。 |
| `EoB` | 2 MiB | [GitHub](https://github.com/MetaEvo/EoB) | 未声明 / unspecified | 由LLM进化生成的黑盒优化基准函数，以景观多样性和算法区分度为目标，提供EoB-BBOB、EoB-HPO、EoB-UAV三组函数。 |
| `LLaMEA-BO` | 0 MiB | [GitHub](https://github.com/Ewendawi/LLaMEA-BO) | MIT | 用LLM进化自动生成贝叶斯优化算法的方法及其实验材料，包含生成的算法、BBOB与Bayesmark评估代码和原始日志。 |
| `AutoOptLib` | 3 MiB | [GitHub](https://github.com/auto4opt/AutoOptLib) | Apache-2.0 | 自动设计元启发式算法的框架，以可执行图表示算法并搜索结构、算子组合与参数，附BBOB和PBO实验面板及结果。 |

### 07_演化搜索轨迹数据

| 目录名 | 下载大小 | 来源 | 许可（上游标注） | 简介 |
|---|---|---|---|---|
| `Finch-Collection` | 2,356 MiB | [GitHub](https://github.com/Open-Galapagos/evolution-fine-tuning) [HF](https://huggingface.co/datasets/minnesotanlp/Finch-Collection) | 未声明 / unspecified ; cc-by-4.0 | 跨领域优化任务上的进化搜索轨迹数据集。论文版为371个任务、15.6万条轨迹，来自FrontierCS、ALE-Bench、AlgoTune、LLM-SRBench等10个基准。 |
| `EvoTrace` | 115 MiB | [GitHub](https://github.com/ZIB-IOL/EvoReplay) [HF](https://huggingface.co/datasets/ZIB-IOL/EvoTrace) | Apache-2.0 ; cc-by-4.0 | 进化式编码智能体的搜索轨迹数据集，覆盖4种进化框架和16个数学与算法设计任务，包含候选程序、谱系、提示、分数及编辑类型标注。 |
| `LLM-OpBench` | 75 MiB | [zenodo](https://zenodo.org/records/23371456) | cc-by-4.0 | LLM驱动自动算法设计中提示变异/交叉算子的评测数据，包含在MA-BBOB上生成的全部算法、评估结果和进化轨迹。 |
| `BeyondTheHype_BinPacking` | 8 MiB | [zenodo](https://zenodo.org/records/14162744) | cc-by-4.0 | 用于重新评估LLM进化装箱启发式的数据，包含多来源原始装箱实例、各启发式性能结果、调参日志和时间序列特征。 |
| `BehaveSim` | 7 MiB | [GitHub](https://github.com/RayZhhh/behavesim) | MIT | 带文本、结果、行为三类相似度标注的算法对数据集，用于评估算法相似度度量（ICLR 2026），附算法搜索任务。 |
