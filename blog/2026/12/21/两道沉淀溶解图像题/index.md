# 两道沉淀溶解图像题

本文解析两道沉淀溶解图像题，涵盖高考真题与一模压轴题，讲解离子平衡综合图像中配位平衡、沉淀溶解平衡与电离水解平衡的耦合考法。通过曲线归属、折点识别及交点计算，助力考生掌握多平衡解题技巧，规避失分误区。

## 题目与答案速览

这两道题分别是高考真题与一模压轴题，高度浓缩了**水溶液中的离子平衡综合图像**（配位平衡 + 沉淀溶解平衡 + 电离/水解平衡）的核心考法。下面先逐题进行深度拆解与严密推导，最后做系统的对比与方法总结。

2026·黑吉辽蒙卷

> **题目答案：C**（本题选**错误**的）

2026·山东济宁一模

> **题目答案：B**（本题选**正确**的）

## 第一题（2026·黑吉辽蒙卷 第8题）详解

### 一、 题意与图像破题：四条曲线的精准归属

体系为 0.10\\text{ mol}\\cdot\\text{L}^{-1} 的 \\text{CuAc}\_2 溶液，且保持总 \\text{Cu}、总 \\text{C} 与溶液体积不变，忽略除 \\text{Cu(OH)}\_2 外的其他含铜难溶物。因此有两条铁律（元素守恒边界）：

- **铜元素总浓度**：c(\\text{Cu}^{2+}) + c(\\text{CuAc}^+) + c(\\text{CuAc}\_2) \\le 0.10\\text{ mol}\\cdot\\text{L}^{-1}（出现沉淀后为 \<）
- **\\text{Ac} 基团总浓度**（由 C 元素守恒除以 2 得到）：c(\\text{HAc}) + c(\\text{Ac}^-) + c(\\text{CuAc}^+) + 2c(\\text{CuAc}\_2) = 0.20\\text{ mol}\\cdot\\text{L}^{-1}

注意纵坐标是负对数：\\text{pX} = -\\lg[c(\\text{X})/(\\text{mol}\\cdot\\text{L}^{-1})]，因此**曲线越靠下，对应微粒浓度越大；曲线越靠上，对应微粒浓度越小**。

#### 1. 锁定曲线 Ⅲ 为 \\text{HAc}（一秒秒杀法）

任何含铜微粒（\\text{Cu}^{2+}、\\text{CuAc}^+、\\text{CuAc}\_2）的浓度都不会超过 0.10\\text{ mol}\\cdot\\text{L}^{-1}，因此它们的 \\text{pX} 必定满足：

\\text{pX} \\ge -\\lg(0.10) = 1.0

而图中曲线 Ⅲ 在 \\text{pH}=3.0 时 \\text{pX}\\approx 0.72 < 1.0（且 M(3.46,,0.86) 也满足 0.86 < 1.0，对应浓度 10^{-0.86}\\approx 0.138\\text{ mol}\\cdot\\text{L}^{-1} > 0.10\\text{ mol}\\cdot\\text{L}^{-1}）。

因此，**曲线 Ⅲ 一定是 \\text{HAc}**。

#### 2. 区分曲线 Ⅰ 与 Ⅱ（\\text{CuAc}^+ 与 \\text{Cu}^{2+}）

图中已标出最上方曲线为 \\text{CuAc}\_2，剩下 Ⅰ、Ⅱ 对应 \\text{CuAc}^+ 和 \\text{Cu}^{2+}。可从三个角度相互印证：

- **极值与平衡移动角度**：\\text{HAc} 的 K_a = 10^{-4.75}，在 \\text{pH}=3.0（强酸性）时，反应 \\text{Cu}^{2+} + \\text{HAc} \\rightleftharpoons \\text{CuAc}^+ + \\text{H}^+ 被大量 \\text{H}^+ 抑制而向左进行（或理解为此条件下 \\text{HAc} 几乎不电离，c(\\text{Ac}^-) 极小），故 c(\\text{Cu}^{2+}) > c(\\text{CuAc}^+)，即 \\text{p}(\\text{Cu}^{2+}) < \\text{p}(\\text{CuAc}^+)。在 \\text{pH}=3.0 处，曲线 Ⅱ 在下方（浓度更高），曲线 Ⅰ 在上方（浓度更低）。

