# 数径 · MathTrail

[打开数学知识地图](https://ochisakura-2002.github.io/mathtrail/)

从数数、运算和作图，到分析、代数、几何、计算机与机器人学。沿着图里的连线找到前置知识，用同一个可调模型检验新的想法。

**第 30 版**包含 568 章、2,089 节和 10,170 个图解步骤。每一节都能进入至少一个连续工作台。332 个工作台共设 1,723 个阶段，同一幅图可以在几条路线里承担不同的任务。

## 概率、统计与生成模型

[进入概率实验室](https://ochisakura-2002.github.io/mathtrail/?v=30#probability)　新增第 529–568 章，共 120 节、10 个连续工作台。点「固定这一站」，再点另一个站名，就能在两幅图中对照同一个量。点图上的「带入」可继续推演。点「沿用」把主参数交给另一组实验。各组的参数和站点保存在本机，可以分别复位。

**先试 12 次里成功 9 次。** 在[估计与检验](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-6)中固定「似然」，切换到「右尾检验」。成功率的最大似然估计是 0.75。若每次独立且成功率为一半，至少成功九次的概率只有 299/4096，约为 0.073。再切到「预测」，采用 Beta(2,2) 先验后，下一次的成功概率是 11/16。三个数字来自同一份样本，各自回答不同的问题。

| 联动实验 | 可以做的比较 | 对应章节 |
| --- | --- | --- |
| [观测与条件](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-1) | 保持两个边缘分布公平，改变中间配对，观察协方差与互信息何时归零。 | [测度论概率、推前与概率核](https://ochisakura-2002.github.io/mathtrail/#c529) |
| [链与信道](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-2) | 固定翻转概率，比较两次离散转移与泊松钟。把同一数值当作失真预算，比较容量和压缩下界。 | [随机过程](https://ochisakura-2002.github.io/mathtrail/#c541)、[信息论](https://ochisakura-2002.github.io/mathtrail/#c561) |
| [游走与鞅](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-3) | 换一条样本路径，分清单次实现与总体分布。均值实验最长 64 步，鞅实验读取同一条路的前 16 步。 | [极限定理](https://ochisakura-2002.github.io/mathtrail/#c533)、[离散鞅](https://ochisakura-2002.github.io/mathtrail/#c537) |
| [布朗与积分](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-4) | 对同一份高斯增量逐层细分。每一层都能直接检验右和减左和等于平方增量和。 | [布朗运动与伊藤积分](https://ochisakura-2002.github.io/mathtrail/#c545) |
| [随机方程](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-5) | 对比一条轨迹的误差、全体轨迹的均值偏差和密度演化。 | [随机微分方程与前后向方程](https://ochisakura-2002.github.io/mathtrail/#c549) |
| [估计与检验](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-6) | 把成功次数调到 0、9 或 12，比较似然峰、单侧尾概率和预测概率。 | [充分性、信息界与精确检验](https://ochisakura-2002.github.io/mathtrail/#c553) |
| [后验与近似](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-7) | 以精确后验作参照，观察吉布斯链的稳态、有效样本量和均值场近似。 | [贝叶斯决策与推断](https://ochisakura-2002.github.io/mathtrail/#c557) |
| [几何与生成](https://ochisakura-2002.github.io/mathtrail/?v=30#probability-8) | 将下一位成功概率映上费舍尔圆。改动加噪时间和观测位置，比较密度得分与两种逆向流。 | [信息几何、自然梯度与反向扩散](https://ochisakura-2002.github.io/mathtrail/#c565) |

可以沿[从格点到高斯过程](https://ochisakura-2002.github.io/mathtrail/#edge535-536)、[从有限和到随机积分](https://ochisakura-2002.github.io/mathtrail/#edge539-547)或[从计数到生成](https://ochisakura-2002.github.io/mathtrail/#edge565-566)逐段连播。布朗路径是固定种子的离散模拟，网格细化不保证每一步的误差都减小。最后两章选择一维高斯混合，利用已知密度计算真实得分。反向随机方程与确定性概率流在相应假设下有相同的单时刻分布，单条轨迹可以不同。

延伸阅读包括[牛津概率核讲义](https://people.maths.ox.ac.uk/obloj/l1.pdf#page=5)、[MIT 高级随机过程](https://ocw.mit.edu/courses/15-070j-advanced-stochastic-processes-fall-2013/resources/lecture-notes/)、[伯克利 Stat 210A](https://stat210a.berkeley.edu/fall-2025/reader/bayes-estimation.html)、[MIT 信息论](https://ocw.mit.edu/courses/6-441-information-theory-spring-2016/pages/lecture-notes/)、[Nielsen 的信息几何导论](https://www.mdpi.com/1099-4300/22/10/1100)及 [Song 等人的得分生成模型](https://arxiv.org/abs/2011.13456)。

## 数论与算术几何

[打开算术实验室](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic)。第 497 至 528 章共八组课程，每组十二节。先试下面的五个问题。选一站，点「固定这一站」，再选另一站。拖动滑块，两张图、公式和比较结果会一起变化。选择「带入」可以沿同一条路线继续推演。每组在本机分别记住参数、当前站和固定站，点「恢复本组」即可从头开始。

| 从这里动手 | 先做一次比较 | 再回到定义 |
| --- | --- | --- |
| [圆上的整数点](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic-4) | 取 n = 65，把「格点」和「θ 级数」放在一起。换成 9，哪些坐标交换后会重复？ | [第 525–528 章](https://ochisakura-2002.github.io/mathtrail/#c525)把约数和、两平方和、θ 展开和戴德金 ζ 函数接起来。 |
| [分裂与分歧](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic-1) | 把 5 换成 3，再换成 2。为什么模 2 的重根不能一直提升？ | 从[整基与判别式](https://ochisakura-2002.github.io/mathtrail/#c501)走到[p 进整数与亨泽尔引理](https://ochisakura-2002.github.io/mathtrail/#c505)，再对照[弗罗贝尼乌斯作用](https://ochisakura-2002.github.io/mathtrail/#s518-2-lab)。 |
| [曲线与周期](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic-2) | 让 λ 从 0.2 变到 0.8，比较周期比和 j 不变量。继续移到 1，会少掉什么条件？ | 从[三次曲线的光滑性](https://ochisakura-2002.github.io/mathtrail/#c509)到[复环面与模群换基](https://ochisakura-2002.github.io/mathtrail/#edge511-513)，再到尖点与模形式。 |
| [系数与表示](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic-3) | 取 p = 3，对照「伽罗瓦迹」和「佐武参数」。两点的横坐标之和，为什么等于柱高？ | 由[模判别式与赫克作用](https://ochisakura-2002.github.io/mathtrail/#c515)读到[相容表示](https://ochisakura-2002.github.io/mathtrail/#c520)。沿[局部参数与模性](https://ochisakura-2002.github.io/mathtrail/#edge522-523)走向对称平方与朗兰兹函子性。 |
| [求和与极限](https://ochisakura-2002.github.io/mathtrail/?v=30#arithmetic-5) | 在相邻整数间改变截断。只数素数和把素数幂也计入，差额何时增加？ | [从分部求和开始连播](https://ochisakura-2002.github.io/mathtrail/#edge497-498)，沿 ζ 函数的极点和无零点边界读到素数定理。 |

**为什么 16 个格点只对应 4 个理想？** 当 n = 65，正数分解有 1² + 8² 和 4² + 7²。交换坐标并改变符号，各给出八个点。把点看作高斯整数，同乘一个单位相当于旋转四分之一圈的整数倍。每四个生成元给出同一理想。回到第一站，约数 1、5、13、65 在模四特征下全取 +1，正好也得到 4。

每章都有例子、精确定义、条件与反例、可调图解和章末研究。实验只检验有限样本。第 523 章用已知的椭圆曲线和新形式核对局部因子，第 524 章区分对称平方的参数计算、已证明的提升定理与一般纲领。

可对照 [MIT 数论讲义](https://math.mit.edu/classes/18.785/2021fa/lectures.html)、[NIST 周期比与模函数](https://dlmf.nist.gov/23.15)、[LMFDB 模判别式](https://www.lmfdb.org/ModularForm/GL2/Q/holomorphic/1/12/a/a/)、[11.a3 的曲线数据](https://www.lmfdb.org/EllipticCurve/Q/11/a/3)及 [Newton 和 Thorne 的对称幂研究](https://arxiv.org/abs/2009.07180)。

## 代数与拓扑

[同一个 n，七种读法](https://ochisakura-2002.github.io/mathtrail/?v=30#algebra)　先拖动整数 n，再切换分支。点「带入工作台」把当前值交给这条路线。往下翻能看到七组课程，每组四章、十二节。展开「先修与跨分支联系」可以并排查看两个章节的图解。

| 章节 | 研究问题 | 从这里动手 |
| --- | --- | --- |
| 469–472　抽象代数 | 群的合成因子相同，乘法结构就相同吗？ | [在偶数格子群之外找一个补群](https://ochisakura-2002.github.io/mathtrail/#s471-2-lab) |
| 473–476　交换代数 | 看起来是同一条直线，为什么原点会更厚？ | [改变幂次，观察科苏尔复形的核](https://ochisakura-2002.github.io/mathtrail/#s475-2-lab) |
| 477–480　范畴论 | 哪些映射足以辨认对象？什么叫通用的配对？ | [按奇偶做拉回与推出](https://ochisakura-2002.github.io/mathtrail/#s479-2-lab) |
| 481–484　同调代数 | 为什么要先取自由分解，再换系数？ | [在六格表盘上读出 Tor](https://ochisakura-2002.github.io/mathtrail/#s484-2-lab) |
| 485–488　代数几何 | 两点合并时，原有的两份信息去了哪里？ | [让两个根沿实轴相遇，再沿虚轴分开](https://ochisakura-2002.github.io/mathtrail/#s486-2-lab) |
| 489–492　代数拓扑 | 如何把抽象的杯积算成有向交点数？ | [改变环面曲线的斜率](https://ochisakura-2002.github.io/mathtrail/#s492-3-lab) |
| 493–496　综合研究 | 圆周上贴一张盘，怎样关联到整数谱的相交？ | [比较六张标签的连通分支](https://ochisakura-2002.github.io/mathtrail/#s494-2-lab) |

**先试 n = 4。** 让圆盘边界沿圆周绕四圈，每圈将标签平移 s 格。要让盘边走完时每张标签回到原处，须有 4s ≡ 0（模 6）。可选 0 或 3。取 3 时，六张标签分成三对，每对都能互相到达。换成 n = 5，看看哪些步长还合格。

在[换层与扭积](https://ochisakura-2002.github.io/mathtrail/#edge494-484)里，刚才的两个步长也正是模 6 乘 4 映射的核。到[第 496 章](https://ochisakura-2002.github.io/mathtrail/#c496)，再分清普通相交保留的余核与一阶扭积记录的核。模型间的对应关系需要逐一建立，单凭相同的参数不能认定两个对象等价。

想追溯定义，可以对照 [Keith Conrad 的群扩张讲义](https://kconrad.math.uconn.edu/blurbs/grouptheory/splittinggp.pdf)、[Stacks Project 的范畴论](https://stacks.math.columbia.edu/download/categories.pdf)、[平坦性](https://stacks.math.columbia.edu/tag/00H9)与[仿射纤维积](https://stacks.math.columbia.edu/tag/01JQ)、[MIT 的代数拓扑讲义](https://math.mit.edu/~hrm/papers/lectures-905-906.pdf#page=79)和 [Hatcher 的代数拓扑教材](https://pi.math.cornell.edu/~hatcher/AT/ATpage.html)。

## 泛函分析、微分流形与几何分析

[打开六组进阶专题](https://ochisakura-2002.github.io/mathtrail/?v=30#graduate)。第 445 至 468 章新增 72 节。可先看每章的引入问题，跟着图解调整参数，再读定义、检验条件，最后用章末研究把几步推理串起来。

| 方向 | 先动手试一试 | 接着追问 |
| --- | --- | --- |
| [泛函分析 · 445–452](https://ochisakura-2002.github.io/mathtrail/#c445) | [移动读数的位置](https://ochisakura-2002.github.io/mathtrail/#s447-1-lab)。固定一个趋零序列，将测量位置 n 逐渐后移。再让输入跟着 n 换。 | 对每个固定输入，读数都趋于零。为什么仪器的最大灵敏度始终是 1？ |
| [微分流形 · 453–460](https://ochisakura-2002.github.io/mathtrail/#c453) | [抬起 8 字曲线的一支](https://ochisakura-2002.github.io/mathtrail/#s453-1-lab)。把抬升量从 0 调到 0.75，转动视角看交叉处。 | 速度从没变成零，为什么还要检查不同的参数会不会到达同一点？ |
| [黎曼几何与几何分析 · 461–468](https://ochisakura-2002.github.io/mathtrail/#c461) | [在单位球面上沿大圆前进](https://ochisakura-2002.github.io/mathtrail/#s463-2-lab)。把弧长从 0.75π 增到 1.4π，比较两条弧。 | 从哪里起，继续沿测地线走反而要绕远？恰好在对跖点时有多少条最短路？ |

还可以从[算子半群走到曲面热流](https://ochisakura-2002.github.io/mathtrail/#edge452-466)，观察不同频率怎样衰减，再用[霍奇分解](https://ochisakura-2002.github.io/mathtrail/#c468)研究绕着孔流动的分量。每章的三个小节共用一个低维模型。有限截断和球面特例能帮你提出猜想，推广到一般空间时还需要核对假设与论证。

延伸阅读可从 [MIT 泛函分析](https://ocw.mit.edu/courses/18-102-introduction-to-functional-analysis-spring-2009/)、[多伦多大学微分形式讲义](https://www.math.toronto.edu/vtk/1300Fall2014/lecture-differential-forms.pdf)和[牛津大学黎曼几何课程](https://courses.maths.ox.ac.uk/course/section.php?id=13710)开始。

## 条件与反例

[打开条件实验目录](https://ochisakura-2002.github.io/mathtrail/#tests)，按概念、章号或节号搜索。点「演示」观察中间过程，或在两组预设之间来回比较。实验下方的节号会带你到同一个模型的另一种用法，点第一个预设即可复位。

第 25 版深入讨论了 46 节。第 26 版为其余 1,671 节逐节补上条件说明和反例、边界或对照情形。读完例子，先看数学表达式中的限制，再想一想删去哪一条会改变结论，最后展开「换个条件，结论还成立吗？」核对。558 节补写了公式，其他小节结合原有公式解释。点「TeX」可取用公式源码。章首「数学表述」里的「逐节练习」也能核对这些内容。

224 个可调模型关联 292 章中的 732 节。可以从下面几组实验开始。

- [13.5　只知道等距，能确定中点吗？](https://ochisakura-2002.github.io/mathtrail/#s13-5)　把 P 拖离线段，看看等距条件还剩下哪些可能的位置。再点 16.6 去读垂直平分线。
- [45.7　两端异号，一定有零点吗？](https://ochisakura-2002.github.io/mathtrail/#s45-7-lab)　让曲线在原点断开，留意实点与空圈各自代表什么。
- [52.4　重根能给出两个独立的特征方向吗？](https://ochisakura-2002.github.io/mathtrail/#s52-4-lab)　拖动剪切量，观察二重特征值不变时，哪些向量仍然沿着原来的方向。
- [170.3　峰越来越窄，积分会跟着消失吗？](https://ochisakura-2002.github.io/mathtrail/#s170-3)　把峰高变为 n，支撑区间缩为原来的 1/n。逐点趋零为什么还不足以保证积分趋零？
- [386.3　每个单点都闭，极限为什么还可能不唯一？](https://ochisakura-2002.github.io/mathtrail/#s386-3-lab)　改变邻域排除的有限个点，比较两行共同保留下来的尾部。

一个反例足以否定全称断言。有限次观察不能证明全称断言。某个充分条件失效时，结论仍可能对个别例子成立。

## 从导读到数学语言

[打开第 45 章「极限与连续」](https://ochisakura-2002.github.io/mathtrail/#c45)。先看调焦的问题，试着将「从哪一次起」「此后每一次」写成符号。在误差带下方改变起点 N，看看第 20 项刚好压线时，为什么要从第 21 项算起。

每章在导读后选一个核心概念，依次给出例子、符号对应、数学表述、公式解读和一道反向检验题。568 章共有 1,826 组对应关系。点「写符号」或「读符号」可以遮住一侧，再逐项揭晓。点「逐节练习」可以调出全书 2,089 节的例子和数学表述，随时回到对应图解。

第 38、44、45、46、48、50、361 章共 46 节还配有进一步的定义、论证或反例。可以沿着[量词与否定](https://ochisakura-2002.github.io/mathtrail/#c38-math)、[上确界](https://ochisakura-2002.github.io/mathtrail/#c44-math)、[数列收敛](https://ochisakura-2002.github.io/mathtrail/#c45-math)、[逐点与一致收敛](https://ochisakura-2002.github.io/mathtrail/#c361-math)这条线，比较定义中选取对象的次序。

章首的「图解目录」「模型与实验」「项目与研究」「先修与延伸」按需展开。网页链接在末尾加 #c45 可以直接读第 45 章，用 #c45-math 跳到它的数学表述。没有启用脚本时，兼容阅读也保留章首的例子、核心公式和问答。

## 连线推演与连续动画

从地图顶栏点「看连线」，或直接进入[沿着连线学](https://ochisakura-2002.github.io/mathtrail/#bridges)。本章脉络的箭头旁也有「看过渡」。搜索两个章号，例如输入「46 48」，就能把起点和终点一起找出来。

- [从割线到切线，再到水量](https://ochisakura-2002.github.io/mathtrail/#edge45-46)　先缩短测速的时间间隔。点「连续播放」，再看流量曲线下的矩形怎样逼近总水量。为什么对总量求导又能读回流量？
- [从末端位置到瞬时速度](https://ochisakura-2002.github.io/mathtrail/#edge133-134)　让机械臂的两个关节轮流试转。把两支速度箭头移到同一起点，观察伸直时它们围出的面积怎样缩到零。
- [从复数旋转到欧拉公式](https://ochisakura-2002.github.io/mathtrail/#B32-B33)　在「调整起点参数」里改变转角。把一次旋转拆成许多切线小步，看方向误差和长度误差如何变化。

目录收录 2,118 条连线，其中章节关系 1,801 条、跨学科联系 226 条、分支实验联系 91 条。**精选**里的 66 条有连续演示，部分共用同一个数学模型。其他连线用两端图解并排对照。章间推演按连线说明推荐小节，可自行更换。每章都配有引入问题，不同来路可以借同一个例子理解下一章。正文里还可以逐对比较同章相邻的两个小节。

有连播路线时，用「‹」「›」回看或前进。也可以暂停、变速、拖动时间轴，或点任一阶段查看图与公式。章节演示用固定算例，分支实验可以临时调参。15 条连线支持把换算过的参数带到下一实验。预览不会改写原实验，选择带入后还能撤销。

## 分支地图与低维实验

[分支地图](https://ochisakura-2002.github.io/mathtrail/#branches) 提供 60 个实验、88 条说明分支如何相连的线索，连接正文 105 章中的 200 个小节。电脑点「分支地图」，手机阅读页点「分支」。在搜索框输入 B 编号、概念、节号或片段时间。每个实验可以在「通俗理解、专业表述、模型推演、动手验证」之间切换。先拖动图形，再用两组预设对照，最后推测结果并展开答案。

选「影片对照」可按 [学者的只言片语《数学地图：数学全分支（26重制）》](https://www.bilibili.com/video/BV1dVaa6vEXS/) 的画面和字幕查找主题。时间标注在对应片段附近。按学习目的拆分、合并部分标签，补充了联结分支的例子。分区用于导航。这 60 项包括数学分支、重要概念、定理和应用示例。图形和说明独立制作，所有实验保留在本地，资料地址作为文本列在各实验下方。

| 方向 | 点题名直接实验 |
| --- | --- |
| 起源与数系 | [计数与自然数](https://ochisakura-2002.github.io/mathtrail/#B01) · [算术与整数](https://ochisakura-2002.github.io/mathtrail/#B02) · [有理数与分数](https://ochisakura-2002.github.io/mathtrail/#B03) · [实数与无理数](https://ochisakura-2002.github.io/mathtrail/#B04) · [圆周率与多边形](https://ochisakura-2002.github.io/mathtrail/#B05) · [自然常数与指数增长](https://ochisakura-2002.github.io/mathtrail/#B06) · [数学符号与方程](https://ochisakura-2002.github.io/mathtrail/#B07) · [基数与无穷](https://ochisakura-2002.github.io/mathtrail/#B08) |
| 结构与代数 | [数论](https://ochisakura-2002.github.io/mathtrail/#B09) · [组合数学](https://ochisakura-2002.github.io/mathtrail/#B10) · [分拆理论](https://ochisakura-2002.github.io/mathtrail/#B11) · [图论与树](https://ochisakura-2002.github.io/mathtrail/#B12) · [序理论](https://ochisakura-2002.github.io/mathtrail/#B13) · [抽象代数与方程](https://ochisakura-2002.github.io/mathtrail/#B14) · [群论与置换](https://ochisakura-2002.github.io/mathtrail/#B15) · [线性代数](https://ochisakura-2002.github.io/mathtrail/#B16) |
| 空间与形状 | [几何学](https://ochisakura-2002.github.io/mathtrail/#B17) · [三角学](https://ochisakura-2002.github.io/mathtrail/#B18) · [拓扑学](https://ochisakura-2002.github.io/mathtrail/#B19) · [曲面、亏格与欧拉示性数](https://ochisakura-2002.github.io/mathtrail/#B20) · [测度论](https://ochisakura-2002.github.io/mathtrail/#B21) · [微分几何](https://ochisakura-2002.github.io/mathtrail/#B22) · [分形几何](https://ochisakura-2002.github.io/mathtrail/#B23) |
| 变化与分析 | [微分与斜率](https://ochisakura-2002.github.io/mathtrail/#B24) · [积分与累计](https://ochisakura-2002.github.io/mathtrail/#B25) · [微积分基本定理](https://ochisakura-2002.github.io/mathtrail/#B26) · [微分方程](https://ochisakura-2002.github.io/mathtrail/#B27) · [向量微积分](https://ochisakura-2002.github.io/mathtrail/#B28) · [动力系统](https://ochisakura-2002.github.io/mathtrail/#B29) · [混沌理论](https://ochisakura-2002.github.io/mathtrail/#B30) · [复分析](https://ochisakura-2002.github.io/mathtrail/#B31) |
| 复数与物理 | [复数](https://ochisakura-2002.github.io/mathtrail/#B32) · [欧拉公式与欧拉恒等式](https://ochisakura-2002.github.io/mathtrail/#B33) · [四元数](https://ochisakura-2002.github.io/mathtrail/#B34) · [八元数](https://ochisakura-2002.github.io/mathtrail/#B35) · [复势与圆柱绕流](https://ochisakura-2002.github.io/mathtrail/#B36) · [流体动力学](https://ochisakura-2002.github.io/mathtrail/#B37) · [数学物理与理论物理](https://ochisakura-2002.github.io/mathtrail/#B38) |
| 建模与决策 | [数学化学](https://ochisakura-2002.github.io/mathtrail/#B39) · [生物数学](https://ochisakura-2002.github.io/mathtrail/#B40) · [工程学与控制理论](https://ochisakura-2002.github.io/mathtrail/#B41) · [数值分析](https://ochisakura-2002.github.io/mathtrail/#B42) · [蒙特卡洛估计](https://ochisakura-2002.github.io/mathtrail/#B43) · [博弈论](https://ochisakura-2002.github.io/mathtrail/#B44) · [数学经济学](https://ochisakura-2002.github.io/mathtrail/#B45) · [概率论与贝叶斯公式](https://ochisakura-2002.github.io/mathtrail/#B46) · [统计学](https://ochisakura-2002.github.io/mathtrail/#B47) · [金融数学](https://ochisakura-2002.github.io/mathtrail/#B48) · [优化](https://ochisakura-2002.github.io/mathtrail/#B49) |
| 计算与学习 | [计算机科学与算法](https://ochisakura-2002.github.io/mathtrail/#B50) · [计算理论与图灵机](https://ochisakura-2002.github.io/mathtrail/#B51) · [计算复杂性理论](https://ochisakura-2002.github.io/mathtrail/#B52) · [机器学习](https://ochisakura-2002.github.io/mathtrail/#B53) · [神经网络与非线性分类](https://ochisakura-2002.github.io/mathtrail/#B54) · [密码学与公钥通信](https://ochisakura-2002.github.io/mathtrail/#B55) |
| 数学基础 | [数学基础与公理系统](https://ochisakura-2002.github.io/mathtrail/#B56) · [数理逻辑](https://ochisakura-2002.github.io/mathtrail/#B57) · [集合论](https://ochisakura-2002.github.io/mathtrail/#B58) · [范畴论](https://ochisakura-2002.github.io/mathtrail/#B59) · [哥德尔不完备定理](https://ochisakura-2002.github.io/mathtrail/#B60) |

### 从同一个问题穿过不同分支

- [三种方法估计 π](https://ochisakura-2002.github.io/mathtrail/#trail1)　对比内外接多边形、矩形积分与随机投点，区分确定的界和重复实验的波动。
- [从复数到绕流](https://ochisakura-2002.github.io/mathtrail/#trail2)　把旋转写成复指数，再用复势画出绕过圆柱的流线。对比两块平板间的黏性流动。
- [一个孔怎么数](https://ochisakura-2002.github.io/mathtrail/#trail3)　观察扭转、网格细分和开孔对边界与欧拉示性数的影响。
- [误差怎样放大](https://ochisakura-2002.github.io/mathtrail/#trail4)　从斜率、方程和增长规律走到初值敏感性。
- [机器怎样分类](https://ochisakura-2002.github.io/mathtrail/#trail5)　从线性映射、约束和分类边界走到双单元神经网络。
- [能证明，能计算？](https://ochisakura-2002.github.io/mathtrail/#trail6)　分别讨论证明、可计算性和计算所需资源。

### 读图时注意什么

把小模型的结论推广出去之前，先检查假设。比如有限次搜索没有找到证明，与形式理论中的不可证性有区别，参见 [Stanford Encyclopedia of Philosophy 的哥德尔不完备定理条目](https://plato.stanford.edu/entries/goedel-incompleteness/index.html)。比较枚举和核验的工作量也无法解决 [Clay Mathematics Institute 的 P 与 NP 问题](https://www.claymath.org/millennium/p-vs-np/)。复势实验可对照 [NJIT 复变函数讲义的圆柱绕流例题](https://web.njit.edu/~matveev/Courses/M756_F13/Conformal.pdf#page=99)，微积分实验可对照 [OpenStax 的微积分基本定理](https://openstax.org/books/calculus-volume-1/pages/5-3-the-fundamental-theorem-of-calculus)。

## 从哪里开始

1. 在全景图里点一个章节，打开小节的推演。手机窄屏会先进入阅读页，点「地图」即可返回全景。
2. 点「模型」→「模型目录」→「连续工作台」，搜索模型名、概念或节号。调整滑杆，拖动三维图，逐个切换阶段。
3. 下次打开，点「继续上次」或手机上的「续学」。想比较两个条件时，先「记一组参数」，试完新条件再点「取回」。

## 数学探究

第 22 版的 16 个进阶互动专题，分成 64 站，分别接入原来 59 章里的 81 个小节。在分支地图点「进阶探究」。也可以从相关正文进入，或在专题目录里搜节号、关键词和 M 编号。

| 分支 | 可以操作的四个专题 |
| --- | --- |
| 计数与概率 | M01 铺砖与连分数 · M02 格点路与卡塔兰数 · M03 波利亚罐 · M04 随机游走与离散调和 |
| 几何与拓扑 | M05 欧拉线与九点圆 · M06 圆反演 · M07 球面角盈与平行移动 · M08 四个点的持久条码 |
| 代数与组合 | M09 置换与杨表 · M10 矩阵树定理 · M11 热带多项式 · M12 极点、极线与射影对偶 |
| 分析与极限 | M13 康托阶梯 · M14 费耶尔平均 · M15 圆盘自同构与双曲距离 · M16 分位配对与位移插值 |

**可以先试 M08。** 保持底边为 4、高为 3、上边不偏移。把距离阈值调到 4，四条边合围。点「固定对照」，再把阈值调到 5。看看为什么图上的闭路变多，填入三角形以后，原先的孔却消失了。

每个专题都可以直接操作图形、选择自动演示的变量、切换速度和保存对照。四站共用一组参数。每站有推导和验证任务，专题末尾还有一道「先猜再验证」。选完答案可查看解释，点「用题中参数验证」会带你去相应的一站，点「返回原实验」即可撤回这次带入。

专题下方列有相关小节和书目。铺砖示例可延伸阅读 [Ron Knott 的连分数教程](https://r-knott.surrey.ac.uk/fibonacci/CFintro.html)，波利亚罐的概率推导可查阅 [Kyle Siegrist 的概率教材](https://www.randomservices.org/random/urn/Polya.html)。使用互动内容无需打开这些链接。

## 试一条小节串讲

打开「模型目录」里的「小节串讲」，搜 **49.1**，进入「两条直线的交点」。

1. 在 49.1 调整第二行的系数增量 d 和右端差 b。先用 d = 1、b = 1 找到交点。
2. 切换到 49.2，点「读新约束」。第二行减去第一行的两倍后只剩 dy = b。点「对照上一站」，检查交点有没有移动。
3. 在 49.3 把 d 调成 0，先保留 b = 1，再把 b 调成 0。两条线从平行变成重合。试着解释为什么刚才没有解，现在却有无穷多个解。

第 21 版加入的 229 条串讲，复用正文和已有模型。183 条可以跨节调节同一含义的量，滑杆范围或步长不同时会标明各节实际取值。其余 46 条保留各节自己的参数，沿同一个问题逐步比较。点「固定这幅图」可对照调参前后，「对照上一站」可查看上次离开前的图形。首次直接跳到中间一站时，上一站显示当前条件下的结论。

在带有「带入本节参数」的正文图解里，可以把当前参数和推演位置送进工作台。调整后点「把参数带回」即可回到正文核对。普通模型入口保留上次实验，点击「恢复默认」可以重置当前工作台。

## 沿着问题找路线

| 可以动手研究的问题 | 建议入口 |
| --- | --- |
| 同一个整数换几种分组，余数能说明什么？ | 整数的分组档案，6.3 → 6.1 → 6.2 → 6.4 |
| 奇次谐波越加越多，跳点附近会发生什么？ | 周期波的拆分与核对，77.4 → 77.5 → 77.7 → 77.6 |
| 同一组输入和权重，怎样决定梯度方向？ | 一个神经元的训练回路，118.1 → 118.2 → 118.3 → 118.4 |
| 同一段轨迹增加负载后，末端还跟得上吗？ | 机械臂工作台，133.3 → 136.3 → 135.4 → 138.4 → 任务评估 |
| 只保留少量系数，曲线还能还原到什么程度？ | 把弧线压成几个数，212.2 → 216.1 → 216.2 |
| 两个频率不同的信号，为什么会留下相同的样本？ | 同一个衰减脉冲，73.1 → 78.1 → 80.2 → 79.2 |
| 两种介质之间，最短的路线也是最快的吗？ | 一道界面与两段路，88.2 → 295.1 |
| 有限矩阵能展示无限维空间的哪些性质？ | 空位与指标工作台，287.1 → 287.2 → 288.1 |

## 本机进度

- 支持存储时，条件实验、分支实验和数学探究的参数、站点和固定对照，以及原工作台的参数、播放位置、视角、实验记录和最近阅读位置都留在本机。点击工作台上方的保存状态，可以暂停自动保存或清除全部进度。「恢复默认」只影响当前工作台。
- 网页没有账号系统、分析脚本或进度上传功能。访问在线版时，页面由 GitHub Pages 提供。不同浏览器、不同设备、本地文件、在线版与安卓应用之间不会同步。
- 私密浏览、禁用存储、换文件路径或清除浏览数据都可能影响续学。页面显示「仅本次有效」时，请先检查浏览器设置。

## 网页源码

[docs/index.html](docs/index.html) 是可直接使用的单文件网页，内含正文、数学字体、图解和交互脚本。下载时请使用文件页面的下载按钮，将文件保存在固定位置并用现代浏览器打开。部分聊天应用的文件预览会限制脚本。兼容阅读可以展开 60 个实验的文字与初始图形，操作参数时请用浏览器直接打开。

[docs/mathtrail.css](docs/mathtrail.css) 与页面内嵌样式一致。修改样式时需要同步替换 HTML 的 style 内容。无需外部资源、依赖安装或本地服务器。发布分支为 main，Pages 目录为 docs。

模型用于辅助理解，截断计算、有限例子和简化的工程模型各有适用范围。参考资料列在学习手册与工作台说明中。KaTeX 0.16.22 及其授权声明保留在网页源文件内。

