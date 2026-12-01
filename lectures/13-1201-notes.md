# Sobolev 嵌入定理 · §4.16–4.25 课堂复习笔记

这节课证明定理 4.12 第一部分的几个情形。贯穿全课的例子是三维空间中的一阶导数。若 $p>3$，它与函数的 $L^p$ 范数一起可以控制点值；若 $p=2$，可以控制整个区域上的 $L^6$ 范数，或一张平面截面上的 $L^4$ 范数；降到 $p=1$ 时，仍能控制整个区域上的 $L^{3/2}$ 范数，但证明需要利用各个坐标方向的导数。**维数、积分指数和导数阶数共同决定能控制什么。**


[点值与截断势](#point) · [弱型到强型](#weak) · [临界插值作业](#critical) · [平均引理两道作业](#average) · [第 97 页勘误与证明](#endpoint) · [高阶迹与复习题](#higher)

| 教材 | 对照批注时应能独立完成的事 |
|---|---|
| §4.16，第 89 页 | 判断势核在零点附近的可积性，算三维单位球的具体例子，从点值估计得到连续代表与平面上的估计 |
| §4.17，第 90 页 | 解释为什么把幂拆成两部分，亲自找出辅助指数 $s$ 的取值区间 |
| **§4.18，第 90–92 页，星标** | 写出远近分割、超水平集估计和两条倒数插值等式，说明从弱型到强型究竟用了哪两个估计 |
| §4.19–4.20，第 92 页 | 在亚临界情形拼接两个强范数，在临界情形完成页边作业中的参数选取 |
| §4.21–4.22，第 93、95 页 | 读懂图 2，说明锥条件怎样给出可以沿坐标线积分的几何区域 |
| **§4.23，第 95–96 页，星标及作业** | 先手算三维三个因子的情形，再用混合范数 Hölder 写一般证明，并解释组合数 |
| **§4.24，第 96–98 页，板书及勘误** | 从一维微积分证明 $W^{1,1}$ 的端点估计，核对每个 $n-1$ 次幂和每个根号 |
| §4.25，第 98 页 | 把一阶结论逐个用于导数，算出 $k/(n-m)$，并补齐无界区域上 $q=1$ 的理由 |

## 预备知识与记号

1. **嵌入要落实为一个不等式。** $\Omega\subset\mathbb R^n$ 是开集，满足锥条件意指存在一个固定高度、固定正开角的有限锥，使每个 $x\in\Omega$ 都是某个与之全等且包含于 $\Omega$ 的锥 $C_x$ 的顶点。$W^{m,p}(\Omega)$ 中的元素及其 $m$ 阶以内的弱偏导数都属于 $L^p$。写 $D^\alpha$ 表示按多重指标 $\alpha$ 求导，$|\alpha|$ 是总阶数，$D^0u=u$。本讲可以使用等价范数 $\|u\|_{W^{m,p}}=\sum_{|\alpha|\le m}\|D^\alpha u\|_p$。嵌入的常数可以依赖维数、指数及固定锥的形状和大小，但须对全部 $u$ 通用。
2. **截面、投影与迹。** $H$ 是 $k$ 维仿射平面，$\Omega_k=\Omega\cap H$ 是截面，$\mu_k$ 是 $H$ 上的 $k$ 维 Lebesgue 测度。在 §4.23 中会改用坐标投影 $\pi_\kappa\Omega$，即把 $\Omega$ 中每个点投影过去。这两个集合的构造不同。$k<n$ 时整个 $H$ 的 $n$ 维测度为零，任取一个 $L^p(\Omega)$ 代表再逐点限制会依赖代表。若光滑函数的限制满足统一的 Sobolev 范数估计，就用光滑逼近在目标范数中的极限定义迹 $\operatorname{Tr}_H u$。对不同逼近列之差应用同一估计，便得到唯一性。
3. **两个积分工具。** 对 $1<p<\infty$，共轭指数 $p'=p/(p-1)$，Hölder 不等式给出 $\int|fg|\le\|f\|_p\|g\|_{p'}$。$p=1$ 时第二因子用本性上确界。下文换积分顺序时常用 Tonelli 定理，因为取过绝对值的被积函数非负。球上一层半径为 $t$ 的薄壳产生体积因子 $t^{d-1}\,dt$，故在 $d$ 维，$\int_0^r t^{b+d-1}\,dt$ 有限当且仅当 $b>-d$，而 $\int_r^\infty t^{b+d-1}\,dt$ 有限当且仅当 $b<-d$。等号处出现对数发散。
4. **本课用两种插值。** 若同一个函数 $f$ 的两个强范数已知，且 $1/q=\theta/a+(1-\theta)/b$，则 $\|f\|_q\le\|f\|_a^\theta\|f\|_b^{1-\theta}$（定理 2.11）。$a,b<\infty$ 且 $0<\theta<1$ 时，对 $|f|^{\theta q}|f|^{(1-\theta)q}$ 用 Hölder 即得。另一方面，算子 $T$ 是**弱型** $(a,b)$（$b<\infty$），指对所有 $t>0$ 有 $\mu\{|Tf|>t\}\le(C\|f\|_a/t)^b$；**强型**则要求 $\|Tf\|_b\le C\|f\|_a$。切比雪夫不等式直接给出强型蕴含弱型。§4.18 会利用同一个算子在两个指数对处的弱型估计，通过 Marcinkiewicz 定理 2.58 得到中间指数对的强型估计。只在一个指数对上证明弱型，还缺少这一步。

<a id="point"></a>

## §4.16　超临界时怎样从积分得到点值

先令定理 4.12 中 $j=0$，取 $u\in C^\infty(\Omega)\cap W^{m,p}(\Omega)$，固定 $x\in\Omega$。记 $C_{x,r}=C_x\cap\overline B_r(x)$，$\rho$ 为锥的固定高度。上一课对沿线段的 Taylor 公式做锥内平均，得到了 §4.15 的出发式