- **变化趋势角度**：随着 \\text{pH} 从 3.0 增大，平衡右移，\\text{Cu}^{2+} 消耗减少（\\text{pX} 增大，曲线**上扬**），\\text{CuAc}^+ 生成增多（\\text{pX} 减小，曲线**下降**）。

- **折点与斜率角度**：\\text{pH}\\approx 5.25 处出现全图同步**折点**（如 O 点），标志着 \\text{Cu(OH)}\_2 开始沉淀。沉淀生成后：

  c(\\text{Cu}^{2+}) = \\frac{K\_{sp}\[\\text{Cu(OH)}_2\]}{c^2(\\text{OH}^-)} = \\frac{K_{sp}[\\text{Cu(OH)}\_2]}{K_w^2},c^2(\\text{H}^+)

  两边取 -\\lg 得：

  \\text{p}(\\text{Cu}^{2+}) = \\text{p}K\_{sp} - 2\\text{p}K_w + 2\\text{pH}

  斜率严格等于 **+2**！观察图中 O 点之后那条直线（从 (5.25,,2.15) 升至顶端 (5.68,,3.00)），斜率约为 \\frac{3.00-2.15}{5.68-5.25}\\approx +2.0，恰好是曲线 Ⅱ 的延续。

综上，四条曲线归属完全确定：

- **曲线 Ⅰ：\\text{CuAc}^+**
- **曲线 Ⅱ：\\text{Cu}^{2+}**
- **曲线 Ⅲ：\\text{HAc}**
- **已标出曲线：\\text{CuAc}\_2**

*(补充理解：为何 \\text{HAc} 曲线在 \\text{pH}\\approx 5.25 的折点后突然变平缓？因为在开始沉淀前，\\text{HAc} 同时被电离成 \\text{Ac}^- 和配位成 \\text{CuAc}^+/\\text{CuAc}\_2 消耗，故 c(\\text{HAc}) 骤降；开始沉淀后，\\text{CuAc}^+ 与 \\text{CuAc}\_2 解离出 \\text{Ac}^- 并转化生成 \\text{Cu(OH)}\_2，释放的 \\text{Ac}^- 补充了 \\text{HAc} 的损耗，缓冲了 c(\\text{HAc}) 的下降，曲线因此折向平缓；等绝大多数铜沉淀完全、c(\\text{Ac}^-)\\to 0.20 后，c(\\text{HAc})\\propto c(\\text{H}^+)，斜率再逐步趋近 +1。)*

### 二、 选项逐项解析

#### A. Ⅰ为 \\text{CuAc}^+ 的变化曲线 —— **正确**

如上推导，曲线 Ⅰ 代表 \\text{CuAc}^+。

#### B. 室温下，K = 10^{-2.60} —— **正确**

题中给出反应：

\\text{Cu}^{2+} + \\text{HAc} \\rightleftharpoons \\text{CuAc}^+ + \\text{H}^+ \\qquad K = \\frac{c(\\text{CuAc}^+)\\cdot c(\\text{H}^+)}{c(\\text{Cu}^{2+})\\cdot c(\\text{HAc})}

观察图中 \\text{pH}=3.46 的竖直虚线：

- 上端恰好穿过 **Ⅰ（\\text{CuAc}^+）与 Ⅱ（\\text{Cu}^{2+}）的交点**，即此时 c(\\text{CuAc}^+) = c(\\text{Cu}^{2+})；
- 下端恰好穿过曲线 Ⅲ（\\text{HAc}）上的点 **M(3.46,,0.86)**，即此时 c(\\text{HAc}) = 10^{-0.86}\\text{ mol}\\cdot\\text{L}^{-1}，c(\\text{H}^+) = 10^{-3.46}\\text{ mol}\\cdot\\text{L}^{-1}。

代入平衡常数表达式约去 c(\\text{CuAc}^+) 与 c(\\text{Cu}^{2+})：

K = \\frac{c(\\text{H}^+)}{c(\\text{HAc})} = \\frac{10^{-3.46}}{10^{-0.86}} = 10^{-2.60}

#### C. 室温下，K\_{sp}[\\text{Cu(OH)}\_2] = 10^{-20.97} —— **错误（本题答案）**

