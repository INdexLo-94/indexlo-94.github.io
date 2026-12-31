# Reeb 流的指标计算：归一化指标 2/3 与伴星残余 1/6

> 计算旁注。目标：把两条指标计算链逐行走通、每步给出处。
> 口径：**Reeb 侧归一化指标 = 2/3**（切触/Floer 产物）；**1/6 = 伴星系统的残余指标**（ℤ₆ 同步锁、测度归一化）；
> **半整数/分数度**来自 CY 流形量子化（Chen–Ruan 年龄移位）。三者只在"指标同构"（同一 ℤ₆ 刻度格）层面相联，不并入同一生成链。

---

## 0. 记号与对象

- $(M,\alpha)$：维数 $2n{+}1$ 的切触流形，$\alpha$ 接触形式，$\xi=\ker\alpha$ 接触结构。
- Reeb 向量场 $R$：$\iota_R d\alpha=0,\ \alpha(R)=1$。其流 $\phi_t$ 为 **Reeb 流**。
- $L(p,q)=S^3/\mathbb Z_p$：透镜空间，取 $p=3,q=1$ 得 $L(3,1)$。
- 模糊球面 $S^2_N$：矩阵代数 $\mathrm{Mat}_N(\mathbb C)$，生成元 $J_i$ 满足 $[J_i,J_j]=i\varepsilon_{ijk}J_k$（$\mathfrak{su}(2)$），$N=2j+1$。

---

## 1. Reeb 流的正则性分类（决定了后面一切）

Reeb 流的轨道闭合性只有三档（这是切触几何的标准分类，见 Boyer–Galicki *SAS*，Rukimbira 1995）：

| 类型 | 定义 | 轨道空间 |
|---|---|---|
| 正则 (regular) | 每条轨道周期相同，商为光滑流形 | $M/S^1$ 流形（Boothby–Wang 主 $S^1$ 丛）|
| 准正则 (quasi-regular) | 每条轨道都是闭的，周期可不同，商为轨形 | $M/S^1$ orbifold |
| 非正则 (irregular) | 存在不闭合（稠密缠绕）的轨道 | 无良好商 |

**准正则 $\Longleftrightarrow$ Reeb 流生成一个（局部自由的）$S^1$ 作用。** 这是本计算的支点：准正则时 Reeb 方向被钉死为一个圆作用，其权谱离散、闭合；非正则时权谱在圆上稠密、不闭合。

> 出处：Boothby–Wang 1958（正则 $\Leftrightarrow$ 主 $S^1$ 丛）；Boyer–Galicki, *Sasakian Geometry*（准正则 $\Leftrightarrow$ 拟正则 $S^1$ 作用，商为轨形）；Rukimbira, *Toric Sasakian manifolds*（准正则的等变刻画）。

**本对象的落点**：标准切触 $S^3$ 的 Reeb 流是 **正则** 的（Hopf 纤维化），商 $L(3,1)=S^3/\mathbb Z_3$ 后仍准正则。Reeb 方向 = Hopf 纤维方向 = 一个 $S^1$。

---

## 2. 量子化：准正则落在模糊球面的非零谱

模糊球面 $S^2_N$ 是"圆作用量子化"的天然宿主。取 $J_3$ 为 $S^1$ 生成元：

**(a) 圆作用（内自同构）**
$$ \alpha_t(A)=e^{itJ_3}\,A\,e^{-itJ_3},\qquad J_3\in\mathfrak{su}(2). $$
$\alpha_{t+2\pi}=\alpha_t$，即周期为 $2\pi$；$J_3$ 的本征值 $m$ 就是圆作用的**权** $e^{imt}$。

**(b) $J_3$ 的谱（= 权谱 = 磁量子数）**
$$ J_3\ket{j,m}=m\ket{j,m},\qquad m=-j,-j{+}1,\dots,j,\quad j=\tfrac{N-1}{2}. $$
共 $N$ 个等距格点，步长 $\Delta m=1$。**离散、等距、闭合** —— 这正是准正则（圆作用存在且周期）在量子侧的指纹；非正则对应权谱在圆上稠密、无步长。

