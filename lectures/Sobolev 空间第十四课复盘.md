# 从 Sobolev 不等式到四个最优性反例

**第四章课堂讲义 · §4.26–4.32、§4.41–4.45**
对应 Adams 与 Fournier《Sobolev Spaces》第二版第 98–104、108–111 页，以及这些页上的课堂板书和批注。

在二维圆盘里，一个函数和它的一阶导数都平方可积，函数在圆心附近仍可以任意大。把条件加强到二阶导数也平方可积，函数就有了连续代表，对每个 $0<\lambda<1$ 都满足 Hölder 估计，然而仍可能不是 Lipschitz 函数。§4.43 和 §4.44 会算出这两个例子。要理解它们，先看正向的嵌入如何推导，再看把指数提高一点时，证明中的哪个积分刚好发散。

| 对照教材与课堂标记 | 复习时应能独立完成的事 |
|---|---|
| [§4.26 端点迹](#s426)，第 98 页，页边提示自读 | 知道 $p=1,\ k=n-m$ 时得到 $L^1$ 迹。会解释在哪些变量上作点值估计、在哪些变量上积分 |
| [§4.27 降到一阶](#s427) · [§4.28 Morrey 估计](#s428)，第 99–101 页，作业① | 算出 $1-n/r$，区分 $\lambda<1$ 与 $\lambda=1$。会画两块相交的平行四边形，说明近边界两点为何仍有统一的差商估计 |
| [§4.29 半范数](#s429) · [§4.30 缩放](#s430) · [§4.31 Sobolev 不等式](#s431)，第 101–103 页，星标主题、作业② | 用缩放定出唯一的 $q$，再用平均引理、$\lvert u\rvert^s$ 的求导与高阶递推证明这个 $q$ 确实可取 |
| [§4.32 最佳常数](#s432)，第 103–104 页 | 了解最佳常数的定义、极值函数的形状和重排的作用。数值公式折叠供查阅 |
| [§4.41](#s441) · [§4.42](#s442) · [§4.43](#s443) · [§4.44](#s444)，第 109–111 页，批注“可能考” | 能为给定目标选出反例，并分别写出“属于源空间”和“违背目标估计”的计算。第 110 页的二维 $H^1$ 板书有完整验算 |
| [§4.45 不规则区域](#s445)，第 111 页 | 理解没有统一内部空间时，区域本身也可能妨碍嵌入。最后可用[带答案的自测](#review)复习 |

## 入门准备：先读懂不等式的两端

**弱导数、代表元。** 多重指标 $\alpha=(\alpha_1,\ldots,\alpha_n)$ 指定每个方向求导的次数，$|\alpha|=\alpha_1+\cdots+\alpha_n$。例如在二维，$D^{(1,1)}u=\partial_1\partial_2 u$。若对每个测试函数 $\psi\in C_c^\infty(\Omega)$ 都有

$$
\int_\Omega u D^\alpha\psi\,dx=(-1)^{|\alpha|}\int_\Omega g\psi\,dx,
$$

就称 $g$ 为 $u$ 的 $\alpha$ 阶弱导数。$u\in W^{m,p}(\Omega)$ 意味着 $u$ 和每个 $|\alpha|\le m$ 的弱导数都在 $L^p$ 中。把函数在一个零测集上改值，这些积分不会变化。因此要写 $u(0)$、$u(x)-u(y)$，得先选定代表。若这个等价类有连续代表，它就是唯一的：两个连续函数在某点取值不同，会在该点的整个小邻域内保持不同。要证明 $u\notin L^\infty$，则须说明对任意大的 $A$，集合 $\{|u|>A\}$ 都有正测度；仅仅规定 $u(0)=\infty$ 不够。

**连续嵌入与截面。** 写 $X\hookrightarrow Y$ 时，要给出一个对所有 $u$ 通用的常数 $C$，使 $\|u\|_Y\le C\|u\|_X$。记号 $A\lesssim B$ 表示 $A\le CB$，其中 $C$ 可以依赖固定的维数、指数和区域几何。若目标定义在 $k$ 维平面 $H$ 上，书中的箭头表示有界的限制（迹）算子，此时输入是域内函数，输出只保留截面上的信息。定义 $\Omega_k=\Omega\cap H$，当 $k=n$ 时即为 $\Omega$。

**先判参数，再查定理 4.12。** 以下是本课用到的零阶目标。对于体内与截面的积分结论，假设 $\Omega$ 满足教材的锥条件。对于闭包上的 Hölder 结论，使用强局部 Lipschitz 条件。设 $1\le p<\infty$。

| 参数 | 本课要用的结论 |
|---|---|
| $mp1$ 时要求 $k>n-mp$，$p=1$ 时要求 $k\ge n-m$（含等号），并始终取 $1\le k\le n$ |
| $mp=n$ | $p>1$ 时，体内每个 $p\le q<\infty$ 都有相应的估计；常数可随 $q$ 改变。$p=1,m=n$ 时还有有界连续代表 |
| $mp>n$ | 有有界连续代表。在强局部 Lipschitz 区域上，若 $01$ 与 $p=1$，见 §4.27 |

**两个积分工具。** 共轭指数满足 $1/p+1/p'=1$。对 $1<p<\infty$，Hölder 不等式是 $\int |fg|\le\|f\|_p\|g\|_{p'}$。令 $g=1$，在有限测度集合 $E$ 上就得到 $\int_E|f|\le |E|^{1-1/p}\|f\|_{L^p(E)}$；§4.28 中小立方体的体积正是这样进入公式的。对于非负的被积函数，Tonelli 定理允许交换积分顺序；若绝对可积，Fubini 定理还可用于带符号的积分。§4.31 沿坐标线作一维积分后会用到它们。

**读板书时留意 $p^*$ 的分子。** §4.30–4.32 都在全空间上，$p^*$ 表示 $p_n^*$；§4.41 的目标可能是截面，分子要用 $kp$。例如 $n=3,m=1,p=2$ 时，体内指数是 $6$，平面上的指数是 $4$。

<a id="s426"></a>

## §4.26　端点迹估计：为什么截面上恰好得到 $L^1$

设 $\Omega\subset\mathbb R^n$ 满足锥条件，$1\le m<n$，$H$ 是一个 $k=n-m$ 维仿射平面，记 $\Omega_k=\Omega\cap H$。这一节补上 $p=1$ 的端点。此时截面的临界指数 $kp/(n-mp)=1$，结论是存在有界迹算子，满足

$$
\|\operatorname{Tr}_H u\|_{L^1(\Omega_k)}
\le C\sum_{|\alpha|\le m}\|D^\alpha u\|_{L^1(\Omega)}
= C\|u\|_{W^{m,1}(\Omega)} .
$$

**为什么要定义“迹”？** 当 $k<n$ 时，$H$ 的 $n$ 维测度是零。只知道一个 $L^1(\Omega)$ 等价类，可以随意修改它在 $H$ 上的值。我们先对光滑函数作通常的限制 $u\mapsto u|_{\Omega_k}$，证明上面的估计，再取光滑逼近的极限。这一极限就是迹。截面上的积分用 $k$ 维测度。

**前一页的板书与这里怎样衔接？** 在单位区间 $I$ 上，先对任意 $s,t\in I$ 写 $|f(t)|\le |f(s)|+\int_I|f'|$，再对 $s$ 积分，得到 $|f(t)|\le\int_I(|f|+|f'|)$。沿各坐标方向使用这一估计，配合 §4.23 的乘积积分引理，前面得到 $W^{1,1}(\Omega)\hookrightarrow L^{n/(n-1)}(\Omega)$。对各阶导数使用该结论可得 $W^{m,1}\hookrightarrow W^{m-1,n/(n-1)}$。当 $1<m<n$ 且 $k>n-m$ 时，§4.25 可以接上已有的截面嵌入，终点指数为 $k/(n-m)$。当 $k=n-m$ 时，§4.26 直接用以下切片论证。

<details>
<summary>展开第 98 页板书：为什么在有界立方体上还要加零阶项？</summary>

以 $Q=(0,1)^n$、$n\ge2$ 为例。删去第 $j$ 个坐标后记作 $\widehat x_j$，沿这个坐标定义

$$
A_j(\widehat x_j)=\int_0^1\big(|u|+|\partial_j u|\big)(x_1,\ldots,x_{j-1},t,x_{j+1},\ldots,x_n)\,dt.
$$

由一维不等式，$|u(x)|\le A_j(\widehat x_j)$ 对每个 $j$ 都成立。把这 $n$ 个估计相乘、取 $1/(n-1)$ 次方，再用 §4.23 的平均引理（在 §4.31 中给出证明），得到

$$
\|u\|_{L^{n/(n-1)}(Q)}
\le\left(\prod_{j=1}^n\big(\|u\|_{L^1(Q)}+\|\partial_j u\|_{L^1(Q)}\big)\right)^{1/n}
\le \|u\|_{L^1(Q)}+\frac1n\sum_{j=1}^n\|\partial_j u\|_{L^1(Q)} .
$$

取 $u\equiv1$ 就看出保留零阶项的原因。到 §4.31 的全空间情形，紧支撑函数沿每条坐标线都能从取值为零的地方开始积分，这时右端可只保留导数。

</details>

**先看坐标截面。** 写 $x=(s,t)\in\mathbb R^m\times\mathbb R^k$，令 $H=\{s=0\}$，定义 $\Omega_t=\{s:(s,t)\in\Omega\}$。教材第 98 页这里的坐标容易看反：按它后面的积分，固定的是 $t=x''$，截面方程应为 $s=x'=0$。例如在三维空间取 $m=1$ 时，我们要沿一条线积分来估计函数在二维平面上的值。

§4.22 允许把区域分成有限个由同一平行多面体的平移组成的开集。对每一块作可逆仿射变换，先在单位立方体的平移之并上证明估计。若 $(0,t)\in\Omega$，取一个包含该点的单位立方体，它在固定 $t$ 的切片上给出一个 $m$ 维单位立方体 $Q\subset\Omega_t$。把前述一维估计依次用于 $s_1,\ldots,s_m$，每用一次就产生“保留原函数”和“对该坐标求一次导数”两项，故

$$
|u(0,t)|
\le \sum_{\beta\in\{0,1\}^m}\int_Q|D_s^\beta u(s,t)|\,ds
\le \sum_{|\alpha|\le m}\int_{\Omega_t}|D^\alpha u(s,t)|\,ds .
$$

对所有满足 $(0,t)\in\Omega$ 的 $t$ 积分。右侧被积函数非负，可以把 $t$ 的范围扩大，再用 Tonelli 定理把切片积分拼回 $\Omega$ 上的 $n$ 维积分。这样便得到所需估计。最后对有限个开集求和，并用 $C^\infty(\Omega)\cap W^{m,1}(\Omega)$ 在 $W^{m,1}(\Omega)$ 中的稠密性延拓迹算子。

<details>
<summary>几何细节：立方体已经摆正以后，怎样处理仍然倾斜的截面？</summary>

将 $H$ 的一个正交标架排成 $n\times k$ 矩阵 $U$。因 $U$ 的秩为 $k$，可以选 $k$ 个坐标方向，使 $H$ 在这 $k$ 个方向上的坐标投影可逆。把它们记为 $t$，其余 $m$ 个坐标记为 $s$，这时 $H$ 可写成 $s=g(t)$，其中 $g$ 是仿射函数。上式中的 $u(0,t)$ 改成 $u(g(t),t)$ 即可，因为切片上的立方体只需包含被估计的点。平面测度等于常数倍的 $dt$。若要求常数与 $H$ 的方向无关，取绝对值最大的 $k$ 阶行子式；Cauchy–Binet 公式给出所有这类子式的平方和为 $\det(U^\mathsf{T}U)=1$，最大者至少为 $\binom nk^{-1/2}$。故投影引入的面积因子至多为 $\binom nk^{1/2}$。原先各块的可逆仿射变换也只引入由变换决定的常数。

</details>

<a id="s427"></a>

## §4.27　从高阶 Sobolev 空间降到一阶

设 $\Omega$ 满足**强局部 Lipschitz 条件**，$1\le p<\infty$，且 $mp>n\ge(m-1)p$。这一节问的是：已知 $u$ 有 $m$ 阶弱导数属于 $L^p$，能否用 $|x-y|$ 的幂控制它在两点之间的变化？

取连续代表后，Hölder 半范数与全范数为

$$
[u]_\lambda=\sup_{x\ne y\in\Omega}\frac{|u(x)-u(y)|}{|x-y|^\lambda},
\qquad
\|u\|_{C^{0,\lambda}}=\sup_\Omega|u|+[u]_\lambda
\qquad(0<\lambda\le1).
$$

有限的 $[u]_\lambda$ 保证一致连续，因而 $u$ 唯一延拓到 $\overline\Omega$。当 $\lambda=1$ 时得到通常的 Lipschitz 连续。定理 4.12 第一部分已给出 $\sup_\Omega|u|\le C\|u\|_{W^{m,p}}$；要补的是差商估计。证明分两步：先对 $u$ 及其一阶导数用已有嵌入，得到 $W^{m,p}\hookrightarrow W^{1,r}$，再用 §4.28 得到指数 $1-n/r$。

| 已知条件 | 一阶空间中可取的 $r$ | 可保证的 Hölder 指数 |
|---|---|---|
| $mp>n>(m-1)p$ | $r=np/[n-(m-1)p]>n$ | $0<\lambda\le m-n/p$ |
| $n=(m-1)p$ 且 $p>1$ | 可取任意充分大的有限 $r$ | $0<\lambda<1$ |
| $n=m-1$ 且 $p=1$ | $r=\infty$ | $0<\lambda\le1$ |

第一行的计算值得自己写一遍。导数 $D_i u$ 还剩 $m-1$ 阶正则性，因此 $1/r=1/p-(m-1)/n$，从而 $1-n/r=m-n/p$。条件 $mp>n$ 使这一数为正，而 $n>(m-1)p$ 使它小于 $1$。若 $m=1$，直接取 $r=p$。

第二行中，给定 $\lambda<1$，取有限 $r>\max\{p,n/(1-\lambda)\}$ 即有 $1-n/r>\lambda$。随着 $\lambda$ 趋于 $1$，所需的 $r$ 趋于无穷；每个有限 $r$ 各有自己的估计常数。§4.44 将给出端点 $\lambda=1$ 失败的函数。第三行则用了另一个端点事实：在这里 $u$ 和 $D_i u$ 都属于 $W^{n,1}$，由已有嵌入得到有界性，因此可直接进入 $W^{1,\infty}$。

<a id="s428"></a>

## §4.28　Morrey 估计：平均值如何产生 $1-n/r$

**引理（教材式 (15)）。** 若 $\Omega$ 满足强局部 Lipschitz 条件，$n<r\le\infty$，则每个 $u\in W^{1,r}(\Omega)$ 都有连续代表，满足

$$
|u(x)-u(y)|\le C\,|x-y|^\lambda\|u\|_{W^{1,r}(\Omega)}
\qquad (x,y\in\Omega,\quad 0\le\lambda\le 1-n/r).
$$

这里用 $r$ 表示教材引理里的 $p$，以便接上 §4.27；约定 $n/\infty=0$。$\lambda=0$ 只给出有界振幅。下面重点推导最强的指数 $\lambda_0=1-n/r$。

### 从单位立方体上的两点到同一个平均值

先设 $\Omega$ 为单位立方体，$u$ 光滑且有相应的有限范数。给定 $x,y\in\Omega$，令 $\sigma=|x-y|\in(0,1)$。因为每一对对应坐标相差至多 $\sigma$，可逐坐标选取长为 $\sigma$ 的区间，得到包含两点、边长为 $\sigma$ 的小立方体 $Q$。令

$$
u_Q=\frac1{\sigma^n}\int_Q u(z)\,dz .
$$

取 $z\in Q$，沿线段 $\gamma(t)=x+t(z-x)$ 用微积分基本定理。按此路径的方向，左边是 $u(z)-u(x)$：

$$
u(z)-u(x)=\int_0^1\nabla u(x+t(z-x))\cdot(z-x)\,dt .
$$

对 $z$ 平均并用 $|z-x|\le\sqrt n\,\sigma$。固定 $t>0$，置 $\zeta=x+t(z-x)$，则 $d\zeta=t^n\,dz$。积分域缩成 $Q_t^x=x+t(Q-x)\subset Q$，体积为 $(t\sigma)^n$。于是

$$
|u(x)-u_Q|
\le\sqrt n\,\sigma^{1-n}\int_0^1t^{-n}
                 \int_{Q_t^x}|\nabla u(\zeta)|\,d\zeta\,dt .
$$

记 $1/r+1/r'=1$。在这个缩小的立方体上对 $|\nabla u|\cdot1$ 使用 Hölder 不等式，内层积分至多为 $\|\nabla u\|_{L^r(Q)}(t\sigma)^{n/r'}$。合并 $\sigma$ 和 $t$ 的幂，得到教材式 (16)：

$$
|u(x)-u_Q|
\le\sqrt n\,\sigma^{1-n/r}\|\nabla u\|_{L^r(Q)}
\int_0^1t^{-n/r}\,dt .
$$

**条件 $r>n$ 就用在这里。** 有限 $r>n$ 时，最后的积分等于 $r/(r-n)$。当 $r=n$ 时，它变成发散的 $\int_0^1dt/t$。把 $x$ 换成 $y$，仍减去同一个平均值 $u_Q$，三角不等式给出

$$
|u(x)-u(y)|
\le 2C(n,r)\,|x-y|^{1-n/r}\|\nabla u\|_{L^r(Q)} .
$$

### 边界附近的作图题：两块向内的平行多面体在哪里相交？

可逆线性变换把立方体上的估计传给任一固定形状的平行多面体。强局部 Lipschitz 条件保证在统一大小的边界坐标邻域中，旋转后 $\Omega$ 位于一个 Lipschitz 函数图像的上方，并有统一的 Lipschitz 常数 $M$。因此在每个这样的邻域，可以向同一个内侧方向放入固定形状的小平行多面体。当近点 $x,y$ 靠近边界时，教材在分别以 $x,y$ 为顶点的平行多面体内寻找一个共同点 $z$。

![边界附近的两个点与共同内点示意图](assets/morrey-boundary.png)

图中边界为 $v=-|w|$，端点为 $x=(-a,-a)$ 和 $y=(a,-a)$，其中 $a>0$ 足够小。两点间的水平虚线穿过域外，沿它积分无从使用域内梯度。折线经过公共内点 $z=(0,3a)$，两段都向域内走，且 $|x-z|+|y-z|=\sqrt{17}\,|x-y|$。这个长度估计解释了为什么在 $z$ 处分两次应用 Hölder 估计后仍保留原来的指数。

**怎样自己画二维情形？** 画出边界 $v=f(w)$，标明上方为区域，设 $|f(w_1)-f(w_2)|\le M|w_1-w_2|$。分别从 $x,y$ 作两条向上的射线，方向为 $(1,M+1)$ 和 $(-1,M+1)$。射线夹出的窄角指向区域内部。取 $\sigma=|x-y|$，在两点横坐标的中点正上方选

$$
z=\left(\frac{x_1+y_1}{2},\ \max\{x_2,y_2\}+(M+1)\sigma\right).
$$

从 $x$ 到 $z$ 以及从 $y$ 到 $z$，水平位移至多 $\sigma/2$，上升至少 $(M+1)\sigma$。两段位移都严格落在对应窄角里，且各段长都至多 $C(M)\sigma$。将窄角的两条边截为固定长度并补成平行四边形，$\sigma$ 充分小时 $z$ 便同时落在两个平行四边形内。图中若把 $x,y$ 放在边界上来帮助理解，严谨做法是先取域内点作估计，再用连续延拓取边界极限。

在 $n$ 维中使用相应的向内平行多面体，相交点满足 $|x-z|+|y-z|\le C|x-y|$。分别在两块上使用已证估计，就有

$$
\begin{aligned}
|u(x)-u(y)|
&\le |u(x)-u(z)|+|u(z)-u(y)|\\
&\le C\big(|x-z|^\lambda+|z-y|^\lambda\big)\|u\|_{W^{1,r}(\Omega)}\\
&\le C'|x-y|^\lambda\|u\|_{W^{1,r}(\Omega)} .
\end{aligned}\tag{17}
$$

最后一步用到两段长度各自都至多为 $C|x-y|$。离边界有统一距离的近点，可以直接放进域内的同一个小立方体。强局部 Lipschitz 条件中统一的邻域大小和斜率保证这些近点估计可选同一阈值 $\delta_0>0$。若 $|x-y|\ge\delta_0$，已有的上确界估计给出

$$
|u(x)-u(y)|\le 2\|u\|_\infty
\le 2\delta_0^{-\lambda}|x-y|^\lambda\|u\|_\infty .
$$

对于更小的 $\lambda$，在 $|x-y|\le1$ 时使用 $|x-y|^{\lambda_0}\le|x-y|^\lambda$ 即可，较远的点仍由上确界控制。

**怎样推广到弱导数？** 对有限 $r>n$，用光滑函数在 $W^{1,r}$ 中逼近 $u$；把上确界与差商估计用于两个逼近函数之差，便得到一致收敛的连续代表，且估计随极限保留。$r=\infty$ 可以另行处理：局部卷积在紧含于域内的立方体上给出光滑逼近，梯度的上界仍为 $\|\nabla u\|_\infty$。沿线段积分并取极限，在 Lebesgue 点之间得到 $|u(x)-u(y)|\le\|\nabla u\|_\infty |x-y|$；再从稠密的 Lebesgue 点延拓，得到局部 Lipschitz 代表。在上述向内的凸块上沿线段使用这一估计，接上共同点和远点论证即可。这一步只需要卷积在 Lebesgue 点收敛。

<a id="s429"></a>

## §4.29　半范数究竟量到了什么

设 $m\ge1$，$1\le p<\infty$。对 $u\in W^{m,p}(\Omega)$，把同一阶的弱导数放在一起，定义

$$
|u|_{j,p,\Omega}
=\left(\sum_{|\alpha|=j}\int_\Omega |D^\alpha u(x)|^p\,dx\right)^{1/p},
\qquad 0\le j\le m.
$$

$j=0$ 时只有 $\alpha=0$ 一项，所以 $|u|_{0,p,\Omega}=\|u\|_{L^p(\Omega)}$。课本使用的全范数是

$$
\|u\|_{m,p,\Omega}
=\left(\sum_{j=0}^m |u|_{j,p,\Omega}^{\,p}\right)^{1/p}.
$$

例如，$|u|_{1,p,\Omega}=(\sum_{i=1}^n\|\partial_i u\|_p^p)^{1/p}$。若写 $\|\nabla u\|_{L^p}$，通常先逐点取梯度向量的欧氏长度，再求 $L^p$ 范数。有限维向量的 $\ell^p$ 与欧氏范数等价，因此两种写法给出等价估计。讨论 §4.32 的**最佳常数**时须固定梯度长度的约定。

对 $j\ge1$，$|u|_{j,p}$ 满足绝对齐次性与三角不等式，但可能漏掉非零函数。在有界开集上，$u\equiv1$ 满足 $|u|_{j,p}=0$，而 $\|u\|_p=|\Omega|^{1/p}>0$。更一般地，次数小于 $j$ 的多项式的所有 $j$ 阶导数都消失。

**页边批注中“半范数和全范数等价”的条件。** 设 $\Omega$ 有界，$W_0^{m,p}(\Omega)$ 是 $C_c^\infty(\Omega)$ 在全范数下的闭包。在这个空间上，

$$
|u|_{m,p,\Omega}\le \|u\|_{m,p,\Omega}\le C(\Omega,m,p)|u|_{m,p,\Omega}.
$$

第二个不等式可以从一维积分看出来。选边长 $L$ 的立方体包含 $\overline\Omega$，把 $\phi\in C_c^\infty(\Omega)$ 零延拓进去。固定其余坐标，在第一坐标区间 $I=(a,a+L)$ 上有 $|\phi(x_1,x')|\le\int_I|\partial_1\phi(t,x')|\,dt$。用 Hölder 不等式，再对所有坐标积分，得到 $\|\phi\|_p\le L\|\partial_1\phi\|_p$。对 $D^\beta\phi$ 重复 $m-|\beta|$ 次，各个低阶导数即被最高阶导数控制。最后取极限便得到 $W_0^{m,p}$ 上的结论。在一般的 $W^{m,p}(\Omega)$ 上须留意上面的常数函数。

<a id="s430"></a>

## §4.30　缩放为什么迫使指数唯一

在 $\mathbb R^n$ 上考虑以下问题。能否找到与测试函数无关的 $K$，使每个 $\phi\in C_c^\infty(\mathbb R^n)$ 都满足

$$
\|\phi\|_{L^q(\mathbb R^n)}\le K|\phi|_{m,p,\mathbb R^n},
\qquad 1\le q<\infty. \tag{18}
$$

右边只含一个阶数，称为**齐次 Sobolev 估计**。固定一个非零 $\phi$，对每个 $t>0$ 定义 $\phi_t(x)=\phi(tx)$。由换元 $y=tx$，$dx=t^{-n}dy$，得

$$
\|\phi_t\|_q^q=t^{-n}\|\phi\|_q^q,\qquad
\|\phi_t\|_q=t^{-n/q}\|\phi\|_q.
$$

由链式法则 $D^\alpha\phi_t(x)=t^{|\alpha|}(D^\alpha\phi)(tx)$。当 $|\alpha|=m$ 时，把每项取 $p$ 次幂并换元，得到

$$
|\phi_t|_{m,p}=t^{\,m-n/p}|\phi|_{m,p}.
$$

同一个 $K$ 必须适用于所有 $\phi_t$。两边乘 $t^{n/q}$，便有

$$
0<\|\phi\|_q\le K\,t^E|\phi|_{m,p},\qquad E=m-\frac np+\frac nq .
$$

若 $E>0$，令 $t\downarrow0$，右边趋于零。若 $E<0$，令 $t\uparrow\infty$，右边也趋于零。于是 $E=0$，从而

$$
\boxed{\quad \frac1q=\frac1p-\frac mn,\qquad mp<n,\qquad
q=p^*=\frac{np}{n-mp}.\quad}
$$

这里 $mp<n$ 用到了 $q$ **有限**，即 $1/q>0$。缩放给出必要性。要知道这个指数确实能取到，还须证明 §4.31 的估计。

**页边的插值式。** 在 $mp<n$ 时，若 $p\le q\le p^*$，令 $\theta\in[0,1]$ 满足 $1/q=(1-\theta)/p+\theta/p^*$。对 $|u|^{(1-\theta)q}|u|^{\theta q}$ 用 Hölder，再用 §4.31，得到

$$
\|u\|_q\le\|u\|_p^{\,1-\theta}\|u\|_{p^*}^{\,\theta}
\le C^\theta\|u\|_p^{\,1-\theta}|u|_{m,p}^{\,\theta}
\qquad (u\in C_c^\infty(\mathbb R^n)).
$$

两个端点分别直接取 $\theta=0,1$。在中间指数处，右端的零阶范数提供了所需的缩放因子。例如在 $\mathbb R^3$，$m=1,p=2$ 时，$\|u\|_6\le C\|\nabla u\|_2$，而 $\|u\|_3\le C^{1/2}\|u\|_2^{1/2}\|\nabla u\|_2^{1/2}$。

<a id="s431"></a>

## §4.31　Sobolev 不等式的三个证明步骤

**定理（课本式 (19)）。** 设 $m\ge1$，$1\le p<\infty$，$mp<n$，$1\le q<\infty$。存在 $K$ 使得对一切 $\phi\in C_c^\infty(\mathbb R^n)$ 有 $\|\phi\|_q\le K|\phi|_{m,p}$，当且仅当 $q=np/(n-mp)$。必要性见 §4.30。以下证明充分性，所有未标积分区域的范数均在 $\mathbb R^n$ 上取。

### 第一步　沿坐标轴积分，证明一阶端点 $p=1$

此时 $n\ge2$。用 $\widehat x_j$ 表示从 $x$ 中删去第 $j$ 个坐标，把 $\partial_j\phi$ 的绝对值沿这条直线积分，记

$$
F_j(\widehat x_j)=\int_{\mathbb R}|\partial_j\phi(x_1,\ldots,x_{j-1},t,x_{j+1},\ldots,x_n)|\,dt.
$$

固定 $\widehat x_j$，由紧支撑，$\phi$ 在 $t$ 充分小时为零。微积分基本定理给出 $\phi(x)=\int_{-\infty}^{x_j}\partial_j\phi(\widehat x_j,t)\,dt$，其中 $t$ 放回第 $j$ 个位置。于是对**每一个** $j$ 都有 $|\phi(x)|\le F_j(\widehat x_j)$。相乘，再取 $1/(n-1)$ 次方，得

$$
|\phi(x)|^{n/(n-1)}
\le \prod_{j=1}^n F_j(\widehat x_j)^{1/(n-1)}.
$$

这里用到板书强调的**平均引理 4.23 的坐标形式**。若 $F_j\ge0$ 且 $F_j\in L^1(\mathbb R^{n-1})$，则

$$
\int_{\mathbb R^n}\prod_{j=1}^n F_j(\widehat x_j)^{1/(n-1)}\,dx
\le
\prod_{j=1}^n\left(\int_{\mathbb R^{n-1}}F_j(\widehat x_j)\,d\widehat x_j\right)^{1/(n-1)} .
$$

各因子少一个变量是这条引理的关键。例如 $n=2$ 时，左端就是 $\int F_1(x_2)F_2(x_1)\,dx_1dx_2$，它等于两个积分之积。一般情形也可归纳。设 $n\ge3$，先对 $x_n$ 积分。$F_n$ 与 $x_n$ 无关，对余下的 $n-1$ 个因子用指数全为 $n-1$ 的 Hölder 不等式。写 $x'=(x_1,\ldots,x_{n-1})$，$G_j=\int_{\mathbb R}F_j\,dx_n$（$j<n$），余下的积分至多为

$$
\int_{\mathbb R^{n-1}} F_n(x')^{1/(n-1)}
\prod_{j<n}G_j(\widehat{x'}_j)^{1/(n-1)}\,dx'
\le
\|F_n\|_1^{1/(n-1)}
\left(\int_{\mathbb R^{n-1}}\prod_{j<n}G_j(\widehat{x'}_j)^{1/(n-2)}\,dx'\right)^{(n-2)/(n-1)} .
$$

最后一步用了共轭指数 $n-1$ 和 $(n-1)/(n-2)$。括号内恰是低一维的平均引理，且 $\|G_j\|_1=\|F_j\|_1$，归纳完成。

现在 $\int F_j\,d\widehat x_j=\|\partial_j\phi\|_1$。对积分估计的两边取 $(n-1)/n$ 次方，再用几何平均不超过算术平均，便得到课本式 (20) 的范数形式

$$
\boxed{\quad\|\phi\|_{n/(n-1)}
\le \left(\prod_{j=1}^n\|\partial_j\phi\|_1\right)^{1/n}
\le \frac1n\sum_{j=1}^n\|\partial_j\phi\|_1.\quad}
$$

对照第 103 页，可直接取辅助函数 $u_j=F_j^{1/(n-1)}$，于是 $\|u_j\|_{L^{n-1}(\mathbb R^{n-1})}^{n-1}=\|\partial_j\phi\|_1$。截图中定义 $u_j$ 的外层求和指标 $i$ 没有出现在被积函数中，照抄会白白多出因子 $n$。板书对有界立方体的一维估计还含 $|u|$ 的积分项，因为在一条坐标线上的初值可能非零。此处的紧支撑已经给出了零初值。

### 第二步　对 $|u|^s$ 用端点估计，得到一阶 $1<p<n$

设 $p'=p/(p-1)$，$p^*=np/(n-p)$。想把刚证明的 $\|w\|_{n/(n-1)}$ 用到 $w=|u|^s$ 上。为使左端为 $\|u\|_{p^*}^s$，必须取

$$
s\frac{n}{n-1}=p^*,\qquad
s=\frac{p(n-1)}{n-p}>1 .
$$

**板书作业②：求 $|u|^s$ 的导数。** 对实值光滑函数 $u$，标量函数 $h(a)=|a|^s$ 在 $a>0$ 时导数为 $sa^{s-1}$，在 $a<0$ 时为 $-s|a|^{s-1}$，在 $0$ 处有 $h'(0)=\lim_{t\to0}|t|^s/t=0$。因此

$$
\partial_j |u|^s=
\begin{cases}
s|u|^{s-2}u\,\partial_j u,& u\ne0,\\
0,&u=0.
\end{cases}
\qquad
|\partial_j |u|^s|\le s|u|^{s-1}|\partial_j u|.
$$

当 $1<s<2$ 时，分情形书写避免在零点单独计算 $|u|^{s-2}$。若 $u$ 取复值，则非零点的 $u\,\partial_j u$ 换成 $\operatorname{Re}(\overline u\,\partial_j u)$，同一绝对值估计仍成立。若 $u\in C_c^\infty$，则 $|u|^s\in C_c^1$。第一步的证明只用一阶连续可微与紧支撑，对它仍然有效。

Hölder 能配平指数，原因是

$$
s-1=\frac{n(p-1)}{n-p},\qquad
(s-1)p'=\frac{np}{n-p}=p^*.
$$

先用第一步，再用刚才的求导式和 Hölder 的共轭指数 $p',p$，逐行得到

$$
\begin{aligned}
\|u\|_{p^*}^{\,s}
&=\big\||u|^s\big\|_{n/(n-1)}\\
&\le C s\sum_{j=1}^n\int_{\mathbb R^n}|u|^{s-1}|\partial_j u|\,dx\\
&\le C s\,\|u\|_{(s-1)p'}^{\,s-1}\sum_{j=1}^n\|\partial_j u\|_p\\
&\le C(n,p)\,\|u\|_{p^*}^{\,s-1}|u|_{1,p}.
\end{aligned}
$$

非零测试函数的 $L^{p^*}$ 范数正且有限，两边可约去 $\|u\|_{p^*}^{\,s-1}$。零函数直接满足不等式。于是 $\|u\|_{p^*}\le C(n,p)|u|_{1,p}$。

### 第三步　把一阶不等式用到导数上，得到一般 $m$

设 $mp<n$。定义

$$
r_0=p,\qquad \frac1{r_j}=\frac1p-\frac jn,\qquad
r_j=\frac{np}{n-jp}\quad(0\le j\le m).
$$

对 $j<m$，有 $1/r_j>1/n$，所以 $1\le r_j<n$，可以使用刚证明的一阶不等式，输出指数恰是 $r_{j+1}$。对每个 $|\beta|=m-j-1$ 的 $D^\beta u$ 应用它，得到

$$
\|D^\beta u\|_{r_{j+1}}\le C\sum_{i=1}^n\|\partial_iD^\beta u\|_{r_j}.
$$

因此每轮降低一阶导数，并把可积指数由 $r_j$ 提高到 $r_{j+1}$。令 $A_j=\sum_{|\alpha|=m-j}\|D^\alpha u\|_{r_j}$。求和得 $A_{j+1}\le C_j A_j$，有限个导数可能被重复计数，其次数已计入常数。由 $A_m\le C A_0$ 和有限维范数的等价性，

$$
\boxed{\quad\|u\|_{np/(n-mp)}\le C(n,m,p)|u|_{m,p}.\quad}
$$

例如 $n=5,m=2,p=2$，各步指数为 $2,\ 10/3,\ 10$。先由二阶导数的 $L^2$ 范数控制一阶导数的 $L^{10/3}$ 范数，再控制原函数的 $L^{10}$ 范数。取 $p=1$ 时，递推的第一轮由第一步提供。

**回到 $W_0^{m,p}(\Omega)$。** 对 $\phi\in C_c^\infty(\Omega)$ 作零延拓，§4.31 直接给 $\|\phi\|_{L^{p^*}(\Omega)}\le C|\phi|_{m,p,\Omega}$。若 $\phi_\ell\to u$ 于 $W^{m,p}(\Omega)$，两两之差满足同一估计，因此 $\phi_\ell$ 在 $L^{p^*}(\Omega)$ 中是 Cauchy 列。其极限与 $u$ 作为分布相同，从而几乎处处相同。这个论证适用于任意开集上的 $W_0^{m,p}$。

<a id="s432"></a>

## §4.32　Aubin–Talenti 最佳常数（了解）

当 $m=1$、$1<p<n$，固定逐点欧氏梯度长度。§4.31 说明存在有限常数，§4.32 问其中最小的一个。它等于

$$
K_{\rm opt}=\sup_{0\ne u\in C_c^\infty(\mathbb R^n)}
\frac{\|u\|_{np/(n-p)}}{\|\nabla u\|_p}.
$$

对称递减重排保持各超水平集的测度，故保持 $L^{p^*}$ 范数，并使梯度的 $L^p$ 范数不增。在由测试函数按梯度范数完备化得到的齐次空间中，达到最佳比值的一族函数为

$$
U(x)=c\bigl(a+b|x-x_0|^{p/(p-1)}\bigr)^{1-n/p},
\qquad a,b>0,\quad c\ne0,\quad x_0\in\mathbb R^n .
$$

这些函数有无限支撑，但可用紧支撑光滑函数逼近到最佳比值。§4.31 决定了指数 $p^*$，改进右端常数则是这里的极值问题。原论文给出了显式常数与径向极值函数。[Talenti, *Best constant in Sobolev inequality* (1976)](https://doi.org/10.1007/BF02418013)

<details>
<summary>查阅第 104 页的最佳常数公式</summary>

$$
K_{\rm opt}=\pi^{-1/2} n^{-1/p}
\left(\frac{p-1}{n-p}\right)^{1/p'}
\left(
\frac{\Gamma(1+n/2)\Gamma(n)}
{\Gamma(n/p)\Gamma(1+n-n/p)}
\right)^{1/n}.
$$

其中 $1/p+1/p'=1$，$\Gamma(z)=\int_0^\infty t^{z-1}e^{-t}\,dt$（$z>0$）。这条数值公式对应 $\|\nabla u\|_p=(\int_{\mathbb R^n}(\sum_{i=1}^n|\partial_i u(x)|^2)^{p/2}\,dx)^{1/p}$。

</details>

<a id="s441"></a>

## §4.41　次临界情形下，截面上的可积指数有上限

教材第 108 页 §4.40 引出嵌入的最优性，第 111 页的批注把 **4.41–4.44 的反例**列为“可能考”。这四题都在区域内部取一个小球，把函数的异常行为集中在球心。这样，即使区域是光滑的球，它们也能说明指数的限制。

**截断和极坐标。** 平移坐标，令 $0\in\Omega$，取 $R>0$ 使 $\overline{B_{2R}}\subset\Omega$，其中 $B_R=B(0,R)$。取 $\eta\in C_c^\infty(B_{2R})$，使 $\eta=1$ 于 $B_R$。下面每个局部模型 $v$ 都定义在穿孔球 $0<|x|<2R$ 上。取 $u=\eta v$ 并在球外补零，原点的函数值按需指定。环带 $R\le |x|<2R$ 上的所有有关导数都可积，问题集中到 $r=|x|\downarrow0$。在 $d$ 维球内，

$$
\int_{B_R^{\,d}} F(|x|)\,dx
= |S^{d-1}|\int_0^R F(r)r^{d-1}\,dr,\qquad
\int_0^R r^{a-1}\,dr<\infty\quad\Longleftrightarrow\quad a>0 .
$$

这里 $F\ge0$ 可测。临界值 $a=0$ 给出发散积分 $\int_0^R dr/r$。以下要留意两种维数，Sobolev 范数用环境维数 $n$，截面上的积分用截面维数 $k$。

**要反驳的加强。** 设 $mp<n$，$1\le k\le n$。取经过球心的 $k$ 维平面 $H$，写 $\Omega_k=\Omega\cap H$，平面上用 $k$ 维测度。记

$$
p_k^*=\frac{kp}{n-mp}.
$$

给定有限的 $q\ge1$ 且 $q>p_k^*$，构造 $u\in W^{m,p}(\Omega)$，使其在截面上的自然取值不属于 $L^q(\Omega_k)$。这个上限反例本身适用于所有上述 $k$。正向迹定理仍需它自己的维数条件。

**第一步，找出进入源空间的条件。** 令 $v(x)=r^\mu$。对 $x\ne0$，$D^\alpha v$ 齐次次数为 $\mu-j$，其中 $j=|\alpha|$。这是因为从 $v(tx)=t^\mu v(x)$ 对 $x$ 求 $j$ 次偏导后，左侧多出 $t^j$。在单位球面上导数有界，因此

$$
|D^\alpha v(x)|\le C_\alpha r^{\mu-j},\qquad
\int_{B_R}|D^\alpha v|^p\,dx
\le C_\alpha'\int_0^R r^{(\mu-j)p+n-1}\,dr .
$$

对 $0\le j\le m$，最严格的要求出现在 $j=m$，所以 **$\mu>m-n/p$ 足以推出 $u\in W^{m,p}(\Omega)$**。这里也要确认穿孔球上的导数就是弱导数。在 $B_R\setminus\overline{B_\varepsilon}$ 对测试函数逐次分部积分，从第 $j-1$ 阶到第 $j$ 阶时，内球面项的绝对值至多为 $C\varepsilon^{n-1}\varepsilon^{\mu-j+1}=C\varepsilon^{n+\mu-j}$。由 $\mu>m-n/p$ 和 $p\ge1$ 知 $n+\mu-j>0$，故球面项趋于零。这样排除了集中在原点的额外分布项。

**第二步，找出目标范数发散的条件。** 在 $H\cap B_R$，可用 $k$ 维极坐标，而 $u=r^\mu$，所以

$$
\int_{\Omega_k}|u|^q\,d\mathcal H^k
\ge |S^{k-1}|\int_0^R r^{\mu q+k-1}\,dr .
$$

右边的小球积分发散当且仅当 $\mu q+k\le0$。球外其余部分光滑且紧支撑，积分有限。与第一步合起来，$\mu$ 的选择条件就是

$$
m-\frac np<\mu\le-\frac kq .
$$

因为 $m-n/p=-(n-mp)/p$，这个区间非空恰好要求 $q>kp/(n-mp)$。考试中可直接取 $\mu=-k/q$，此时截面积分恰好按 $dr/r$ 发散。在 $q=p_k^*$ 时两端重合，严格的左端条件无法满足。若目标是 $L^\infty$，取 $m-n/p<\mu<0$ 即可。由于任意小球中的函数值在正测度集上任意大，这个模型也给出体内没有有界连续代表的例子。

**为何这也能严格排除连续迹算子？** $k<n$ 时，随意修改函数在 $H$ 上的值不会改变它的 $n$ 维等价类。可取光滑径向截断，把上述 $u$ 在 $B_\varepsilon$ 内切为零，在 $B_{2\varepsilon}$ 外保持原样，所得 $u_\varepsilon\in C_c^\infty(\Omega)$。由乘积公式及上面的幂次计算，

$$
\|D^\alpha(u-u_\varepsilon)\|_{L^p(\Omega)}
\le C_\alpha\varepsilon^{\mu-j+n/p}\longrightarrow0,\qquad j=|\alpha|\le m .
$$

但 $u_\varepsilon|_H$ 的 $L^q$ 范数至少包含 $2\varepsilon<r<R$ 上的积分贡献，随 $\varepsilon\downarrow0$ 趋于无穷。这与任何在光滑函数上等于通常限制的连续迹算子相矛盾。

**算一组数。** $n=3,\ m=1,\ p=2,\ k=2$ 时，体内临界指数为 $6$，平面临界指数为 $4$。想把平面目标提高到 $L^5$，就试 $u=\eta r^{-2/5}$。梯度平方的体积分近似 $\int_0^R r^{-4/5}\,dr<\infty$，函数五次方的平面积分近似 $\int_0^R dr/r=\infty$。同一个奇性在三维体积和二维面积下给出了不同的结果。

<a id="s442"></a>

## §4.42　超临界情形下，Hölder 指数有上限

设 $(m-1)p<n<mp$，记 $\sigma=m-n/p\in(0,1)$。在 §4.27 的区域条件下，可得 $C^{0,\sigma}$ 正则性。若想把指数提高到 $\sigma<\lambda\le1$，仍试上一节的 $u=\eta r^\mu$，这次取

$$
\sigma<\mu<\lambda,\qquad u(0)=0 .
$$

左边的不等式保证所有 $m$ 阶及以下弱导数属于 $L^p$。因为 $\mu>0$，$u$ 在原点连续；但右边的不等式给出

$$
\frac{|u(x)-u(0)|}{|x|^\lambda}
=r^{\mu-\lambda}\longrightarrow\infty .
$$

所以它的 $\lambda$ 阶 Hölder 半范数是无穷大。不能靠更换代表来消除这一现象，因为两个连续函数若在开集上几乎处处相等，就处处相等。对照 4.41，在那里选 $\mu<0$ 让函数值本身变大，此处选 $\mu>0$，函数值趋于零，但趋于零的速度不足以满足所要求的 Hölder 估计。

<a id="s443"></a>

## §4.43　临界情形下，所有允许的有限指数仍不能给出有界性

设 $mp=n$ 且 $p>1$。在正向嵌入定理的区域条件下，每个 $p\le q<\infty$ 都有 $W^{m,p}(\Omega)\hookrightarrow L^q(\Omega)$。要检验能否取 $q=\infty$，现在 $m-n/p=0$，4.41 的负幂构造已无法同时保证最高阶导数可积。取一个比任何负幂增长都慢的函数，令

$$
L(r)=\log(4R/r),\qquad \ell(r)=\log L(r),\qquad
u(x)=\eta(x)\ell(|x|).
$$

对 $0<r<R$ 有 $L(r)\ge\log4>1$。$\ell(r)\to\infty$，所以在取值超过任意给定常数的小球上都有正测度，$u\notin L^\infty$。原点在区域内部，任一连续函数在该点附近有界，因而 $u$ 也没有连续代表。

**板书中的二维 $H^1$ 例子。** 先取 $n=2,m=1,p=2$，此时 $H^1=W^{1,2}$。在 $0<|x|<R$，

$$
\ell'(r)=-\frac1{rL(r)},\qquad
\nabla u(x)=-\frac{x}{r^2L(r)} .
$$

极坐标和换元 $s=L(r)$ 给出 $ds=-dr/r$，所以

$$
\int_{B_R} |\nabla u|^2\,dx
= 2\pi\int_0^R\frac{dr}{rL(r)^2}
= 2\pi\int_{\log4}^{\infty}\frac{ds}{s^2}
=\frac{2\pi}{\log4}.
$$

函数自身也平方可积，因为 $\int_0^R r|\ell(r)|^2 dr=(4R)^2\int_{\log4}^{\infty} e^{-2s}|\log s|^2 ds<\infty$。截断后这是一个具有有限 $H^1$ 范数、却在原点附近本质无界的函数。板书中的 $\log|\log r|$ 是同一局部构造，取 $4R/r$ 可让两层对数在所用球内都有定义。

**为什么同一个例子适用于高阶？** 设 $j=|\alpha|\ge1$。把 $\theta=x/r$ 作为角变量。第一次微分后导数是 $r^{-1}L^{-1}$ 乘一个光滑有界角因子。继续求导时，微分 $r^{-j}$ 或角因子都会多产生一个 $r^{-1}$，而微分 $L^{-h}$ 会给出 $r^{-1}L^{-h-1}$ 乘角因子。因此 $D^\alpha\ell$ 是有限个 $r^{-j}L^{-h}$ 乘光滑角因子之和，其中 $1\le h\le j$。在 $B_R$ 内有

$$
|D^\alpha\ell(|x|)|\le C_\alpha r^{-j}L(r)^{-1}.
$$

对 $1\le j<m$，$n-jp>0$，单靠 $r^{n-jp-1}$ 即可积。对 $j=m$，$n-mp=0$，剩下

$$
\int_{B_R}|D^\alpha u|^p\,dx
\le C\int_0^R\frac{dr}{rL(r)^p}
=C\int_{\log4}^\infty s^{-p}\,ds<\infty .
$$

此处正好用到 $p>1$。零阶项的换元同二维例子的计算，只需把 $e^{-2s}$ 换成 $e^{-ns}$。为验证弱导数，第一次分部积分的内球面项为 $O(\varepsilon^{n-1}|\ell(\varepsilon)|)$；第 $j$ 次（$2\le j\le m$）为 $O(\varepsilon^{n-j}/L(\varepsilon))$。因为 $n=mp>m$，这些项都趋于零。结论是 $u\in W^{m,p}(\Omega)$。在 $p=1,\ m=n$ 时要回到定理 4.12 的特殊端点；上面的 $\int ds/s$ 已发散，不能用此论证排除该端点。

<a id="s444"></a>

## §4.44　导数处在临界阶时，Lipschitz 端点可能失败

设 $(m-1)p=n$ 且 $p>1$。§4.27 给出每个 $0<\lambda<1$ 的 Hölder 估计。为检验 $\lambda=1$，需要构造一个**连续且属于 $W^{m,p}$，但差商无界**的函数。

**先核对教材第 111 页的原式。** 该页取 $v(x)=r\ell(r)$，它在原点的 Lipschitz 差商确实趋于无穷，但它的 Sobolev 归属在允许的参数下会失败。例如 $n=2,\ m=2,\ p=2$ 时，令 $h(r)=r\ell(r)$。在穿孔圆盘上，径向函数的 Hessian 为

$$
D^2h=h''(r)\,\theta\otimes\theta+
\frac{h'(r)}{r}\big(I-\theta\otimes\theta\big),\qquad \theta=x/r .
$$

切向特征值为 $h'(r)/r=(\ell(r)-1/L(r))/r$。在充分小的 $0<r<R_0$ 上，$h'(r)\ge\ell(r)/2$ 且 $\ell(r)\ge1$。因此 Hessian 的平方积分至少为常数乘

$$
\int_0^{R_0}\frac{\ell(r)^2}{r}\,dr=\infty .
$$

所以书上这个径向公式不能证明一般命题。保留同样的对数增长，只把 $r$ 换成线性坐标 $x_1$，就能证明所需结论。

**可用于答题的构造。** 沿用 4.43 的 $L,\ell,\eta$，令

$$
u(x)=\eta(x)x_1\ell(|x|),\qquad u(0)=0 .
$$

1. **连续性及差商。** 因为 $r\ell(r)\to0$，函数在原点连续。但沿第一坐标轴 $x=te_1$（$0<t<R$），
   
   $$
   \frac{|u(te_1)-u(0)|}{t}=\ell(t)\longrightarrow\infty .
   $$
   
   所以 $u$ 的 Lipschitz 半范数无穷大。
2. **Sobolev 归属。** 一阶导数为 $\partial_i(x_1\ell)=\delta_{i1}\ell+x_1\partial_i\ell$，绝对值至多 $|\ell|+C/L$，属于 $L^p(B_R)$。对 $2\le j=|\alpha|\le m$，由于线性函数 $x_1$ 的二阶以上导数全部为零，乘积公式只剩
   
   $$
   D^\alpha(x_1\ell)=x_1D^\alpha\ell+
   \alpha_1D^{\alpha-e_1}\ell,\qquad
   |D^\alpha(x_1\ell)|\le C_\alpha r^{1-j}L(r)^{-1}.
   $$
   
   当 $\alpha_1=0$ 时直接略去第二项。这里 $j-1\ge1$，两项都能利用 4.43 中至少带一个 $L^{-1}$ 的导数估计。对 $j<m$，$n-(j-1)p>0$；对 $j=m$，恰有 $n=(m-1)p$，故最高阶积分仍由 $\int_0^R dr/(rL^p)<\infty$ 控制。零阶函数连续且紧支撑，自然属于 $L^p$。
3. **穿过原点。** $n=(m-1)p>m-1$，所以 $n\ge m\ge2$。逐次分部积分时，第 1、2 次的内球面项分别为 $O(\varepsilon^n|\ell(\varepsilon)|)$ 和 $O(\varepsilon^{n-1}(|\ell(\varepsilon)|+1))$；第 $j\ge3$ 次至多为 $O(\varepsilon^{n+1-j}/L(\varepsilon))$。它们都趋于零，故上面的导数确实是弱导数。

这样就有 $u\in W^{m,p}(\Omega)$ 且 $u\notin C^{0,1}(\overline\Omega)$。4.43 让函数值以双对数速度发散，4.44 使函数值回到零，同时沿一条坐标轴保留同样发散的差商。例中的 $p>1$ 同样重要；当 $p=1,\ m-1=n$ 时，4.27 允许 $\lambda=1$。

<a id="s445"></a>

## §4.45　区域在无穷远处变窄会发生什么

前四个反例的支撑都能放在区域内部的一个小球里。把外面的边界修得再光滑，也无法消除球心附近的幂次或对数奇性。§4.45 提出另一个问题：即使指数落在定理 4.12 原本允许的范围，如果区域不能容纳统一大小的内锥，还能得到什么估计？

无界区域 $\Omega$ **在无穷远处变窄**，这里指

$$
\lim_{\substack{x\in\Omega\\ |x|\to\infty}}
       \operatorname{dist}(x,\partial\Omega)=0.
$$

例如二维区域 $\Omega=\{(s,t):|t|<e^{-s^2}\}$。其上、下边界分别是一条光滑曲线。固定横坐标 $s$，任意域内点到边界的距离至多为 $e^{-s^2}$。随着 $|s|\to\infty$，任意固定半径的圆盘都放不进这部分区域，而固定形状和高度的内锥里可以放入一个固定半径的圆盘，故统一锥条件失败。这个例子的面积为 $2\int_{\mathbb R}e^{-s^2}\,ds<\infty$。教材下一条定理 4.46 进一步说明：**无界且体积有限**时，对 $1\le p<q<\infty$，一般的 $W^{m,p}(\Omega)$ 无法连续嵌入 $L^q(\Omega)$。

另一种障碍是边界带有指数级尖点，例如尖端附近形如 $0<s<1,\ |t|<e^{-1/s}$。这说明为什么定理的区域假设要给出统一的宽度。本节掌握这两种几何现象即可；仅凭“锥条件失败”不能断定某个指定嵌入一定失败。<a id="review"></a>