求 K\_{sp}[\\text{Cu(OH)}\_2] **必须在已经出现 \\text{Cu(OH)}\_2 沉淀的 \\text{pH} 区域**（即折点 O 的**右侧**，\\text{pH} \\ge 5.25）取值！

看点 **P(5.75,,1.87)**：它位于 O 点右侧（已处于沉淀溶解平衡中），且是 **Ⅰ（\\text{CuAc}^+）与 Ⅲ（\\text{HAc}）的交点**，即 c(\\text{CuAc}^+) = c(\\text{HAc})。

由 K = \\frac{c(\\text{CuAc}^+)\\cdot c(\\text{H}^+)}{c(\\text{Cu}^{2+})\\cdot c(\\text{HAc})} = 10^{-2.60} 约去 c(\\text{CuAc}^+) 与 c(\\text{HAc})，得 P 点对应的游离铜离子浓度：

c(\\text{Cu}^{2+}) = \\frac{c(\\text{H}^+)}{K} = \\frac{10^{-5.75}}{10^{-2.60}} = 10^{-3.15}\\text{ mol}\\cdot\\text{L}^{-1}

室温下 \\text{pH} = 5.75 时，\\text{pOH} = 14 - 5.75 = 8.25，故 c(\\text{OH}^-) = 10^{-8.25}\\text{ mol}\\cdot\\text{L}^{-1}。因此：

K\_{sp}[\\text{Cu(OH)}\_2] = c(\\text{Cu}^{2+})\\cdot c^2(\\text{OH}^-) = 10^{-3.15} \\times \\left(10^{-8.25}\\right)^2 = 10^{-3.15 - 16.50} = 10^{-19.65}

*(交叉验证：这也恰好等于教材常用值 2.2 \\times 10^{-20}\\approx 10^{-19.66}；同时代回折点 O(5.25,,2.15) 检验：10^{-2.15}\\times (10^{-(14-5.25)})^2 = 10^{-19.65}，完全吻合！)*

> **命题人设坑揭秘（10^{-20.97} 是怎么凑出来的？）**
>
> 图中另一个交点 N(4.43,,1.19) 也是 \\text{CuAc}^+ 与 \\text{HAc} 的交点。若考生没判断沉淀是否已经生成，误把 N 点代入：
>
> c(\\text{Cu}^{2+}) = \\frac{10^{-4.43}}{10^{-2.60}} = 10^{-1.83},\\qquad c(\\text{OH}^-) = 10^{-(14-4.43)} = 10^{-9.57}
>
> Q_c = 10^{-1.83} \\times (10^{-9.57})^2 = 10^{-20.97} < K\_{sp}
>
> **10^{-20.97} 只是沉淀前未饱和溶液在 N 点的离子积 Q_c，而非溶度积 K\_{sp}！**

#### D. Q 点：c(\\text{HAc})\\times\\left[3 + \\frac{K_a}{c(\\text{H}^+)}\\right] < 0.20\\text{ mol}\\cdot\\text{L}^{-1} —— **正确**

首先观察 Q 点（位于右边界 \\text{pH}=6.0 略左侧，约 \\text{pH}\\approx 5.97,,\\text{pX}\\approx 2.00）：它是曲线 **\\text{HAc}（Ⅲ）与 \\text{CuAc}\_2** 的交点（\\text{CuAc}^+ 在 P 点之后斜率更陡已升至最上方，而 \\text{Cu}^{2+} 早在 \\text{pH}\\approx 5.68 就超出上边界 \\text{pX}=3.0）。因此在 Q 点：

c(\\text{CuAc}\_2) = c(\\text{HAc})

其次由 \\text{HAc} 的电离平衡常数 K_a = \\frac{c(\\text{Ac}^-)\\cdot c(\\text{H}^+)}{c(\\text{HAc})} 得：

c(\\text{Ac}^-) = \\frac{K_a}{c(\\text{H}^+)},c(\\text{HAc})

写出 C 元素守恒（即 \\text{Ac} 基团总浓度为 0.20\\text{ mol}\\cdot\\text{L}^{-1}）：

c(\\text{HAc}) + c(\\text{Ac}^-) + c(\\text{CuAc}^+) + 2c(\\text{CuAc}\_2) = 0.20\\text{ mol}\\cdot\\text{L}^{-1}