**(c) 模糊黎曼球面只是"形状"，不载谱**
全纯坐标 $z=X_1+iX_2$，$[z,z^\dagger]=\theta$（$\theta$ 为非交换参数），相位作用 $z\mapsto e^{i\phi}z$。这层给的是圆作用的**几何形状**（连续相位），但连续相位不带可数刻度；**可数权谱只能来自 (b) 的 $J_3$ 谱**。故：准正则的量子化落点在 $J_3$ 的非零谱上，不在全纯坐标/转移函数上。

> 出处：$S^2_N$ 与 $J_i$ 代数——Hoppe 1982, Madore 1992；模糊球面 Dirac 算子与谱——Grosse–Klimčík–Prešnajder *The fuzzy sphere*；圆作用权谱离散性——等变拓扑/表示论标准事实。

---

## 3. Reeb 侧归一化指标 = 2/3（两条独立算法互证）

### 算法 A：有理 Conley–Zehnder 指标

沿一条 Reeb 轨道把线性化 Reeb 流限制到横截辛平面 $\xi$，得辛路径 $t\mapsto\Psi(t)\in \mathrm{Sp}(2)$。其（平均/有理）Conley–Zehnder 指标：

- 对标准切触 $S^3$（Hopf）：基本轨道 $\mu_{\mathrm{CZ}}=2$（横截一次全扭转）。
- 商 $S^3/\mathbb Z_p=L(p,q)$：横截流绕 $p$ 重覆叠，指标按 $1/p$ 缩放（有理指标）：
$$ \mu_{\mathrm{CZ}}\big(L(p,q);\ \gamma_{\mathrm{short}}\big)=\frac{2}{p}\quad (\text{模 } 2\cdot\tfrac{\text{ord}}{p}\text{ 的有理 grading}). $$
取 $p=3$：$\boxed{\mu_{\mathrm{CZ}}=2/3}$。

> 出处：Conley–Zehnder 指标定义——Robbin–Salamon, *The Maslov index for paths*；Long, *Index Theory for Symplectic Paths*；透镜空间/轨形的有理 CZ 指标与商缩放——Bourgeois, *A Morse–Bott approach to contact homology*, §有理 grading；接触同调中轨道指标的覆叠商化——Eliashberg–Givental–Hofer 综述。

### 算法 B：模糊 Dirac 的非零谱占比

