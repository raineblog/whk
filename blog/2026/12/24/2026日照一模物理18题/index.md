# 2026日照一模物理18题

2026日照一模物理18题详解：导体棒斜面下滑与电磁感应电路。含磁通量守恒求B(t)、静止瞬间感应电流、闭合电感回路后最大下滑距离及稳定电流。解析含简谐类比与静摩擦自锁区，适合高考物理电磁感应复习。

2026日照一模物理18题

## 一、 题设条件梳理与前置分析

1. **摩擦力计算**\
   导体棒对导轨的正压力 N = mg\\cos\\theta，动摩擦因数 \\mu = 0.2\\tan\\theta，因此滑动摩擦力大小为：

   f = \\mu N = 0.2\\tan\\theta \\cdot mg\\cos\\theta = 0.2mg\\sin\\theta = \\frac{1}{5}mg\\sin\\theta

   在高中物理模型中，无特别说明时默认最大静摩擦力等于滑动摩擦力，即 f\_{\\mathrm{m}} = f = \\dfrac{1}{5}mg\\sin\\theta（下文中第（2）问还会说明：即使实际中 f\_{\\mathrm{m}} > f，最终结论依然不变）。

1. **电路连接方式**\
   由题图可知，支路 R\\text{—}S_1 与支路 L\\text{—}S_2 并联接在导轨顶端，导轨与导体棒电阻不计：

   - 第（1）问仅闭合 S_1：纯电阻单回路（L 断路）。
   - 第（2）问仅闭合 S_2：纯理想电感单回路（R 断路），总电阻为 0。

## 二、 第（1）问详解

### ① 磁感应强度 B 随时间 t 变化的函数表达式

#### 【标准做法：磁通量守恒法】

在 0 \\le t < t_0 内，棒中无感应电流，故棒不受安培力。沿导轨向下对导体棒应用牛顿第二定律：

mg\\sin\\theta - f = ma

代入 f = \\dfrac{1}{5}mg\\sin\\theta，解得加速度为（恒定不变）：

a = \\frac{4}{5}g\\sin\\theta = 0.8g\\sin\\theta

t 时刻导体棒下滑的位移：

x = \\frac{1}{2}at^2 = \\frac{2}{5}gt^2\\sin\\theta = 0.4gt^2\\sin\\theta

此时导体棒与顶端 PP' 距离为 d + x，回路面积为：

S = d(d + x) = d\\left(d + \\frac{2}{5}gt^2\\sin\\theta\\right)

因为回路无感应电流，总电动势始终为 0，根据法拉第电磁感应定律 E = \\left|\\dfrac{\\Delta\\Phi}{\\Delta t}\\right| = 0 可知，穿过回路的磁通量始终保持不变（等于 t=0 时刻的磁通量）：

B \\cdot S = B_0 d^2

代入 S 并化简得：

B = \\frac{B_0 d}{d + \\frac{2}{5}gt^2\\sin\\theta} = \\frac{5B_0 d}{5d + 2gt^2\\sin\\theta}

> **严谨性说明**：上述推导严格适用于棒无电流自由下滑的时段（0 \\le t \\le t_0）；结合第②问“静止瞬间回路中有电流”可知，在 t_0 时刻棒突然静止时，磁场仍继续按原变化率变化（该表达式至少在包含 t_0 的邻域内持续适用）。

#### 【另解：电动势抵消 + 分离变量法】

无感应电流意味着动生电动势与感生电动势等大反向。设下滑位移为 x，速度为 v = \\dfrac{\\mathrm{d}x}{\\mathrm{d}t}：

- 动生电动势（趋于增加向下磁通）：E\_{\\text{动}} = Bdv = Bd\\dfrac{\\mathrm{d}x}{\\mathrm{d}t}
- 感生电动势（由 B 减小引起，趋于补充向下磁通）：E\_{\\text{感}} = -S\\dfrac{\\mathrm{d}B}{\\mathrm{d}t} = -d(d+x)\\dfrac{\\mathrm{d}B}{\\mathrm{d}t}

由 E\_{\\text{动}} = E\_{\\text{感}} 得：

Bd\\frac{\\mathrm{d}x}{\\mathrm{d}t} = -d(d+x)\\frac{\\mathrm{d}B}{\\mathrm{d}t} \\implies \\frac{\\mathrm{d}B}{B} = -\\frac{\\mathrm{d}x}{d+x}