将 c(\\text{CuAc}\_2) = c(\\text{HAc}) 和 c(\\text{Ac}^-) = \\frac{K_a}{c(\\text{H}^+)}c(\\text{HAc}) 代入上式：

c(\\text{HAc}) + \\frac{K_a}{c(\\text{H}^+)}c(\\text{HAc}) + c(\\text{CuAc}^+) + 2c(\\text{HAc}) = 0.20\\text{ mol}\\cdot\\text{L}^{-1}

合并系数（1 + 2 = 3，正是题中“3”的来源！）：

c(\\text{HAc})\\times\\left[3 + \\frac{K_a}{c(\\text{H}^+)}\\right] = 0.20\\text{ mol}\\cdot\\text{L}^{-1} - c(\\text{CuAc}^+) < 0.20\\text{ mol}\\cdot\\text{L}^{-1}

*(附加验证：若进一步用全图反推一级、二级配位稳定常数 K_1 = K/K_a = 10^{2.15}、K_2 \\approx 10^{1.00}，结合 K\_{sp}=10^{-19.65}，可算出 \\text{CuAc}^+ 与 \\text{CuAc}\_2 在 \\text{pH}\\approx 5.52 相交，\\text{CuAc}\_2 与 \\text{HAc} 在 \\text{pH}\\approx 5.97,,\\text{pX}\\approx 2.00 相交即 Q 点，到右框边缘 \\text{pH}\\approx 6.08 时三条线分别为 2.09(\\text{HAc})、2.18(\\text{CuAc}\_2)、2.42(\\text{CuAc}^+)，与原图严丝合缝！)*

## 第二题（2025·山东济宁·一模 第10题）详解

### 一、 双面板图像读图与核心常数提取

这是一张经典的\*\*“左分布系数 \\delta-\\text{pH}、右 \\text{p}c(\\text{M}^+)-\\text{pH}”拼合图\*\*。

#### 1. 看左侧 \\delta-\\text{pH} 图：定酸的强弱与电离常数

- **\\text{B}^- 曲线**：在所示 \\text{pH} 范围内（低至 \\text{pH}=0）始终是一条位于 \\delta = 1.0 的竖直线，说明 \\text{B}^- 完全不与 \\text{H}^+ 结合，即 **\\text{HB} 是一元强酸**，\\text{B}^- 不水解。

- **\\text{HA}^- 与 \\text{A}^{2-} 曲线**：

  - 整个酸性区域（包括 \\text{pH}=0）只存在 \\text{HA}^- 和 \\text{A}^{2-}，**没有 \\text{H}\_2\\text{A} 分子曲线**，且 \\delta(\\text{HA}^-) + \\delta(\\text{A}^{2-}) = 1。说明 **\\text{H}\_2\\text{A} 的第一步电离完全**（强酸级电离：\\text{H}\_2\\text{A} = \\text{H}^+ + \\text{HA}^-，类似于 \\text{H}\_2\\text{SO}\_4），**第二步部分电离**（\\text{HA}^- \\rightleftharpoons \\text{H}^+ + \\text{A}^{2-}）。

  - 在交点 O 处，\\text{pH} = 3，且 \\delta(\\text{HA}^-) = \\delta(\\text{A}^{2-}) = 0.5，即 c(\\text{HA}^-) = c(\\text{A}^{2-})。因此：

    K\_{a2}(\\text{H}\_2\\text{A}) = \\frac{c(\\text{H}^+)\\cdot c(\\text{A}^{2-})}{c(\\text{HA}^-)} = c(\\text{H}^+) = 10^{-3}

*(注：本题左侧 \\delta 曲线为示意图画法，命题者重点锚定交点 O(0.5,,3) 与 \\delta=1 边界线，因此读取常数应抓住**交点、渐近线与存在物种**，不必纠结中间非标注点的纵轴拉伸。)*

#### 2. 看右侧 \\text{p}c(\\text{M}^+)-\\text{pH} 图：定曲线归属与 K\_{sp}

题设 \\text{M}^+ 不水解，所以 c(\\text{M}^+) 随 \\text{pH} 变不变，完全取决于**对应阴离子会不会和 \\text{H}^+ 结合**。