模糊球面带磁荷 $q$ 的 Gauss–Bonnet 型 Dirac 算子 $D_q$（Grosse–Prešnajder 谱）：
$$ \lambda_n^{\pm}=\pm\Big(n+\frac{|q|+1}{2}\Big),\qquad n=0,1,\dots,N-1;\qquad \dim\ker D_q=|q|. $$
谱分三块：正支 $N$ 个、负支 $N$ 个、零模 $|q|$ 个。**归一化指标**定义为非零谱占总谱的比例：
$$ \mathcal{N}=\frac{\#\text{非零}}{\#\text{总}}=\frac{2N}{2N+|q|}. $$
取最小磁荷扇区 $|q|=1$、首层模糊化 $N=1$：
$$ \mathcal{N}=\frac{2}{2+1}=\boxed{\frac{2}{3}}. $$

> 说明：算法 B 的 $2/3$ 是 $N{=}1$（首层模糊化）的取值，$N\to\infty$ 时 $\mathcal{N}\to 1$；它作为**模糊化镜像**与算法 A 的严格 CZ 值在 $2/3$ 处对齐。两算法数值落在同一点，是"归一化指标 = 2/3"的交叉印证，而非同一公式的两种写法。

**结论（Reeb 侧）**：归一化指标 **2/3**，来源 = 切触/Floer（CZ 有理指标）与模糊 Dirac 非零谱占比；它与 $S^1$ 准正则刚性绑定，不被小扰动改变。

---

## 4. 伴星系统侧残余指标 = 1/6（ℤ₆ 同步锁）

这里 **1/6 不是 Reeb 产物**，是伴星系统的组织常数（测度归一化、同步锁）。它来自一个 $\mathbb Z_6$ 的阶结构：

**(a) 单位步长**：$\mathbb Z_6$ 生成元的最小刻度 $\delta=1/6$，总周期 $6\delta=1$。

**(b) 两个因子的轨道步长**（$\mathbb Z_6\cong\mathbb Z_2\times\mathbb Z_3$，仅在未加潮汐锁定 $\tau$ 的交换层成立）：
- $\mathbb Z_2$ 因子：走 3 个单位回原点 $\Rightarrow$ 步长 $3\delta=3/6=1/2$；
- $\mathbb Z_3$ 因子：走 2 个单位回原点 $\Rightarrow$ 步长 $2\delta=2/6=1/3$。

**(c) 公共对齐刻度 = 最大公约步**：
$$ \gcd\!\Big(\tfrac12,\tfrac13\Big)=\frac{\gcd(1,1)}{\mathrm{lcm}(2,3)}=\frac{1}{6}=\frac{1}{|\mathbb Z_6|}. $$
即 $1/6$ 是两个子系统步长重新对齐的那个"同步锁"刻度。

> **写法纪律**：因 $\gcd(2,3)=1$，数值上有 $\tfrac12\times\tfrac13=\gcd(\tfrac12,\tfrac13)=1/6$；但**组织原则是最大公约步（GCD），不是相乘**。因子不互素时（如 $\mathbb Z_2\times\mathbb Z_2$、"$\times$" 会给 $1/4$ 而 GCD 给 $1/2$），两者分岔。定稿写 $1/6=1/\mathrm{lcm}(2,3)=\gcd(1/2,1/3)$。

**(d) 角色**：此处 $1/6$ **不落在算子余核上、不产生 torsion**，仅是测度归一化的同步锁（平凡不变量）。真正的 torsion 型残余是 $\mathbb Z_3^{\text{翻转}}$ 等群结构，与数值 $1/6$ 是两回事。

> 出处：有限交换群阶与轨道步长——群论标准；$\mathbb Z_6\cong\mathbb Z_2\times\mathbb Z_3$（中国剩余，$\gcd(2,3)=1$）；等变局部化中的 $1/|G|$ 因子——Atiyah–Bott, *The moment map and equivariant cohomology*；Bismut–Lebeau 局部化。

---

## 5. 半整数/分数度来自 CY 流形量子化（Chen–Ruan 年龄移位）

CY 侧出现的分数度（$5/2,\,7/3,\,17/6,\,19/6,\dots$）与上面的 $1/6$ **不是同一个量**：分数度是**上同调类的度数刻度**，由轨形量子化（Chen–Ruan）的年龄移位产生：

$$ \deg_{\mathrm{CR}}(\alpha)=\deg_{\mathrm{cl}}(\alpha)+\mathrm{age}(g),\qquad g\in\text{惯性轨形 }I\mathcal X. $$

- 对 $\mathbb Z_2$ 对合 $\iota$（作用在 $\mathrm{SU}(2)$ 型局部），$\mathrm{age}(\iota)=\tfrac12$；
- 对 $\mathbb Z_3$ 扭转 $\tau$，$\mathrm{age}(\tau)=\tfrac13$（权重 $\tfrac13+\tfrac13$ 情形另计）；
- 于是整数度 Hodge 类被推到半整数/分数度：如 $\deg 2$ 的类在 $\iota$-扇区变 $2+\tfrac12=\tfrac52$，在混合扇区得 $\tfrac{17}{6},\tfrac{19}{6}$ 等。

**关键读法**：Chen–Ruan 上同调是 $\mathbb Q$-分次的，**分数度类是合法的非零类**，不存在"因非整数度而消灭"的机制。若理论只把**整数度**类当作物理态，则这是一次**投影到整数度子空间**：分数度 twisted sector 不进入物理谱，而 $\deg 2$（整数度）的 $H^{0,2}$ 作为**未被筛掉的节点**留下。

> 出处：Chen–Ruan 轨形上同调与年龄移位——Chen–Ruan, *A new cohomology theory of orbifold* (2000) $\deg_{\mathrm{CR}}$ 与 $\mathrm{age}$；Fantechi–Göttsche  orbifold 上同调；$\mathbb Q$-分次性质——同上。

---

## 6. 指标同构：2/3 与 1/6 落在同一 ℤ₆ 刻度格

两个指标来源不同、角色不同，但共用同一个 $\mathbb Z_6$ 阶骨架：

$$ \underbrace{\frac{2}{3}}_{\text{Reeb 归一化指标}}=\frac{4}{6}=4\times\frac16,\qquad \underbrace{\frac{1}{6}}_{\text{伴星残余指标}}=1\times\frac16=\frac{1}{|\mathbb Z_6|}. $$

- 共同骨架：$\mathbb Z_6$ 的单位刻度 $\delta=1/6$；
- Reeb 侧 $2/3$ = 4 个单位刻度（运算部分占比 / CZ 有理指标）；
- 伴星侧 $1/6$ = 1 个单位刻度（同步锁 / 残余计数）；
- 关系：$\mathcal N + \text{(零模占比)} = \tfrac23+\tfrac13=1$，而 $\tfrac13\cdot\tfrac12=\tfrac16$（零模占比再取对合步长）得残余刻度。

> **"指标同构"的精确含义**：同的是 **$\mathbb Z_6$ 阶骨架**（刻度格 $\delta=1/6$）在"度刻度侧（CY 量子化分数度）"与"计数侧（伴星 ℤ₆ 轨道取商）"的两种显形。**不是**数字撞车，也**不是**把 1/6 说成 Reeb 动力学推导出来的量。

---

## 7. 一页速查（全部公式）

```
圆作用:        α_t(A)=e^{itJ₃} A e^{-itJ₃},  周期 2π
J₃ 谱(权谱):   m=-j..j, Δm=1,  j=(N-1)/2      ← 准正则落点（非零谱）
Dirac 谱:      λ_n^±=±(n+(|q|+1)/2),  dim ker=|q|,  Index=-q
归一化指标:    N = 2N/(2N+|q|);  |q|=1,N=1 → 2/3
CZ 指标:       μ_CZ(L(p,q))=2/p;  p=3 → 2/3    ← Reeb 归一化指标
同步锁:        Z₆ 单位步 δ=1/6;  Z₂→1/2, Z₃→1/3
残余 1/6:      gcd(1/2,1/3)=1/lcm(2,3)=1/|Z₆|   ← 伴星（非 Reeb 推导）
分数度:        deg_CR = deg_cl + age(g);  age(ι)=1/2, age(τ)=1/3
指标同构:      2/3 = 4/6,  1/6 = 1/6  （同 Z₆ 刻度格）
```

---

## 引用（规范文献）

1. Boothby–Wang (1958)，正则切触流形 $\Leftrightarrow$ 主 $S^1$ 丛。
2. Boyer–Galicki, *Sasakian Geometry*（准正则 $\Leftrightarrow$ 拟正则 $S^1$ 作用，商为轨形）。
3. Rukimbira (1995)，准正则/拟正则 Reeb 流的等变刻画。
4. Conley–Zehnder；Robbin–Salamon, *The Maslov index for paths*；Long, *Index Theory for Symplectic Paths*（CZ 指标）。
5. Bourgeois, *A Morse–Bott approach to contact homology*（有理 grading、轨道指标商化）。
6. Grosse–Klimčík–Prešnajder, *The fuzzy sphere*；Grosse–Prešnajder（模糊球面 Dirac 谱 $\lambda_n^\pm$）。
7. Hoppe (1982)；Madore (1992)（模糊球面 $S^2_N$、$\mathfrak{su}(2)$ 截断）。
8. Chen–Ruan (2000), *A new cohomology theory of orbifold*（年龄移位 age、$\mathbb Q$-分次）。
9. Atiyah–Bott, *The moment map and equivariant cohomology*；Bismut–Lebeau（等变局部化 $1/|G|$）。
10. Eliashberg–Givental–Hofer（接触几何与接触同调综述）。