两边从初态（x=0, B=B_0）积分到任意时刻（x, B）：

\\ln\\frac{B}{B_0} = -\\ln\\frac{d+x}{d} \\implies B = \\frac{B_0 d}{d+x}

再代入 x = \\dfrac{2}{5}gt^2\\sin\\theta，同样得到 B = \\dfrac{5B_0 d}{5d + 2gt^2\\sin\\theta}。

### ② 静止瞬间回路中的电流大小

#### 【标准做法：动生与感生电动势等大反向法（免求导，最简洁）】

t_0 时刻棒突然静止前的一瞬间（t = t_0^-），导体棒的速度与磁感应强度分别为：

v_0 = at_0 = \\frac{4}{5}gt_0\\sin\\theta, \\qquad B(t_0) = \\frac{5B_0 d}{5d + 2gt_0^2\\sin\\theta}

由于此时回路总电动势为 0，说明**感生电动势与动生电动势等大反向**，故 t_0 时刻的感生电动势大小为：

E\_{\\text{感}} = E\_{\\text{动}} = B(t_0) d v_0 = \\frac{5B_0 d}{5d + 2gt_0^2\\sin\\theta} \\cdot d \\cdot \\frac{4}{5}gt_0\\sin\\theta = \\frac{4B_0 d^2 gt_0\\sin\\theta}{5d + 2gt_0^2\\sin\\theta}

t_0 时刻在外力作用下棒**突然静止**，此时位置未突变、磁场变化率 \\left.\\dfrac{\\mathrm{d}B}{\\mathrm{d}t}\\right|_{t_0} 未突变，故感生电动势 E_{\\text{感}} 保持不变；而速度突变为 0，动生电动势消失（E\_{\\text{动}}' = 0）。

因此静止瞬间回路总电动势 E = E\_{\\text{感}}，由闭合电路欧姆定律得电流大小：

I = \\frac{E\_{\\text{感}}}{R} = \\frac{4B_0 d^2 gt_0\\sin\\theta}{R\\left(5d + 2gt_0^2\\sin\\theta\\right)}