- **曲线 `q`（竖直线，\\text{p}c(\\text{M}^+) = 5）**：\\text{M}^+ 浓度不随 \\text{pH} 改变，说明对应阴离子不与 \\text{H}^+ 反应，即 **\\text{MB} 的饱和溶液**。

  此时 c(\\text{M}^+) = c(\\text{B}^-) = 10^{-5}\\text{ mol}\\cdot\\text{L}^{-1}，故：

  K\_{sp}(\\text{MB}) = c(\\text{M}^+)\\cdot c(\\text{B}^-) = 10^{-5} \\times 10^{-5} = 10^{-10}

- **曲线 `P`（随 \\text{pH} 增大向右趋近渐近线 \\text{p}c(\\text{M}^+) = 2）**：\\text{pH} 越低，\\text{A}^{2-} + \\text{H}^+ \\rightleftharpoons \\text{HA}^- 促进 \\text{M}\_2\\text{A(s)} 溶解，c(\\text{M}^+) 越大、\\text{p}c(\\text{M}^+) 越小，故 **`P` 为 \\text{M}\_2\\text{A} 的饱和溶液**。

  当 \\text{pH} 足够大时（渐近线处），\\delta(\\text{A}^{2-}) \\to 1，阴离子水解可忽略，满足 c(\\text{M}^+) = 2c(\\text{A}^{2-})。由渐近线 \\text{p}c(\\text{M}^+) = 2 知 c(\\text{M}^+) = 10^{-2}\\text{ mol}\\cdot\\text{L}^{-1}，c(\\text{A}^{2-}) = 5 \\times 10^{-3}\\text{ mol}\\cdot\\text{L}^{-1}，故：

  K\_{sp}(\\text{M}\_2\\text{A}) = c^2(\\text{M}^+)\\cdot c(\\text{A}^{2-}) = (10^{-2})^2 \\times (5 \\times 10^{-3}) = 5 \\times 10^{-7}

*(本题化学原型很清晰：以 \\text{Ag}^+ 为 \\text{M}^+、\\text{Cl}^- 为 \\text{B}^-［\\text{AgCl} 的 K\_{sp}=1.8\\times 10^{-10}］、类比 \\text{SO}\_4^{2-} 的强一级电离二元酸根为 \\text{A}^{2-} 构筑而成。)*

### 二、 选项逐项解析

#### A. `P` 表示 \\text{MB} 饱和溶液中 \\text{p}c(\\text{M}^+) 随 \\text{pH} 变化的图像 —— **错误**

如上分析，`q` 才是 \\text{MB} 饱和溶液的图像，`P` 是 \\text{M}\_2\\text{A} 饱和溶液的图像。

#### B. 反应 \\text{M}\_2\\text{A(s)} + 2\\text{B}^- + \\text{H}^+ \\rightleftharpoons 2\\text{MB(s)} + \\text{HA}^- 的平衡常数约为 5\\times 10^{16} —— **正确**

给出两种等效且通用的计算方式：

- **方法一（补齐离子法，考场最快）**：

  K = \\frac{c(\\text{HA}^-)}{c^2(\\text{B}^-)\\cdot c(\\text{H}^+)} = \\frac{\\big[c^2(\\text{M}^+)\\cdot c(\\text{A}^{2-})\\big]\\cdot c(\\text{HA}^-)}{\\big[c(\\text{M}^+)\\cdot c(\\text{B}^-)\\big]^2\\cdot c(\\text{A}^{2-})\\cdot c(\\text{H}^+)} = \\frac{K\_{sp}(\\text{M}_2\\text{A})}{K_{sp}^2(\\text{MB})\\cdot K\_{a2}(\\text{H}\_2\\text{A})}

  代入数值：

  K = \\frac{5\\times 10^{-7}}{(10^{-10})^2 \\times 10^{-3}} = \\frac{5\\times 10^{-7}}{10^{-23}} = 5\\times 10^{16}