$$
|u(x)|\le C\left[
 \sum_{|\alpha|<m}r^{|\alpha|-n}\int_{C_{x,r}}|D^\alpha u(y)|\,dy+
 \sum_{|\alpha|=m}\int_{C_{x,r}}|D^\alpha u(y)|\,|x-y|^{m-n}\,dy
\right],\quad 0<r\le\rho. \tag{8}
$$

**为什么出现门槛 $mp>n$？** 取 $r=\rho$。对低阶项用 Hölder 和 $|C_{x,\rho}|=c\rho^n$，得到系数 $c^{1/p'}\rho^{|\alpha|-n/p}$。对最高阶项要计算核的 $L^{p'}$ 范数。用球放大积分区域，第 89 页右侧批注给出的径向积分为

$$
\int_{B_\rho(x)} |x-y|^{(m-n)p'}\,dy
=|\mathbb S^{n-1}|\int_0^\rho t^{(m-n)p'+n-1}\,dt .
$$

对 $1<p<\infty$，收敛条件是 $(m-n)p'+n>0$。把它除以 $p'$ 后正好是 $m-n/p>0$。取 $1/p'$ 次幂，核范数就等于固定常数乘 $\rho^{m-n/p}$。所有 $\rho$ 的幂均可并入常数，故先有局部估计，再有全域估计

$$
|u(x)|\le C\sum_{|\alpha|\le m}\|D^\alpha u\|_{L^p(C_{x,\rho})}. \tag{10}
$$

因 $C_{x,\rho}\subset\Omega$，立刻得到

$$
|u(x)|\le C\|u\|_{W^{m,p}(\Omega)}. \tag{9}
$$

**$p=1$ 单独计算。** 当 $m=n$ 时核恒等于 $1$，式 (8) 的最高阶项直接由 $L^1$ 范数控制。这解释了临界的特殊结论 $W^{n,1}\hookrightarrow C_B^0(\Omega)$。若 $m>n$，核也在固定球内有界；若 $p>1$ 且 $mp=n$，上面的径向积分则是 $\int_0^\rho dt/t$。这几个等号不能互换。

**从光滑函数到连续代表。** 取 $u_i\to u$ 于 $W^{m,p}(\Omega)$ 的光滑逼近。对 $u_i-u_j$ 应用式 (9)，得到一致 Cauchy 列，所以 $u_i$ 一致收敛到有界连续函数 $\tilde u$。又因 $u_i\to u$ 于 $L^p$，存在子列几乎处处收敛到 $u$，从而 $\tilde u=u$ 几乎处处。任意两个几乎处处相等的连续函数在开集上必处处相等。这样便给 $u(x)$ 选定了唯一的连续代表。$C_B^0(\Omega)$ 在此要求域内连续、有界。

**第 89 页右下角的小球图。** 想把点值估计积到可能无界的平面上，应保留式 (10) 的局部性。记 $g_\alpha$ 为 $|D^\alpha u|$ 在域外补零所得函数。将局部锥放大为球，利用有限和的 $p$ 次幂估计，再换序，得到

$$
\begin{aligned}
\int_{\Omega_k}|u(x)|^p\,d\mu_k(x)
&\le C\sum_{|\alpha|\le m}\int_{\Omega_k}\int_{B_\rho(x)}g_\alpha(y)^p\,dy\,d\mu_k(x)\\
&=C\sum_{|\alpha|\le m}\int_{\mathbb R^n}g_\alpha(y)^p\,
       \mu_k\bigl(\Omega_k\cap B_\rho(y)\bigr)\,dy\\
&\le C |B_1^k|\rho^k\sum_{|\alpha|\le m}\|D^\alpha u\|_p^p .
\end{aligned}
$$

固定 $y$ 后，允许的 $x$ 同时满足 $x\in\Omega_k$ 与 $|x-y|<\rho$。这一小片平面的 $k$ 维体积至多是半径 $\rho$ 的 $k$ 维球的体积，与 $y$ 无关。结合式 (9) 给出的 $L^\infty$ 控制，插值得到 $W^{m,p}(\Omega)\to L^q(\Omega_k)$，$p\le q\le\infty$。一般 $j$ 可对所有 $|\beta|\le j$ 的 $D^\beta u$ 应用零阶结论，截面上取切向导数。


## §4.17　截断势核在平面上的估计

定义 $\chi_r=\mathbf1_{\{|z|<r\}}$，$\omega_m(z)=|z|^{m-n}$。下文写 $K_r=\chi_r\omega_m$，即只保留半径 $r$ 内的势核。卷积为

$$
(K_r*|v|)(x)=\int_{B_r(x)}|v(y)|\,|x-y|^{m-n}\,dy .
$$

在 $1\le m\le n$、$0<r\le1$ 时，球内有 $|z|^{m-n}\ge1$，故 $\chi_r\le K_r\le\omega_m$ 几乎处处。**引理 4.17** 给出，对 $1\le p<\infty$，$1\le k\le n$，$n-mp<k$，任意 $k$ 维平面 $H$ 与 $r>0$，

$$
\|K_r*|v|\|_{L^p(H)}
\le C r^{m-(n-k)/p}\|v\|_{L^p(\mathbb R^n)}. \tag{11}
$$

注意输入积分用 $n$ 个变量，输出积分只用 $k$ 个。半径的幂为 $m$ 减去余维 $n-k$ 除以 $p$；下面的计算说明这个损失出在哪里。

**第一步，在 $n$ 维球内拆核。** 选择 $\max(0,n/p-m)<s<k/p$，由假设这个区间非空。把核写为 $|x-y|^{-s}|x-y|^{s+m-n}$，让第一项跟 $v$ 留在一起。$p>1$ 时 Hölder 给出

$$
(K_r*|v|)(x)\le
 \left(\int_{B_r(x)} |v(y)|^p|x-y|^{-sp}\,dy\right)^{1/p}
 \left(\int_{B_r(x)}|x-y|^{(s+m-n)p'}\,dy\right)^{1/p'}.
$$

第二个因子用 $n$ 维极坐标积分，结果为 $C r^{s+m-n/p}$，有限性要求 $s+m-n/p>0$。对 $p=1$，可用 $|x-y|^{s+m-n}\le r^{s+m-n}$ 代替 Hölder；上述选择使指数为正。

**第二步，在 $k$ 维平面上换序。** 取 $p$ 次幂，先对 $x\in H$ 积分，再交换 $x,y$ 的积分顺序，留下的内层积分为

$$
J(y)=\int_{H\cap B_r(y)} |x-y|^{-sp}\,d\mu_k(x)
 \le C\int_0^r t^{k-1-sp}\,dt=C' r^{k-sp}.
$$

即使 $y\notin H$ 也成立。令 $y_0$ 为它在 $H$ 上的垂足，$|x-y|\ge|x-y_0|$，并且 $H\cap B_r(y)\subset H\cap B_r(y_0)$。对后一个球用 **$k$ 维**极坐标即可。这一步要求 $sp<k$。这就说明为什么同一个 $s$ 要同时大于 $n/p-m$ 而小于 $k/p$。代回，

$$
\|K_r*|v|\|_{L^p(H)}^p
\le C r^{(s+m)p-n}r^{k-sp}\|v\|_p^p
=C r^{mp-n+k}\|v\|_p^p .
$$

取 $p$ 次根得到式 (11)。令 $r=1$，便能同时控制 $\chi_1*|v|$ 和 $K_1*|v|$（前一个核的比较使用 $m\le n$）。这里允许 $p=1$；下一条引理研究**全空间**势核的更高目标指数，需要重新判断端点。

![左图显示球在平面上的截段及垂足，右图显示单位正方形沿坐标线提供的平均区间](assets/plane-and-fibers.png)

左图取 $n=2,k=1$，线段 $xy$ 的长度至少是 $x$ 到垂足的距离。右图供读 §4.24 时对照，那时固定的是其余坐标，变化的是沿这条线的积分变量。

<a id="weak"></a>

## §4.18 完整势核在平面上的估计（第 90–92 页）

设 $m\ge1$，$1<p<n/m$，$H$ 是 $\mathbb R^n$ 中的 $k$ 维仿射平面，并且 $n-mp<k\le n$。记 $\mu_k$ 为 $H$ 上的 $k$ 维 Lebesgue 测度，设

$$
I_m v(x)=\int_{\mathbb R^n}|x-y|^{m-n}|v(y)|\,dy,\qquad
p^*=\frac{kp}{n-mp}.
$$

**式 (12)** 给出 $\|I_m v\|_{L^{p^*}(H)}\le C\|v\|_{L^p(\mathbb R^n)}$。这里的平面可以是整个空间（$k=n$）。先按非负积分定义 $I_m v$，容许取 $+\infty$；估计完成后自然得到它在 $H$ 上几乎处处有限。由于 $m<n$ 且 $|z|<1$ 时 $|z|^{m-n}\ge1$，对非负输入有

$$
\chi_1*|v|\ \le\ (\chi_1\omega_m)*|v|\ \le\ I_m v,\qquad
\omega_m(z)=|z|^{m-n}.
$$

因此控制最后一个就能同时控制前两个。条件 $k>n-mp$ 给出 $p^*>p$。

### 第一步：球外用 Hölder，算出如何选半径

令 $V=\|v\|_{L^p(\mathbb R^n)}$，只需讨论 $V>0$。对任意 $x$ 和任意 $r>0$，球外积分满足

$$
\begin{aligned}
\int_{|x-y|\ge r}|x-y|^{m-n}|v(y)|\,dy
&\le V
\left(|\mathbb S^{n-1}|\int_r^\infty
       s^{(m-n)p'+n-1}\,ds\right)^{1/p'}\\
&\le C_1\,r^{\,m-n/p}V.
\end{aligned}
$$

在无穷远处要求积分中的指数小于 $-1$，即 $(m-n)p'+n<0$，恰好等价于 $mp<n$。§4.16 的积分是从 $0$ 到 $\rho$，检查的是原点，判据方向相反。

现在固定水平 $t>0$。令 $a=n/p-m>0$，选

$$
r=\left(\frac{2C_1V}{t}\right)^{1/a}.
$$

这样对**所有中心 $x$**，球外贡献均至多为 $t/2$。凡是 $I_m v(x)>t$ 的点，其球内贡献就一定大于 $t/2$。半径随 $t$ 变，才能在下一步得出正确的分布函数幂次。

### 第二步：在 $H$ 上估计超水平集，得到弱型

记 $N_r=(\chi_r\omega_m)*|v|$。切比雪夫不等式来自 $\mathbf1_{\{|g|>b\}}\le |g|^p/b^p$。把它与 §4.17 的式 (11) 合用：

$$
\begin{aligned}
\mu_k\{x\in H:I_m v(x)>t\}
&\le\mu_k\{x\in H:N_r(x)>t/2\}\\
&\le (2/t)^p\|N_r\|_{L^p(H)}^p\\
&\le C t^{-p} r^{mp-n+k}V^p
 \le C' r^k
 = C''(V/t)^{p^*}.
\end{aligned}
$$

倒数第二步用 $t=2C_1r^{-a}V$，所以 $t^{-p}V^p$ 等于常数乘 $r^{n-mp}$；最后一步用 $k/a=p^*$。这就是图中标记的 $(*)$。按定义，它表示 $I_m$ 是从 $L^p(\mathbb R^n)$ 到 $H$ 上弱 $L^{p^*}$ 的**弱型 $(p,p^*)$** 估计。

为什么这里还不能写强型？对 $b>0$，把 $|g(x)|^b=\int_0^{|g(x)|}bt^{b-1}\,dt$ 对 $x$ 积分并换序，便有 $\|g\|_b^b=b\int_0^\infty t^{b-1}\mu\{|g|>t\}\,dt$。把刚得的 $Ct^{-p^*}V^{p^*}$ 代入 $b=p^*$ 的右侧，上界含有发散的 $\int_0^\infty dt/t$。教材接下来的插值用到了**相邻的两个输入指数**。

### 第三步：倒数等式怎样给出强型

固定 $m,n,k$，把输入指数暂写成 $s$。上面的证明对开区间

$$
\max\left\{1,\frac{n-k}{m}\right\}<s<\frac nm
$$

中的每个 $s$ 都成立，输出指数为 $s^*=ks/(n-ms)$。取同一区间内 $p_1<p<p_2$，选唯一的 $0<\theta<1$ 使

$$
\frac1p=\frac{1-\theta}{p_1}+\frac{\theta}{p_2}.
$$

**考点是用同一个 $\theta$ 对输出指数插值。** 逐行计算，令 $p_i^*=kp_i/(n-mp_i)$：

$$
\begin{aligned}
\frac{1-\theta}{p_1^*}+\frac{\theta}{p_2^*}
&=(1-\theta)\left(\frac{n}{kp_1}-\frac mk\right)
 +\theta\left(\frac{n}{kp_2}-\frac mk\right)\\
&=\frac nk\left(\frac{1-\theta}{p_1}+\frac{\theta}{p_2}\right)
  -\frac mk\big((1-\theta)+\theta\big)\\
&=\frac{n}{kp}-\frac mk=\frac1{p^*}.
\end{aligned}
$$

$I_m$ 是次线性算子。第二步已经分别证明其弱型 $(p_1,p_1^*)$、$(p_2,p_2^*)$；两端均有 $p_i<p_i^*$，且两输出指数不同。于是由 Marcinkiewicz 插值定理 2.58，得到中间指数的**强型**估计

$$
\boxed{\ \|I_m v\|_{L^{p^*}(H)}
\le C\|v\|_{L^p(\mathbb R^n)}.\ }\tag{12}
$$

### 作业 1（1）：把 $p$ 换成 $1$ 会怎样？

取 $1\le m<n$、$n-m<k\le n$，令 $H=\mathbb R^k\times\{0\}$，取 $v=\mathbf1_{B_1(0)}$。此时 $q_*=k/(n-m)$。当 $x\in H$ 且 $|x|>2$，对 $y\in B_1$ 有 $|x-y|\le 3|x|/2$。由于 $m-n<0$，得到下界 $I_m v(x)\ge c|x|^{m-n}$。于是

$$
\int_H |I_m v|^{q_*}\,d\mu_k
\ge c\int_2^\infty r^{(m-n)q_*+k-1}\,dr
=c\int_2^\infty \frac{dr}{r}=\infty.
$$

所以式 (12) 中完整势的强型结论在 $p=1$ 失效。仍可得弱型 $(1,q_*)$：球外用 $|x-y|^{m-n}\le r^{m-n}$，配合 §4.17 在 $p=1$ 的估计重复前两步即可。§4.24 将利用弱导数满足的沿线积分关系，证明 $W^{1,1}$ 的强嵌入。

### 作业 1（2）：$p>1$ 时的一种替代证明（拓展）

可将问题先降到 $H$ 的维数，然后只在该维数内使用经典的分数积分估计。坐标平移、旋转后，设 $H=\mathbb R^k\times\{0\}$，写 $y=(y',y'')$。定义

$$
d=n-k,\qquad b=m-d/p,\qquad
f(y')=\|v(y',\cdot)\|_{L^p(\mathbb R^d)}.
$$

假设给出 $0<b<k/p$，Fubini 给出 $\|f\|_{L^p(\mathbb R^k)}=V$。若 $d>0$，对每个 $R=|x'-y'|>0$，在法向变量中用 Hölder 并换元 $y''=Rz$。相应的核范数为

$$
\left(\int_{\mathbb R^d}(R^2+|y''|^2)^{(m-n)p'/2}\,dy''\right)^{1/p'}
= C R^{m-n+d/p'}=C R^{b-k}.
$$

常数积分在无穷远处收敛，因为 $n-m-d/p'=k-b>0$。从而

$$
I_m v(x',0)\le C\int_{\mathbb R^k}|x'-y'|^{b-k}f(y')\,dy'.
$$

在 $k=n$ 时直接取 $b=m,f=|v|$。到这里可引用经典 $k$ 维 Hardy–Littlewood–Sobolev 不等式；也可以只引用实变中的 Hardy–Littlewood 极大定理，按如下三步得到所需估计。

1. 记 $Mf(x')$ 为以 $x'$ 为中心的各球上 $|f|$ 的平均值的上确界。在半径 $R$ 的球内，把积分拆成半径在 $[2^{-j-1}R,2^{-j}R)$ 的环带（$j\ge0$）。第 $j$ 项至多为 $C(2^{-j}R)^b Mf(x')$，求和得近端上界 $CR^b Mf(x')$。
2. 球外用 Hölder，与本节第一步相同，得上界 $CR^{b-k/p}\|f\|_p$。取 $R=(\|f\|_p/Mf(x'))^{p/k}$ 平衡两项，得到点态上界 $C(Mf)^{1-bp/k}\|f\|_p^{bp/k}$。零函数单独处理；对非零 $f$，极大定理保证 $0<Mf<\infty$ 几乎处处。
3. 因 $1/p^*=1/p-b/k$，有 $(1-bp/k)p^*=p$。取 $L^{p^*}(\mathbb R^k)$ 范数，再用极大定理 $\|Mf\|_p\le C_p\|f\|_p$（$p>1$），便得到式 (12)。这条证明所需的额外实变工具是极大定理。

补充阅读可对照经典分数积分不等式的陈述及其尺度条件。[J. K. Hunter，《Notes on Partial Differential Equations》，附录 5.D](https://www.math.ucdavis.edu/~hunter/pdes/pde_notes.pdf#page=180)

## §4.19 将两条卷积估计合成次临界嵌入（第 92 页）

现在 $1<p<n/m$，$n-mp<k\le n$。先取光滑且属于 $W^{m,p}(\Omega)$ 的 $u$。在 §4.15 中选固定半径 $r_0=\min\{\rho,1\}$，用较大的单位球包住截锥；$r_0$ 的固定幂可并入常数。对每个 $|\alpha|\le m$，把 $|D^\alpha u|$ 在 $\Omega$ 外置零，记为 $v_\alpha$。则 $\|v_\alpha\|_{L^p(\mathbb R^n)}=\|D^\alpha u\|_{L^p(\Omega)}$。这一步分别延拓各个被积函数，无需把 $u$ 的零延拓当作全空间 Sobolev 函数。由定义把球上积分写成卷积，得到式 (13)：

$$
|u(x)|\le C\left[
 \sum_{|\alpha|\le m-1}(\chi_1*v_\alpha)(x)
+\sum_{|\alpha|=m}((\chi_1\omega_m)*v_\alpha)(x)
\right],\qquad x\in\Omega .\tag{13}
$$

在 $\Omega_k=\Omega\cap H$ 上取范数。§4.17 给出右边在 $L^p(H)$ 的估计，§4.18 给出同一右边在 $L^{p^*}(H)$ 的估计。两端上界均为 $C\sum_{|\alpha|\le m}\|D^\alpha u\|_p$。若 $p\le q\le p^*$，取 $0\le\eta\le1$ 使 $1/q=\eta/p+(1-\eta)/p^*$。由**同一个函数的范数插值**（定理 2.11），

$$
\|u\|_{L^q(\Omega_k)}
\le \|u\|_{L^p(\Omega_k)}^\eta
    \|u\|_{L^{p^*}(\Omega_k)}^{1-\eta}
\le C\|u\|_{W^{m,p}(\Omega)} .
$$

§4.18 插值的是算子在两组输入输出指数上的弱估计；这里输入指数始终是 $p$，两端已经是强范数。对一般 $u$，取光滑函数在 $W^{m,p}$ 中逼近。对两项之差用上式，限制到 $\Omega_k$ 的序列就在 $L^q(\Omega_k)$ 中为 Cauchy 列，所得极限即其迹。高阶情形对 $|\beta|\le j$ 的导数应用同一估计，再取切向导数，便得 $W^{m+j,p}(\Omega)\to W^{j,q}(\Omega_k)$。

<a id="critical"></a>

## §4.20 临界情形 $mp=n$（第 92 页，作业3）

设 $p=n/m>1$，$1\le k\le n$。结论是对每个 $p\le q<\infty$，有 $W^{m,p}(\Omega)\to L^q(\Omega_k)$。逐个有限 $q$ 成立，估计常数可以依赖 $q$。式 (13) 仍然有效。记 $Tv$ 为其中任一个单位球截断卷积作用于 $|v|$ 后限制到 $H$ 的算子。

**先取 $q=p$。** 因 $n-mp=0<k$，§4.17 的式 (11) 直接给出 $\|Tv\|_{L^p(H)}\le C\|v\|_p$。这个端点要单独处理。

**再取 $p<q<\infty$。** 在 $p$ 左侧选足够接近 $p$ 的 $p_1>1$，使 $n-mp_1<k$。右侧要选 $p_2>p$。板书中需要同时满足

$$
\frac1p=\frac{\theta}{p_1}+\frac{1-\theta}{p_2},\qquad
\frac1q=\frac{\theta}{p_1}+\frac{1-\theta}{\infty}.
$$

从第二式取 $\theta=p_1/q\in(0,1)$，代回第一式即得

$$
p_2=\frac{p(q-p_1)}{q-p}>p .
$$

现在检查两端。

- **左端 $(p_1,p_1)$。** 由 $n-mp_1<k$ 用 §4.17，有强型 $(p_1,p_1)$，从而有相同的弱型。
- **右端 $(p_2,\infty)$。** 因 $mp_2>n$，原点附近的幂核属于 $L^{p_2'}(B_1)$；对每个中心用 Hölder 得 $\sup_{x\in H}Tv(x)\le C\|v\|_{p_2}$。此处用截断保证只需检查原点。

定理 2.58 于是给出 $T:L^p(\mathbb R^n)\to L^q(H)$ 有界。将各 $v_\alpha$ 代入式 (13)，同 §4.19 取迹和作光滑逼近，即得所求。两次插值对 $\theta$ 的记法依原书有所交换；判断权重时，以写出的两条倒数等式为准。

## §4.21　为什么在 $p=1$ 时改用坐标方向的平均

§4.18 的强型结论用到了位于 $p$ 两侧的两个弱型估计。走到 $p=1$ 时，左侧已经没有本章允许使用的 $L^{p_1}$ 指数。Gagliardo 的做法是直接利用一阶导数，先证明在满足锥条件的区域上，$n\ge2$ 时有

$$
\|u\|_{L^{n/(n-1)}(\Omega)}
\le C\left(\|u\|_{L^1(\Omega)}+\sum_{j=1}^n\|D_j u\|_{L^1(\Omega)}\right).
$$

为什么导数能带来这个指数？微积分基本定理在每条坐标线上给出一个点值估计。一共有 $n$ 个方向，每个方向得到的估计只依赖其余 $n-1$ 个坐标。把这些估计相乘，恰好可以用 §4.23 的平均引理。这条证明链分为三步。

1. §4.22 找到适合沿坐标线积分的局部区域。
2. §4.23 说明只依赖部分坐标的函数相乘时，积分如何被各自的范数控制。
3. §4.24 在每个方向应用一维估计，并把局部结论拼回 $\Omega$。§4.25 再把一阶结论用于高阶导数。

## §4.22　区域的有限覆盖与第 95 页图 2

若 $\Omega$ 满足锥条件，则有有限个开集 $U_1,\ldots,U_N\subset\Omega$ 覆盖 $\Omega$。对每个 $a$ 有一个顶点在原点的开平行多面体 $P_a$ 和一组平移起点 $A_a$，使得

$$
U_a=\bigcup_{z\in A_a}(z+P_a).
$$

这里的“有限”指数 $a$ 的个数。固定 $a$ 时，平移起点 $z$ 可以有无穷多个。各 $U_a$ 允许交叠。若 $\Omega$ 有界，给定 $\delta>0$，可细分到 $\operatorname{diam}(A_a)<\delta$。进一步取足够小的尺度，可使各 $U_a$ 满足强局部 Lipschitz 条件。

**读图。** 第 95 页图 2 以中间有裂缝的矩形为例。右上把可能的方向分成若干扇区，右侧的小图在选定的小锥里放入一个固定形状的平行四边形。左侧的 $A_a$ 标记可用的平移起点，$U_a$（原图记作 $\Omega_a$）由对应四边形的平移并成。有限个方向够用，是因为可以用有限个较窄的方向锥适配所有给定开角的内锥。后面只要用到一点：作一次可逆线性坐标变换，可把每个 $P_a$ 变为轴向单位立方体。这样，对 $U_a$ 中每个点，都有一个包含它的单位立方体留在这个局部区域内。

<a id="average"></a>

## §4.23　平均引理（星号考点与第 96 页作业4）

### 命题与记号

取 $n\ge2$，$1\le k\le n$。$S$ 是 $\{1,\ldots,n\}$ 的全部 $k$ 元子集所成的集合。若 $\kappa=\{i_1,\ldots,i_k\}$ 且 $i_1<\cdots<i_k$，写 $x_\kappa=(x_{i_1},\ldots,x_{i_k})$。记 $\Omega_\kappa=\pi_\kappa(\Omega)$ 为 $\Omega$ 在这些坐标上的**投影**。此前的 $\Omega_k=\Omega\cap H$ 是**截面**。例如一个开球可以完全位于某个平面上方，它在那个平面上的投影仍有正面积，和该平面的交集却为空。

设每个 $F_\kappa$ 定义在 $\Omega_\kappa$ 上，且 $F_\kappa\in L^\lambda(\Omega_\kappa)$，其中

$$
\lambda=\binom{n-1}{k-1}.
$$

那么 $F(x)=\prod_{\kappa\in S}F_\kappa(x_\kappa)$ 属于 $L^1(\Omega)$，并且

$$
\int_\Omega\prod_{\kappa\in S}|F_\kappa(x_\kappa)|\,dx
\le\prod_{\kappa\in S}
\left(\int_{\Omega_\kappa}|F_\kappa(x_\kappa)|^\lambda\,dx_\kappa\right)^{1/\lambda}.
\tag{14}
$$

两边同时取 $\lambda$ 次方，即为教材方框中的形式。这个估计的常数为 $1$。

### 作业 3　先在 $n=3,\ k=2$ 时亲手证明

写出三个因子 $F_{12}(x_1,x_2)$、$F_{13}(x_1,x_3)$、$F_{23}(x_2,x_3)$。每个坐标出现两次，因此 $\lambda=2$。把每个函数先在**自己的二维坐标平面**上延拓为零。以下用 $f_{ij}$ 表示延拓后的绝对值。被积函数非负，故可把左边的积分区域从 $\Omega$ 扩大到 $\mathbb R^3$。定义

$$
A(x_1)=\left(\int_{\mathbb R} f_{13}(x_1,x_3)^2\,dx_3\right)^{1/2},
\qquad
B(x_2)=\left(\int_{\mathbb R} f_{23}(x_2,x_3)^2\,dx_3\right)^{1/2}.
$$

固定 $x_1,x_2$，$f_{12}$ 可以提出 $x_3$ 积分。对剩下的两个因子用一维 Cauchy–Schwarz 不等式，得到 $\int f_{13}f_{23}\,dx_3\le A(x_1)B(x_2)$。再对变量对 $(x_1,x_2)$ 用一次 Cauchy–Schwarz 不等式，

$$
\begin{aligned}
\int_\Omega |F_{12}F_{13}F_{23}|\,dx
&\le\int_{\mathbb R^2}f_{12}(x_1,x_2)A(x_1)B(x_2)\,dx_1dx_2\\
&\le\|f_{12}\|_2
\left(\int_{\mathbb R^2}A(x_1)^2 B(x_2)^2\,dx_1dx_2\right)^{1/2}\\
&=\|F_{12}\|_{L^2(\Omega_{12})}\,
  \|F_{13}\|_{L^2(\Omega_{13})}\,
  \|F_{23}\|_{L^2(\Omega_{23})}.
\end{aligned}
$$

最后一行用了 Tonelli 定理。因为 $A$ 只依赖 $x_1$，$B$ 只依赖 $x_2$，积分分成 $\int A^2$ 与 $\int B^2$ 的乘积。这解释了为什么三个因子最后都落在 $L^2$ 中。

### 作业 4　一般情形的完整证明

**第一步，数一个固定坐标出现几次。** 固定 $i$。要组成含 $i$ 的 $k$ 元子集，除了已选定的 $i$，从其余 $n-1$ 个坐标选 $k-1$ 个即可。所以恰有 $\lambda=\binom{n-1}{k-1}$ 个因子涉及 $x_i$。这也给出板书中的计数恒等式 $\frac{k}{n}\binom nk=\lambda$。

**第二步，逐个坐标应用 Hölder。** 将 $f_\kappa=|F_\kappa|$ 在 $\mathbb R^k\setminus\Omega_\kappa$ 上置零，再看作 $\mathbb R^n$ 上只依赖 $x_\kappa$ 的函数。把积分扩大至 $\mathbb R^n$，先积 $x_n$。把所有 $n\notin\kappa$ 的因子提出；对恰好 $\lambda$ 个满足 $n\in\kappa$ 的因子应用等指数 Hölder 不等式，得到

$$
\int_{\mathbb R}\prod_{\kappa\ni n} f_\kappa(x_\kappa)\,dx_n
\le\prod_{\kappa\ni n}
\left(\int_{\mathbb R} f_\kappa(x_\kappa)^\lambda\,dx_n\right)^{1/\lambda}.
$$

此时每个含 $n$ 的因子少了变量 $x_n$，其余坐标归属保持原样。接下来积 $x_{n-1}$ 时，仍有 $\lambda$ 个带该坐标的因子。前一轮得到的 $\lambda$ 次根在这一轮取 $\lambda$ 次方时正好消去。比如对同时含 $n$ 和 $n-1$ 的因子，这两次操作产生

$$
\left(\int_{\mathbb R}\int_{\mathbb R}
 f_\kappa(x_\kappa)^\lambda\,dx_n\,dx_{n-1}\right)^{1/\lambda}.
$$

依次积完所有坐标，每个因子只在它自己的 $k$ 个变量上作过积分，留下的正是 $\|F_\kappa\|_{L^\lambda(\Omega_\kappa)}$。所有被积函数均可取非负，换序用 Tonelli 定理。需要避免无穷值运算时，可先将各 $f_\kappa$ 截断且限制在有界盒中，再用单调收敛定理取极限。若 $\lambda=1$，上述只有一个因子的 Hölder 步骤就是恒等式。

**与教材的混合范数写法对照。** 对每个 $\kappa$，定义指数向量：当 $i\in\kappa$ 时取 $p_{\kappa,i}=\lambda$，否则取 $p_{\kappa,i}=\infty$。每个坐标上都有 $\sum_\kappa 1/p_{\kappa,i}=\lambda/\lambda=1$。对不依赖的变量取本质上确界只留下因子原来的绝对值。§2.49 的混合范数 Hölder 不等式把上面逐次积分的过程压缩成了一行。

<a id="endpoint"></a>

## §4.24　从一维点值估计证明 $W^{1,1}$ 的端点嵌入

设 $n\ge2$，$\Omega$ 满足锥条件。记 $q_0=n/(n-1)$。本节证明

$$
W^{1,1}(\Omega)\hookrightarrow L^q(\Omega),\qquad 1\le q\le q_0 .
$$

下文把目标指数写成 $q$，与 §4.18 表示输入指数的 $p$ 区分。先在 §4.22 给出的单个局部区域上作线性变换，将其化为轴向单位开立方体的平移并，记变换后的区域为 $U$。先取 $u\in C^\infty(U)\cap W^{1,1}(U)$。

### 第一步　一维平均控制点值

设 $I$ 是长度 $L>0$ 的区间且 $t_0\in I$。由微积分基本定理，$|f(t_0)|\le |f(t)|+\int_I |f'(\tau)|\,d\tau$。两边对 $t\in I$ 取平均，得到

$$
|f(t_0)|\le L^{-1}\int_I |f(t)|\,dt+\int_I|f'(t)|\,dt.
$$

用在长度 $1$ 的区间上时，第一项前面的系数就是 $1$。对开区间内的光滑函数，可以先在含 $t_0$ 的紧子区间使用此式，再令子区间增大到 $I$，因而只需区域内部的光滑性。

### 第二步　每个方向产生一个只依赖其他坐标的函数

记 $\widehat x_j$ 为删去 $x_j$ 后的坐标。令 $V_j=\pi_{\widehat j}(U)$，并记

$$
\ell_j(\widehat x_j)=\{t:(x_1,\ldots,x_{j-1},t,x_{j+1},\ldots,x_n)\in U\}.
$$

任取 $x\in U$，取一个包含 $x$ 的单位立方体。它沿第 $j$ 个方向给出长为 $1$、包含 $x_j$ 的区间。先在这段上应用第一步，再把非负函数的积分扩大到整条纤维 $\ell_j(\widehat x_j)$，定义

$$
G_j(\widehat x_j)=\int_{\ell_j(\widehat x_j)}
\bigl(|u|+|D_j u|\bigr)(x_1,\ldots,t,\ldots,x_n)\,dt,
\qquad h_j=G_j^{1/(n-1)} .
$$

于是对每个方向都有 $|u(x)|\le G_j(\widehat x_j)=h_j(\widehat x_j)^{n-1}$。Fubini 定理又给出

$$
\|h_j\|_{L^{n-1}(V_j)}^{n-1}
=\int_{V_j}G_j(\widehat x_j)\,d\widehat x_j
=\|u\|_{L^1(U)}+\|D_j u\|_{L^1(U)} .
$$

### 第三步　平均引理给出准确指数

对 $n$ 条点值估计分别取 $1/(n-1)$ 次方，再相乘，便得到 $|u(x)|^{n/(n-1)}\le\prod_{j=1}^n h_j(\widehat x_j)$。这里的每个因子只用 $n-1$ 个坐标，正好取 §4.23 的 $k=n-1$，此时 $\lambda=\binom{n-1}{n-2}=n-1$。因此

$$
\begin{aligned}
\int_U |u|^{n/(n-1)}\,dx
&\le\prod_{j=1}^n\left(\int_{V_j}h_j^{n-1}\,d\widehat x_j\right)^{1/(n-1)}\\
&=\prod_{j=1}^n\bigl(\|u\|_{L^1(U)}+\|D_j u\|_{L^1(U)}\bigr)^{1/(n-1)}\\
&\le \|u\|_{W^{1,1}(U)}^{n/(n-1)} .
\end{aligned}
$$

末行使用和范数 $\|u\|_{W^{1,1}}=\|u\|_1+\sum_j\|D_j u\|_1$。开 $(n-1)/n$ 次幂，就得到变换后区域的端点估计。

**第 97 页批注所指出的幂次。** 若沿用书中符号 $u_j=h_j$，则可按下面三行核对。

- 投影平面上的等式是 $\|u_j\|_{L^{n-1}}^{n-1}=\int |u_j|^{n-1}$。
- 点值界是 $|u(x)|\le u_j(\widehat x_j)^{n-1}$。
- 最后乘积的每个积分都带 $1/(n-1)$ 次幂。可以用齐次性检验：把 $u$ 换成 $a u$，左右都应乘上 $|a|^{n/(n-1)}$。漏掉根号后在 $n>2$ 时立刻失配。

### 第四步　返回原坐标，拼回全域，取极限

可逆线性变换的 Jacobian 和一阶导数变换矩阵都是常数，因此变回原坐标后，每一块上得到 $\|u\|_{L^{q_0}(U_a)}\le C_a\|u\|_{W^{1,1}(U_a)}$。有限覆盖允许如下估计，即使覆盖有交叠也成立：

$$
\|u\|_{L^{q_0}(\Omega)}^{q_0}
\le\sum_{a=1}^{N}\|u\|_{L^{q_0}(U_a)}^{q_0}
\le N\left(\max_a C_a\right)^{q_0}\|u\|_{W^{1,1}(\Omega)}^{q_0}.
$$

这些几何常数由维数和锥条件的数据控制。对一般 $u\in W^{1,1}(\Omega)$，用光滑函数 $u_\nu\in C^\infty(\Omega)\cap W^{1,1}(\Omega)$ 在 $W^{1,1}$ 中逼近。把端点估计用于 $u_\nu-u_\mu$，得序列在 $L^{q_0}$ 中也是 Cauchy 列。其极限等于 $u$，因为两种范数收敛都推出在每个有界子集上依测度收敛，而此极限唯一。对 $1<q<q_0$，选择 $1/q=\theta+(1-\theta)/q_0$，用 §2.11，

$$
\|u\|_{L^q(\Omega)}\le
\|u\|_{L^1(\Omega)}^\theta\|u\|_{L^{q_0}(\Omega)}^{1-\theta}
\le C^{1-\theta}\|u\|_{W^{1,1}(\Omega)} .
$$

这一插值同时使用了已经掌握的 $L^1$ 与 $L^{q_0}$ 两个端点，在无界区域上也适用。

<a id="higher"></a>

## §4.25　由一阶端点推出高阶 $p=1$ 的平面迹

设 $n\ge2$、$1\le m<n$，$\Omega$ 满足锥条件，$H$ 是 $k$ 维平面。第 98 页圈出的情形是 **$n-m<k\le n$**，目标为

$$
\|\operatorname{Tr}_H u\|_{L^q(\Omega_k)}
\le C\|u\|_{W^{m,1}(\Omega)},\qquad
1\le q\le\frac{k}{n-m},\qquad \Omega_k=\Omega\cap H .
$$

推导中要同时记录两件事：源空间的阶数减少了多少，以及目标积分在哪个集合上。第 98 页最后合成式的目标应读为 $L^q(\Omega_k)$；$k=n$ 时才是整个 $\Omega$。

**第一步，拿一阶导数换取更高的可积指数。** 写 $s_0=n/(n-1)$。任意 $|\alpha|\le m-1$ 的 $D^\alpha u$ 都有一阶弱导数，而且它们属于 $L^1$。§4.24 给出

$$
\|D^\alpha u\|_{L^s(\Omega)}\le C\left(
\|D^\alpha u\|_1+\sum_{j=1}^n\|D_jD^\alpha u\|_1\right),
\qquad 1\le s\le s_0 .
$$

按 $\alpha$ 求和就得到板书的 $W^{m,1}(\Omega)\hookrightarrow W^{m-1,s}(\Omega)$。在这里，源函数仍是原来的 $u$。我们逐个检验了新目标空间要求的全部导数。

**第二步，取最大 $s=s_0$ 求上端。** 若 $2\le m<n$，则 $(m-1)s_0<n$。又因 $k$ 是整数，

$$
k\ge n-m+1>n-(m-1)s_0 .
$$

因此可以在 §4.19 中把导数阶数取为 $m-1$，输入指数取为 $s_0>1$。两个连续映射相接即可，常数是两个算子范数之积。上端的计算为

$$
W^{m,1}(\Omega)\longrightarrow W^{m-1,s_0}(\Omega)
\longrightarrow L^{q_*}(\Omega_k),\qquad
q_*=\frac{ks_0}{n-(m-1)s_0}
=\frac{kn}{n(n-1)-(m-1)n}=\frac{k}{n-m}.
$$

若 $m=1<n$，条件 $k>n-1$ 迫使 $k=n$，§4.24 已经给出全部结果。这个分支可以直接结束。

**第三步，在可能无界的截面上补齐下端。** §4.19 固定输入 $s_0$ 后直接给出的目标指数从 $s_0$ 起。要覆盖 $q=1$，回到光滑函数满足的点值式 (13)。对其中每一项用 §4.17 的式 (11)，取 $p=1,r=1$；此时它要求的正是 $k>n-m$。因此

$$
\|u|_{\Omega_k}\|_{L^1(\Omega_k)}
\le C\sum_{|\alpha|\le m}\|D^\alpha u\|_{L^1(\Omega)} .
$$

对光滑函数在这个 $L^1$ 估计和第二步的 $L^{q_*}$ 估计之间插值，再用稠密性定义迹，即覆盖全部 $1\le q\le q_*$。这样证明还可用于无限测度截面，避免误用只对有限测度成立的 $L^{q_*}\subset L^1$。

**两个边界要单记。** 若 $m=n,p=1$，§4.16 已给出所有 $1\le k\le n$、$1\le q\le\infty$ 的结果。若 $m<n,p=1,k=n-m$，上式形式上给出 $q_*=1$，但式 (11) 要求严格不等号，其证明中的辅助指数区间在这里合拢。教材从 §4.26 才对这个单独情形给出证明。