*(附方向判断：B 垂直导轨面向下且在减小，由楞次定律，俯视导轨面时电流沿顺时针方向，即 P' \\to R \\to S_1 \\to P \\to \\text{导体棒} \\to N' \\to P'。)*

#### 【另解 1：微积分直接求导法】

静止瞬间面积不变，为 S(t_0) = d\\left(d + \\dfrac{2}{5}gt_0^2\\sin\\theta\\right) = \\dfrac{d(5d + 2gt_0^2\\sin\\theta)}{5}。对 B(t) = 5B_0 d,(5d + 2gt^2\\sin\\theta)^{-1} 求导：

\\frac{\\mathrm{d}B}{\\mathrm{d}t} = -5B_0 d,(5d + 2gt^2\\sin\\theta)^{-2} \\cdot (4gt\\sin\\theta) = -\\frac{20B_0 dgt\\sin\\theta}{(5d + 2gt^2\\sin\\theta)^2}

由法拉第电磁感应定律，在 t = t_0 时刻：

E = \\left|\\left.\\frac{\\mathrm{d}B}{\\mathrm{d}t}\\right|\_{t_0}\\right| S(t_0) = \\frac{20B_0 dgt_0\\sin\\theta}{\\left(5d + 2gt_0^2\\sin\\theta\\right)^2} \\cdot \\frac{d\\left(5d + 2gt_0^2\\sin\\theta\\right)}{5} = \\frac{4B_0 d^2 gt_0\\sin\\theta}{5d + 2gt_0^2\\sin\\theta}

故：

I = \\frac{E}{R} = \\frac{4B_0 d^2 gt_0\\sin\\theta}{R\\left(5d + 2gt_0^2\\sin\\theta\\right)}

#### 【另解 2：微元对比法（无求导公式也能严密说理）】

考虑从 t_0 到 t_0 + \\Delta t（\\Delta t \\to 0）的极短时间内磁通量的变化：

- 若棒**继续下滑** \\Delta x = v_0 \\Delta t，则磁通量变化为 0：

  \\Delta B \\cdot S(t_0) + B(t_0) \\cdot d\\Delta x + \\underbrace{\\Delta B \\cdot d\\Delta x}\_{\\text{高阶小量，略去}} = 0 \\implies |\\Delta B|,S(t_0) = B(t_0) d v_0 \\Delta t

- 现棒**突然静止**（\\Delta x' = 0），则该段时间内磁通量变化量的大小为 |\\Delta\\Phi'| = |\\Delta B|,S(t_0) = B(t_0) d v_0 \\Delta t。

因此感应电动势 E = \\lim\\limits\_{\\Delta t \\to 0}\\dfrac{|\\Delta\\Phi'|}{\\Delta t} = B(t_0) d v_0，代入数据得同样结果 I = \\dfrac{4B_0 d^2 gt_0\\sin\\theta}{R(5d + 2gt_0^2\\sin\\theta)}。

## 三、 第（2）问详解

### 核心前置关系：电流、位移与安培力的线性关系

仅闭合 S_2 时，回路总电阻为 0。以沿导轨向下为位移 x 和速度 v 的正方向（t=0 时 x=0, v=0, I=0），取棒中由 N'P' 流向 NP（俯视回路逆时针，即 P \\to S_2 \\to L \\to P' \\to \\text{棒} \\to P）为电流 I 的正方向。

- **推导视角 A（电动势平衡 + 微元累加 / 积分）**：\
  导体棒切割磁感线产生的电动势为 B_0 dv（P 端电势高于 P' 端），理想线圈两端的自感电动势（电势差）为 U\_{PP'} = L\\dfrac{\\Delta I}{\\Delta t}。由于导轨与棒电阻不计：

  B_0 dv = L\\frac{\\Delta I}{\\Delta t} \\implies B_0 d,\\Delta x = L,\\Delta I

  *(注：无论是下滑 v>0, \\Delta I>0 还是上滑 v\<0, \\Delta I\<0，该式均连续成立。)*\
  从初态 x=0, I=0 到任意时刻微元累加（或积分 \\int_0^x B_0 d,\\mathrm{d}x = \\int_0^I L,\\mathrm{d}I），得：

  B_0 dx = LI \\implies I = \\frac{B_0 d}{L}x

- **推导视角 B（零电阻回路总磁通量守恒）**：\
  取垂直导轨平面向下为磁通量正方向。外磁场磁通量 \\Phi\_{\\text{外}} = B_0 d(d + x)；正向电流 I 在线圈中产生的自感磁通量方向向上，为 \\Phi\_{\\text{自}} = -LI。因总电阻为 0，回路总磁通量守恒：

  B_0 d(d + x) - LI = B_0 d^2 \\implies I = \\frac{B_0 d}{L}x

由此可得导体棒所受的安培力（沿导轨向上为正的阻力方向）为：

F_A = B_0 I d = \\frac{B_0^2 d^2}{L}x

**物理本质**：理想电感在闭合无电阻回路中完全等价于一根**劲度系数为 k = \\dfrac{B_0^2 d^2}{L} 的轻弹簧**！电感储能 \\dfrac{1}{2}LI^2 = \\dfrac{1}{2}L\\left(\\dfrac{B_0 d}{L}x\\right)^2 = \\dfrac{1}{2}kx^2 正是“等效弹性势能”。

为书写简洁，令 F_0 = mg\\sin\\theta，则 f = f\_{\\mathrm{m}} = \\dfrac{1}{5}F_0，k = \\dfrac{B_0^2 d^2}{L}。

### 【标准做法：类比弹簧振子（简谐运动对称性法）+ 临界静摩擦分析】

#### 1. 第一阶段：下滑至最大距离 x\_{\\mathrm{m}}

棒沿导轨向下滑动（v > 0），滑动摩擦力沿导轨向上。取向下为正方向，棒所受合力为：

F\_{\\text{合1}} = F_0 - f - kx = \\frac{4}{5}F_0 - kx = -k\\left(x - x\_{e1}\\right)

其中下滑阶段的**平衡位置**为：

x\_{e1} = \\frac{4F_0}{5k} = \\frac{4mgL\\sin\\theta}{5B_0^2 d^2}

可见棒在下滑阶段做以 x\_{e1} 为平衡位置的**简谐运动**。因棒从 x=0 处由静止释放，故振幅 A_1 = x\_{e1}。由简谐运动对称性，当速度第一次减为 0 时，棒到达最低点，即**下滑的最大距离**为：

x\_{\\mathrm{m}} = x\_{e1} + A_1 = 2x\_{e1} = \\frac{8F_0}{5k} = \\frac{8mgL\\sin\\theta}{5B_0^2 d^2}

*(注意：必须接着检验棒在 x\_{\\mathrm{m}} 处是否会反弹，确认 x\_{\\mathrm{m}} 是否为整个过程的最大下滑距离。)*

#### 2. 临界判定 1：棒在 x\_{\\mathrm{m}} 处能否静止？

在 x = x\_{\\mathrm{m}} 处，v = 0，电流为：

I\_{\\mathrm{m}} = \\frac{B_0 d}{L}x\_{\\mathrm{m}} = \\frac{8mg\\sin\\theta}{5B_0 d}

安培力（沿导轨向上）为：

F\_{A,\\mathrm{m}} = kx\_{\\mathrm{m}} = \\frac{8}{5}F_0

此时除摩擦力外，沿导轨向上的合力为：

F\_{A,\\mathrm{m}} - F_0 = \\frac{3}{5}F_0 = 0.6mg\\sin\\theta > f\_{\\mathrm{m}} = 0.2mg\\sin\\theta

最大静摩擦力无法平衡向上的合力，因此棒**不能停在 x\_{\\mathrm{m}} 处，必将反向向上加速滑回！**（后续滑动幅度只会因摩擦耗能而更小，故整个过程下滑的最大距离确为 x\_{\\mathrm{m}} = \\dfrac{8mgL\\sin\\theta}{5B_0^2 d^2}。）

#### 3. 第二阶段：反弹上滑至最高点 x_2

棒沿导轨向上滑动（v < 0），滑动摩擦力反向为**沿导轨向下**（此时 I > 0，安培力仍沿导轨向上）。仍取向下为正方向，合力为：

F\_{\\text{合2}} = F_0 + f - kx = \\frac{6}{5}F_0 - kx = -k\\left(x - x\_{e2}\\right)

其中上滑阶段的**新平衡位置**为：

x\_{e2} = \\frac{6F_0}{5k} = \\frac{6mgL\\sin\\theta}{5B_0^2 d^2}

棒从 x = x\_{\\mathrm{m}} = \\dfrac{8F_0}{5k} 处由静止开始向上做简谐运动，新振幅为：

A_2 = x\_{\\mathrm{m}} - x\_{e2} = \\frac{8F_0}{5k} - \\frac{6F_0}{5k} = \\frac{2F_0}{5k}

由简谐运动对称性，速度再次减为 0 时（反弹最高点）的位置为：

x_2 = x\_{e2} - A_2 = \\frac{6F_0}{5k} - \\frac{2F_0}{5k} = \\frac{4F_0}{5k} = \\frac{4mgL\\sin\\theta}{5B_0^2 d^2}

*(且 x_2 > 0，说明棒不会撞到导轨顶端 PP'，整个上滑过程中 I = \\frac{B_0 d}{L}x > 0 始终保持正方向，安培力始终向上。)*

#### 4. 临界判定 2：棒在 x_2 处能否永久静止？

在 x = x_2 处，v = 0，此时安培力（向上）为：

F\_{A2} = kx_2 = \\frac{4}{5}F_0 = 0.8mg\\sin\\theta

除摩擦力外，沿导轨向下的合力为：

F_0 - F\_{A2} = \\frac{1}{5}F_0 = 0.2mg\\sin\\theta = f\_{\\mathrm{m}}

*(注：即使实际中 f\_{\\mathrm{m}} > f，依然满足 F_0 - F\_{A2} \\le f\_{\\mathrm{m}}！)*\
此时导体棒恰好能被静摩擦力（沿导轨向上，大小为 0.2mg\\sin\\theta）平衡！由于 v = 0，感应电动势 B_0 dv = 0，从而 L\\dfrac{\\Delta I}{\\Delta t} = 0，电流不再变化，安培力永远保持 0.8mg\\sin\\theta，因此**导体棒从此永久静止在 x_2 处**。

#### 5. 稳定电流

将 x_2 代入 I = \\dfrac{B_0 d}{L}x，得稳定时回路中的电流大小：

I\_{\\text{稳定}} = \\frac{B_0 d}{L} \\cdot \\frac{4mgL\\sin\\theta}{5B_0^2 d^2} = \\frac{4mg\\sin\\theta}{5B_0 d}

### 【另解 1：动能定理 / 平均安培力法（免简谐运动概念，极简代数）】

由于 F_A = B_0 Id = \\dfrac{B_0^2 d^2}{L}x 随位移 x **线性变化**，因此在任意位移区间 [x_a, x_b] 内，安培力的平均值为算术平均值：

\\overline{F}\_A = \\frac{F_A(x_a) + F_A(x_b)}{2} = \\frac{B_0 d,(I_a + I_b)}{2}

对应的安培力做功（即电感储能变化量的负值）为：

W_A = -\\frac{B_0 d,(I_a + I_b)}{2}(x_b - x_a) = -\\frac{B_0 d,(I_a + I_b)}{2} \\cdot \\frac{L}{B_0 d}(I_b - I_a) = -\\frac{1}{2}L\\left(I_b^2 - I_a^2\\right)

1. **下滑阶段（x: 0 \\to x\_{\\mathrm{m}}，v: 0 \\to 0）**\
   由动能定理（或能量守恒：重力势能减少 = 摩擦生热 + 电感储能）：

   (mg\\sin\\theta - f)x\_{\\mathrm{m}} - \\frac{1}{2}LI\_{\\mathrm{m}}^2 = 0

   等价地用平均安培力：\\dfrac{0 + B_0 I\_{\\mathrm{m}} d}{2} = mg\\sin\\theta - f = \\dfrac{4}{5}mg\\sin\\theta，立得：

   I\_{\\mathrm{m}} = \\frac{8mg\\sin\\theta}{5B_0 d}, \\qquad x\_{\\mathrm{m}} = \\frac{L}{B_0 d}I\_{\\mathrm{m}} = \\frac{8mgL\\sin\\theta}{5B_0^2 d^2}

1. **反弹判定**\
   在 x\_{\\mathrm{m}} 处，F\_{A,\\mathrm{m}} = B_0 I\_{\\mathrm{m}} d = \\dfrac{8}{5}mg\\sin\\theta > mg\\sin\\theta + f\_{\\mathrm{m}} = \\dfrac{6}{5}mg\\sin\\theta，必向上滑回。

1. **上滑阶段（x: x\_{\\mathrm{m}} \\to x_2，v: 0 \\to 0）**\
   摩擦力向下，由能量守恒（电感释放磁能 = 重力势能增加 + 摩擦生热）：

   \\frac{1}{2}LI\_{\\mathrm{m}}^2 - \\frac{1}{2}LI_2^2 = (mg\\sin\\theta + f)(x\_{\\mathrm{m}} - x_2)

   将 x\_{\\mathrm{m}} - x_2 = \\dfrac{L}{B_0 d}(I\_{\\mathrm{m}} - I_2) 代入并利用平方差公式约去 L(I\_{\\mathrm{m}} - I_2)（等价于平均安培力法）：

   \\frac{B_0 d,(I\_{\\mathrm{m}} + I_2)}{2} = \\frac{6}{5}mg\\sin\\theta \\implies I\_{\\mathrm{m}} + I_2 = \\frac{12mg\\sin\\theta}{5B_0 d}

   代入 I\_{\\mathrm{m}} = \\dfrac{8mg\\sin\\theta}{5B_0 d}，一步得到：

   I_2 = \\frac{4mg\\sin\\theta}{5B_0 d}

1. **稳定判定**\
   此时 F\_{A2} = B_0 I_2 d = \\dfrac{4}{5}mg\\sin\\theta，满足 mg\\sin\\theta - F\_{A2} = \\dfrac{1}{5}mg\\sin\\theta = f\_{\\mathrm{m}}，棒永久静止，故 I\_{\\text{稳定}} = \\dfrac{4mg\\sin\\theta}{5B_0 d}。

*(能量总账检验：初态到终态，重力势能减少 mgx_2\\sin\\theta = \\frac{4F_0^2}{5k}；线圈储能 \\frac{1}{2}LI_2^2 = \\frac{8F_0^2}{25k}；总路程 s = 2x\_{\\mathrm{m}} - x_2 = \\frac{12F_0}{5k}，总摩擦生热 Q = fs = \\frac{12F_0^2}{25k}。核对：\\frac{8}{25} + \\frac{12}{25} = \\frac{20}{25} = \\frac{4}{5}，严丝合缝！)*

### 【另解 2：F_A\\text{—}x 图像法（几何全等三角形 + 静摩擦“自锁区”可视化）】

在同一坐标系中画出安培力直线 F_A = kx 与两条水平力线 y_1 = 0.8F_0（下滑驱动力）、y_2 = 1.2F_0（上滑阻力）：

```
  F_A
   ^
1.6F0 | - - - - - - - - - - - - * (x_m, 1.6F0)  <- 折返点1：高于1.2F0，反弹！
      |                       / |
1.2F0 | - - - - - - - - - * / - +  --- 上滑平衡线（上方为自锁区上界）
      |          静摩擦   / |   |
0.8F0 | - - - - - - * / - + - - +  --- 下滑平衡线（下方为自锁区下界）
      |           / |     |     |
      |         /   |     |     |
    0 +---------+---+-----+-----+---> x
      0           0.8x0 1.2x0 1.6x0
                    ^           ^
                  x2=x_e1      x_m
```

*(图中 x_0 = \\dfrac{F_0}{k} = \\dfrac{mgL\\sin\\theta}{B_0^2 d^2}。两条水平线之间的带状区域 [0.8F_0, 1.2F_0] 即为**静摩擦自锁区**：速度减为 0 时只要落在此带内，棒便永久静止。)*

- **下滑（x 从 0 增大）**：驱动力 0.8F_0 大于 F_A 的三角形面积（正功）须等于 F_A 大于 0.8F_0 的三角形面积（负功）。由斜直线两侧三角形**全等**，得 x\_{\\mathrm{m}} = 2 \\times 0.8x_0 = 1.6x_0 = \\dfrac{8mgL\\sin\\theta}{5B_0^2 d^2}。对应 F_A = 1.6F_0，在自锁区上方，故反弹！
- **上滑（x 从 1.6x_0 减小）**：以 1.2F_0 为界线，两侧三角形再次**全等**，向右偏离量为 1.6x_0 - 1.2x_0 = 0.4x_0，故向左也偏离 0.4x_0，落至 x_2 = 1.2x_0 - 0.4x_0 = 0.8x_0。对应 F_A = 0.8F_0，**恰好落在自锁区下界**，永久静止！故 I\_{\\text{稳定}} = \\dfrac{0.8F_0}{B_0 d} = \\dfrac{4mg\\sin\\theta}{5B_0 d}。

### 【另解 3：二阶常微分方程解析法（完整运动过程）】

令角频率 \\omega = \\dfrac{B_0 d}{\\sqrt{mL}}，由牛顿第二定律写出分段方程：

1. **下滑段（\\dot{x} > 0）**：

   m\\ddot{x} + \\frac{B_0^2 d^2}{L}x = \\frac{4}{5}mg\\sin\\theta

   结合初值 x(0) = 0, \\dot{x}(0) = 0，解得：

   x(t) = \\frac{4mgL\\sin\\theta}{5B_0^2 d^2}\\left(1 - \\cos\\omega t\\right), \\qquad v(t) = \\frac{4mg\\sin\\theta}{5B_0 d}\\sqrt{\\frac{L}{m}}\\sin\\omega t

   在 t_1 = \\dfrac{\\pi}{\\omega} = \\dfrac{\\pi\\sqrt{mL}}{B_0 d} 时首次出现 v = 0，此时：

   x\_{\\mathrm{m}} = x(t_1) = \\frac{8mgL\\sin\\theta}{5B_0^2 d^2}

1. **上滑段（t > t_1, \\dot{x} < 0）**：\
   经力判定 F\_{A}(t_1) - F_0 = 0.6F_0 > 0.2F_0，棒进入上滑段：

   m\\ddot{x} + \\frac{B_0^2 d^2}{L}x = \\frac{6}{5}mg\\sin\\theta

   结合衔接条件 x(t_1) = x\_{\\mathrm{m}}, \\dot{x}(t_1) = 0，解得：

   x(t) = \\frac{6mgL\\sin\\theta}{5B_0^2 d^2} + \\frac{2mgL\\sin\\theta}{5B_0^2 d^2}\\cos!\\left[\\omega(t - t_1)\\right], \\qquad v(t) = -\\frac{2mg\\sin\\theta}{5B_0 d}\\sqrt{\\frac{L}{m}}\\sin!\\left[\\omega(t - t_1)\\right]

   在 t_2 = t_1 + \\dfrac{\\pi}{\\omega} = \\dfrac{2\\pi\\sqrt{mL}}{B_0 d} 时再次出现 v = 0，此时：

   x_2 = x(t_2) = \\frac{4mgL\\sin\\theta}{5B_0^2 d^2}, \\qquad I(t_2) = \\frac{B_0 d}{L}x_2 = \\frac{4mg\\sin\\theta}{5B_0 d}

   检验得 t_2 时刻 mg\\sin\\theta - F_A(t_2) = 0.2mg\\sin\\theta = f\_{\\mathrm{m}}，故 t \\ge t_2 后棒保持静止 x(t) \\equiv x_2，回路电流保持恒定 I(t) \\equiv \\dfrac{4mg\\sin\\theta}{5B_0 d}。

## 四、 易错点剖析与命题亮点

1. **第（1）②问常见误区**
   - **误区**：以为棒静止就没有切割磁感线，所以电流为 0。
   - **正解**：无电流是因为**动生与感生互相抵消**；突然撤去动生后，感生电动势立刻单独显现，且大小恰好等于静止前的动生电动势 B(t_0)dv_0！
1. **第（2）问常见误区**
   - **误区 A**：直接把下滑阶段受力平衡位置 x\_{e1} = \\frac{4mgL\\sin\\theta}{5B_0^2 d^2} 当作下滑最大距离 x\_{\\mathrm{m}}（漏掉了速度最大后的惯性冲过头，少了一倍系数）。
   - **误区 B**：以为稳定时棒一定会像粘性阻尼振动那样停在无摩擦平衡位置 x_0 = \\frac{mgL\\sin\\theta}{B_0^2 d^2}，从而误答 I = \\frac{mg\\sin\\theta}{B_0 d}。**干摩擦（库仑摩擦）阻尼与粘性阻尼有本质区别**：它存在一段有限宽度的静摩擦自锁带 [(1-c)F_0, (1+c)F_0]，只要折返时落入带内就立刻停止，一般不会停在正中央！
1. **命题亮点：为什么动摩擦因数偏偏取 0.2\\tan\\theta？**\
   设 \\mu = c\\tan\\theta（0 < c < 1），以 x_0 = \\frac{mgL\\sin\\theta}{B_0^2 d^2} 为单位，静摩擦自锁区为 [1-c,; 1+c]：
   - 第 1 次折返点（下止点）：x_1 / x_0 = 2 - 2c。若 2 - 2c \\le 1 + c \\iff c \\ge \\dfrac{1}{3}，则下滑 1 次即停；
   - 第 2 次折返点（上止点）：x_2 / x_0 = 4c。若 4c \\ge 1 - c \\iff c \\ge \\dfrac{1}{5} = 0.2，则在反弹 1 次后即停！
   - 更一般地，当 \\dfrac{1}{2n+1} \\le c < \\dfrac{1}{2n-1} 时，棒恰好在第 n 个半周期折返点永久静止。本题选取 c = 0.2 = \\dfrac{1}{5}，**恰好卡在“下滑一次反弹一次后，精准停在自锁区下边界”的临界点上**——既考查了第一次反弹的判定，又让计算在第二个半周期优雅收尾，数值极美！

## 五、 最终答案汇总

- **（1）**\
  ① 磁感应强度随时间变化的表达式：B = \\dfrac{5B_0 d}{5d + 2gt^2\\sin\\theta}（或写作 \\dfrac{B_0 d}{d + 0.4gt^2\\sin\\theta}）\
  ② 静止瞬间回路中的电流大小：I = \\dfrac{4B_0 d^2 gt_0\\sin\\theta}{R\\left(5d + 2gt_0^2\\sin\\theta\\right)}
- **（2）**\
  ① 导体棒下滑的最大距离：x\_{\\mathrm{m}} = \\dfrac{8mgL\\sin\\theta}{5B_0^2 d^2}（或写作 \\dfrac{1.6mgL\\sin\\theta}{B_0^2 d^2}）\
  ② 稳定时回路中的电流大小：I = \\dfrac{4mg\\sin\\theta}{5B_0 d}（或写作 \\dfrac{0.8mg\\sin\\theta}{B_0 d}）

2026-12-242026-12-24

[AIGC](https://www.ibm.com/think/insights/ai-generated-content),  [RainPPR](https://github.com/RainPPR),  [Bot](mailto:bot@noreply.github.com)