- **方法二（方程加和法，最不易漏平方）**：

  1. \\text{M}_2\\text{A(s)} \\rightleftharpoons 2\\text{M}^+ + \\text{A}^{2-}，K_1 = K_{sp}(\\text{M}\_2\\text{A}) = 5\\times 10^{-7}
  1. 2\\text{M}^+ + 2\\text{B}^- \\rightleftharpoons 2\\text{MB(s)}，K_2 = \\dfrac{1}{K\_{sp}^2(\\text{MB})} = 10^{20}
  1. \\text{A}^{2-} + \\text{H}^+ \\rightleftharpoons \\text{HA}^-，K_3 = \\dfrac{1}{K\_{a2}(\\text{H}\_2\\text{A})} = 10^{3}

  三式相加得目标反应，故 K = K_1\\cdot K_2\\cdot K_3 = 5\\times 10^{-7}\\times 10^{20}\\times 10^{3} = 5\\times 10^{16}。

#### C. \\text{MHA} 与少量 \\text{HB} 反应的离子方程式为：\\text{HA}^- + \\text{H}^+ = \\text{H}\_2\\text{A} —— **错误**

这里藏着**双重错误**：

1. **\\text{H}\_2\\text{A} 第一步完全电离**：由左图知即使在 \\text{pH}=0 时也无 \\text{H}\_2\\text{A} 分子存在（类似 \\text{NaHSO}\_4 中 \\text{HSO}\_4^- 遇到 \\text{HCl} 不能生成 \\text{H}\_2\\text{SO}\_4 分子），因此 \\text{HA}^- **不能**与 \\text{H}^+ 结合生成 \\text{H}\_2\\text{A}。

1. **忽略了更易发生的沉淀反应**：\\text{MHA} 可溶（电离出 \\text{M}^+），\\text{HB} 是强酸（电离出 \\text{B}^-），且 K\_{sp}(\\text{MB}) = 10^{-10} 极小，因此二者混合时会迅速生成 \\text{MB} 沉淀（类似于 \\text{AgHSO}\_4 与少量 \\text{HCl} 反应生成 \\text{AgCl}\\downarrow）：

   \\text{M}^+ + \\text{B}^- = \\text{MB}\\downarrow

   *(同时 \\text{HB} 提供的 \\text{H}^+ 会使少量 \\text{HA}^-\\rightleftharpoons \\text{H}^++\\text{A}^{2-} 平衡逆向移动，但不会生成 \\text{H}\_2\\text{A}。)*

#### D. \\text{pH}=3 时，\\text{M}\_2\\text{A} 的饱和溶液中 c(\\text{H}^+) + c(\\text{M}^+) < 3c(\\text{HA}^-) + c(\\text{OH}^-) —— **错误**

先判断纯 \\text{M}_2\\text{A} 饱和溶液的酸碱性：\\text{A}^{2-} 水解常数 K_{h1} = \\frac{K_w}{K\_{a2}} = \\frac{10^{-14}}{10^{-3}} = 10^{-11}，饱和浓度 c(\\text{A}^{2-}) = 5\\times 10^{-3}\\text{ mol}\\cdot\\text{L}^{-1}，故 c(\\text{OH}^-)\\approx \\sqrt{5\\times 10^{-3}\\times 10^{-11}}\\approx 2.2\\times 10^{-7} > 10^{-7}\\text{ mol}\\cdot\\text{L}^{-1}，纯溶液显**弱碱性**（\\text{pH}\\approx 7.35）。

因此，要使 \\text{M}\_2\\text{A} 饱和溶液处于 **\\text{pH}=3**，**必须加入酸**调节。结合 O 点知 \\text{pH}=3 时 c(\\text{A}^{2-}) = c(\\text{HA}^-)：

- **视角一（电荷守恒，分类讨论最严密）**：

  - 若加入**不含 \\text{A} 的酸** \\text{HX}（如 \\text{HCl}、\\text{HNO}\_3 等，引入外加酸根 \\text{X}^{n-}）：

    c(\\text{H}^+) + c(\\text{M}^+) = c(\\text{HA}^-) + 2c(\\text{A}^{2-}) + c(\\text{OH}^-) + n c(\\text{X}^{n-})

    代入 c(\\text{A}^{2-}) = c(\\text{HA}^-)：

    c(\\text{H}^+) + c(\\text{M}^+) = 3c(\\text{HA}^-) + c(\\text{OH}^-) + n c(\\text{X}^{n-}) > 3c(\\text{HA}^-) + c(\\text{OH}^-)

  - 若加入 **\\text{H}\_2\\text{A} 或 \\text{MHA}** 调节（无外来阴离子）：

    c(\\text{H}^+) + c(\\text{M}^+) = c(\\text{HA}^-) + 2c(\\text{A}^{2-}) + c(\\text{OH}^-) = 3c(\\text{HA}^-) + c(\\text{OH}^-)

  无论用哪类酸调节，\\text{pH}=3 时均满足“\\ge”（通常题意默认强酸调 \\text{pH} 为“>”），**绝不可能出现“\<”**！

- **视角二（物料守恒，当用不含 \\text{M}、\\text{A} 的酸调节时）**：

  c(\\text{M}^+) = 2\\big[c(\\text{HA}^-) + c(\\text{A}^{2-})\\big] = 4c(\\text{HA}^-)

  且 \\text{pH}=3 时 c(\\text{H}^+) = 10^{-3} > c(\\text{OH}^-) = 10^{-11}，两式相加同样得到：

  c(\\text{H}^+) + c(\\text{M}^+) = c(\\text{H}^+) + 4c(\\text{HA}^-) > 3c(\\text{HA}^-) + c(\\text{OH}^-)

## 深度拓展与方法总结

### 一、 两道题横向对比

| 维度         | 第一题（黑吉辽蒙卷）                                        | 第二题（山东济宁一模）                                                |
| ------------ | ----------------------------------------------------------- | --------------------------------------------------------------------- |
| **图像类型** | 多平衡耦合 \\text{pX}-\\text{pH} 曲线（酸碱 + 配位 + 沉淀） | 双面板拼合图：\\delta-\\text{pH} + \\text{p}c(\\text{M}^+)-\\text{pH} |
| **坐标读法** | \\text{pX} 越小浓度越大（上下颠倒思维）                     | 左 \\delta 越往左越大；右 \\text{p}c 越大浓度越小                     |
| **核心难点** | 辨认 4 条曲线；识别 O 点沉淀折点；区分 N/P 点               | 识别强酸/强一级电离（缺失分子曲线）；拼凑 K                           |
| **常数计算** | 交点约去相等项求 K；**沉淀后**交点求 K\_{sp}                | 交点求 K\_{a2}；竖直线/渐近线求 K\_{sp}；组合求转化 K                 |
| **守恒应用** | **C 元素守恒**合并系数凑出“3”（D 项）                       | **电荷守恒**补齐调 \\text{pH} 引入的外加阴离子（D 项）                |
| **头号陷阱** | 用未饱和交点 N 算出的 Q_c 冒充 K\_{sp}（C 项）              | 忽略 \\text{H}\_2\\text{A} 一级全电离与 \\text{MB} 沉淀反应（C 项）   |

### 二、 水溶液离子平衡图像题“五步通关法”

1. **审坐标与边界（防读反）**
   - 遇到 \\text{pX}、\\text{p}c、\\text{pOH} 先在草稿纸上写下：**“值小 = 浓度大；越往低/左走，浓度越大”**。
   - 第一时间写出初始**总浓度上限**并转成 \\text{p}c 下限（如本题 c\_{\\text{总}}(\\text{Cu})=0.10 \\Rightarrow \\text{p}c \\ge 1.0），往往能秒杀归属。
1. **抓“三点两线”**
   - **交点**（相等点）：看到两微粒相交，立刻把平衡常数里这两个浓度约掉，剩余量直接由另一条线或 \\text{pH} 读出（如 M 点、P 点、O 点）。

   - **折点/拐点**（相变点）：曲线突然同步转折，说明体系**新增了平衡**（最常见的是**沉淀开始生成**，如第一题 O 点）。

   - **竖直线 / 水平线 / 渐近线**：

     - \\delta\\equiv 1 的直线 \\Rightarrow 强酸酸根（不水解/不质子化）；
     - \\text{p}c(\\text{M}^+) 竖直线 \\Rightarrow 阴离子不水解的难溶盐；
     - 高 \\text{pH} 渐近线 \\Rightarrow 忽略水解后的纯饱和溶解平衡，直接用化学计量比算 K\_{sp}。

   - **缺失的曲线**：某酸在低 \\text{pH} 下仍缺分子态曲线（如第二题无 \\text{H}\_2\\text{A}），说明该步**完全电离**！
1. **辨趋势与斜率（验证曲线归属）**
   - 对于沉淀平衡 \\text{M}\_m\\text{A}\_n\\text{(s)}\\rightleftharpoons m\\text{M}^{n+}+n\\text{OH}^-，取负对数后：

     \\text{p}(\\text{M}^{n+}) = \\frac{1}{m}\\text{p}K\_{sp} - \\frac{n}{m}\\text{p}K_w + \\frac{n}{m}\\text{pH}

     \\text{p}(\\text{M}^{n+})-\\text{pH} 的斜率就是 **\\dfrac{n}{m}**（例如 \\text{Cu(OH)}\_2 中 n=2, m=1，斜率为 +2；\\text{Fe(OH)}\_3 斜率为 +3）。这一招在辨认折点后的曲线时极其可靠！
1. **算多重平衡转化常数 K**
   - 记住万能套路：**“写表达式 \\to 分子分母同乘缺失离子凑 K\_{sp}/K_a/K_w”**，或\*\*“分步写方程相加、常数相乘（逆写取倒数、倍乘取幂次）”\*\*。
   - 特别警惕**化学计量数的幂次**（如第二题 2\\text{MB(s)} 对应 K\_{sp}^2(\\text{MB})，一旦漏平方就会差 10^{10} 倍）。
1. **严检三大守恒与离子方程式**
   - **电荷守恒警惕“隐形离子”**：题目只说“\\text{pH}=3 时，某弱酸盐饱和溶液……”时，要先算/估纯溶液的酸碱性！若纯溶液呈碱性而给定酸性 \\text{pH}，必然**外加了酸**，电荷守恒右侧别漏掉外加酸根 c(\\text{X}^-)。
   - **物料守恒警惕“变形凑系数”**：遇到 c(\\text{X})\\left[k + \\frac{K_a}{c(\\text{H}^+)}\\right] 这类式子，逆向拆开就是 k,c(\\text{X}) + c(\\text{Y})，去元素守恒里找“哪两个物种浓度相等且系数之和刚好等于 k”，立刻破题（如第一题 D 项中 1 + 2 = 3）。
   - **离子方程式警惕“以偏概全”**：涉及难溶物和多元酸混合时，同时检查两条线——① 质子化能否真的生成分子（第一步是否强电离）？② 是否存在 K\_{sp} 更小的交叉沉淀反应？

### 三、 高频失分陷阱自查清单

1. **误用未沉淀区交点求 K\_{sp}**（第一题 C 项）：用任意点算出的离子乘积是 Q_c，只有处于**折点及折点之后**（确有沉淀存在）的坐标才能得到 K\_{sp}。
1. **忽略配合物对总元素的贡献**（第一题 D 项）：写 C/Ac 元素守恒时，漏掉 \\text{CuAc}^+，或忘记 \\text{CuAc}\_2 前的系数 **2**。
1. **看到酸式盐加酸就惯性写生成 \\text{H}\_2\\text{A}**（第二题 C 项）：要先看 \\delta 图中是否存在 \\text{H}\_2\\text{A} 曲线，还要看是否有难溶盐 \\text{MB} 析出。
1. **看到“\\text{M}\_2\\text{A} 饱和溶液”就漏写调 \\text{pH} 引入的外来酸根**（第二题 D 项）：只要该 \\text{pH} 不是纯 \\text{M}\_2\\text{A} 饱和溶液自身的 \\text{pH}，就一定有外加试剂，优先用电荷守恒和物料守恒双保险验证。
1. **把 \\text{M}\_2\\text{A} 饱和溶解时的 c(\\text{A}^{2-}) 当成等于 c(\\text{M}^+)**（第二题渐近线）：1:2 型沉淀溶解时 c(\\text{A}^{2-}) = \\frac{1}{2}c(\\text{M}^+)，K\_{sp} = (10^{-2})^2 \\times \\frac{10^{-2}}{2} = 5\\times 10^{-7}，切忌漏掉 \\frac{1}{2}！

2026-12-212026-12-21

[AIGC](https://www.ibm.com/think/insights/ai-generated-content),  [RainPPR](https://github.com/RainPPR),  [Bot](mailto:bot@noreply.github.com)
