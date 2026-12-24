---
type: topic-note
topic: 微纳米固体力学基础
english: Micro-Nano Solid Mechanics
domain: MEMS
tags:
  - mems
  - solid-mechanics
  - elasticity
hub: "[[../学习/半导体器件物理与设计]]"
updated: 2026-12-21
---

# 微纳米固体力学基础（Micro-Nano Solid Mechanics）

> **定位**：逐页对齐更新后的讲义 `2_01弹性力学基础.pdf`（79 页），并直接覆盖《固体力学部分考前练习题集》第 **1–2、9–15、17–18 题**。
> **返回总控**：[半导体器件物理与设计](../学习/半导体器件物理与设计.md)

---

## 一、应力（2.1.1，P1–P22）

![](assets/02a_stress_zero_to_one.svg)

![](assets/02a_stress_strain_rotation.svg)

### 1.1 体力、面力、应力矢量与柯西公式（P5–P11）
- **体力与面力（P5）**：
  - **体力**（Body Forces，如重力、惯性力）：分布于物体内部体积，$\mathbf{F}_B = \iiint_V \mathbf{F}(\mathbf{x})\,dV$；
  - **面力**（Surface Forces，如接触力、压力）：作用在物体外表面，$\mathbf{F}_S = \iint_S \mathbf{T}^{(n)}(\mathbf{x})\,dS$。
- **应力矢量（P6）**：切开物体露出微小截面 $\Delta A$，单位面积上的内力极限 $\mathbf{T}^{(n)}(\mathbf{x}, \mathbf{n}) = \lim_{\Delta A\to 0}\dfrac{\Delta \mathbf{F}}{\Delta A}$（单位 $\text{Pa}=\text{N/m}^2$，$1\,\text{MPa}=10^6\,\text{Pa}$，$1\,\text{GPa}=10^9\,\text{Pa}$），可分解为垂直截面的**正应力 $\sigma\mathbf{n}$** 和沿截面切向的**切应力 $\tau\mathbf{t}$**。
- **柯西应力张量（P7–P9，von Karman 表示法）**：只要记录 $x, y, z$ 三个坐标面上的应力矢量，即可拼出 $3\times 3$ 对称张量（6 个独立分量）：
  $$[\sigma_{ij}] = \begin{bmatrix} \sigma_x & \tau_{xy} & \tau_{xz} \\ \tau_{yx} & \sigma_y & \tau_{yz} \\ \tau_{zx} & \tau_{zy} & \sigma_z \end{bmatrix}$$
  - **分量含义与正负号**：$\sigma_{ij}$ 表示作用在法向为 $i$ 的面上的、沿 $j$ 方向的应力分量；正应力**拉正压负**；切应力为**作用面外法向（第 1 角标）× 应力方向（第 2 角标）**。力矩平衡决定矩阵对称（$\tau_{xy}=\tau_{yx}$ 等）。
- **斜面上的应力 —— 柯西公式（P10–P11，Cauchy's relation）**：
  对 2D 楔形微元或 3D 柯西四面体列力平衡 $\sum \mathbf{F} = 0$，任意法向为 $\mathbf{n} = (n_x, n_y, n_z)$ 的斜面上的应力矢量由应力张量唯一线性给出：
  $$\mathbf{T}^{(n)} = \mathbf{n}\cdot\boldsymbol{\sigma}, \qquad T_i^{(n)} = n_j \sigma_{ji}$$

### 1.2 主应力、三个不变量与三维莫尔圆（P12–P16，对应习题 11、18）
- **主应力与主方向（P12–P14）**：只存在正应力、无切应力的作用面法向即主方向，满足本征方程 $\mathbf{T}^{(n)} = \mathbf{n}\cdot\boldsymbol{\sigma} = \sigma_n\mathbf{n}$：
  $$\det[\sigma_{ij} - \sigma_n \delta_{ij}] = 0 \iff -\sigma_n^3 + I_1\sigma_n^2 - I_2\sigma_n + I_3 = 0$$
  三个**应力不变量**（不随坐标系旋转改变，在主坐标系下最简）：
  - $I_1 = \operatorname{tr}(\boldsymbol{\sigma}) = \sigma_x + \sigma_y + \sigma_z = \sigma_1 + \sigma_2 + \sigma_3$
  - $I_2 = \sigma_x\sigma_y + \sigma_y\sigma_z + \sigma_z\sigma_x - \tau_{xy}^2 - \tau_{yz}^2 - \tau_{zx}^2 = \sigma_1\sigma_2 + \sigma_2\sigma_3 + \sigma_3\sigma_1$
  - $I_3 = \det[\sigma_{ij}] = \sigma_1\sigma_2\sigma_3$
- **三维莫尔圆（P15–P16）**：取主坐标系（$\sigma_1 \ge \sigma_2 \ge \sigma_3$），任意斜面 $(\sigma_n, \tau_n)$ 满足 $\sigma_n = \sum \sigma_i n_i^2$、$\sigma_n^2 + \tau_n^2 = \sum \sigma_i^2 n_i^2$、$\sum n_i^2 = 1$；由 $n_1^2, n_2^2, n_3^2 \ge 0$ 得 $(\sigma_n, \tau_n)$ 必落在**以 $(\sigma_1,\sigma_3)$ 为直径的大圆内部、两个小圆外部的阴影区**。
  - **最大切应力**：$S_{\max} = \tau_{\max} = \dfrac{1}{2}(\sigma_1 - \sigma_3)$。

> **平面应力速算特例（习题 18）**：若 $\sigma_z = \tau_{yz} = \tau_{zx} = 0$，必有一个主应力为 **$0$**，另外两个面内主应力直接套二次公式：
> $$\sigma_{\max,\min} = \frac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$
> 最后将三个数（含 $0$）**从大到小**排成 $\sigma_1 \ge \sigma_2 \ge \sigma_3$。

### 1.3 球/偏应力分解、von Mises 应力与质量守恒（P17–P18）
- **平均应力（静水压力，球张量）**——**只引起体积变化**：
  $$\tilde{\sigma}_{ij} = \sigma_v \delta_{ij} = \frac{1}{3}\sigma_{kk}\delta_{ij} = \frac{1}{3}(\sigma_x + \sigma_y + \sigma_z)\delta_{ij}$$
- **偏应力（偏张量）**——**只引起形状变化（金属屈服主因）**：
  $$\sigma'_{ij} = \sigma_{ij} - \tilde{\sigma}_{ij}$$
- **von Mises 等效应力**：把复杂多轴主应力等效成单轴应力，以与单轴拉伸屈服强度对比判断屈服：
  $$\sigma_{\text{vM}} = \sqrt{\frac{(\sigma_1 - \sigma_2)^2 + (\sigma_2 - \sigma_3)^2 + (\sigma_3 - \sigma_1)^2}{2}}$$
- **质量守恒与雅可比（P18）**：$\rho\,dV = \rho_0\,dV_0$，体积变形雅可比 $J = \dfrac{dV}{dV_0} = \dfrac{\rho_0}{\rho}$；动量变化率 $\dfrac{d}{dt}\iiint_V \rho v_i\,dV = \iiint_{V_0}\rho_0\dfrac{dv_i}{dt}\,dV_0$。

---

## 二、位移、应变与微小转动（2.1.2，P5–P20）

### 2.1 定性直觉：广义位移的三拆分
连续体内每一点的位移为 $(u, v, w)$。在小变形条件下对邻近点的位移做一阶泰勒展开，位移梯度矩阵 $u_{i,j}$ 可唯一拆成**对称部分（真变形：应变）**和**反对称部分（零变形：刚体微小转动）**：
$$u_i = \underbrace{u_i^0}_{\text{刚体平动}} + \underbrace{\varepsilon_{ij}\,dx_j}_{\text{应变(拉伸+剪切)}} + \underbrace{\omega_{ij}\,dx_j}_{\text{刚体转动}}$$
$$\varepsilon_{ij} = \frac{1}{2}(u_{i,j} + u_{j,i}), \qquad \omega_{ij} = \frac{1}{2}(u_{i,j} - u_{j,i})$$

### 2.2 应变分量与微小转动向量计算公式（对应习题 12、13、14、17）
- **三个正应变**（沿坐标轴的相对伸长率）：
  $$\varepsilon_x = \frac{\partial u}{\partial x}, \qquad \varepsilon_y = \frac{\partial v}{\partial y}, \qquad \varepsilon_z = \frac{\partial w}{\partial z}$$
- **工程剪应变 $\gamma$ vs 张量切应变 $\varepsilon$**（务必分清两倍关系！）：
  - **工程剪应变**（两正交线元夹角直角减小量 $\alpha + \beta$）：
    $$\gamma_{xy} = \frac{\partial u}{\partial y} + \frac{\partial v}{\partial x}, \qquad \gamma_{yz} = \frac{\partial v}{\partial z} + \frac{\partial w}{\partial y}, \qquad \gamma_{zx} = \frac{\partial w}{\partial x} + \frac{\partial u}{\partial z}$$
  - **张量切应变**（填入应变张量矩阵 $[\varepsilon_{ij}]$ 的必须是这一组，有 $\frac{1}{2}$！）：
    $$\varepsilon_{xy} = \frac{1}{2}\gamma_{xy} = \frac{1}{2}\left(\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x}\right), \quad \varepsilon_{yz} = \frac{1}{2}\left(\frac{\partial v}{\partial z} + \frac{\partial w}{\partial y}\right), \quad \varepsilon_{zx} = \frac{1}{2}\left(\frac{\partial w}{\partial x} + \frac{\partial u}{\partial z}\right)$$
- **微小转动向量 $\boldsymbol{\omega} = (\omega_x, \omega_y, \omega_z)$**（PPT P14 记为 $\omega_1, \omega_2, \omega_3$，即 $\frac{1}{2}\nabla \times \mathbf{u}$）：
  $$\omega_x = \frac{1}{2}\left(\frac{\partial w}{\partial y} - \frac{\partial v}{\partial z}\right), \qquad \omega_y = \frac{1}{2}\left(\frac{\partial u}{\partial z} - \frac{\partial w}{\partial x}\right), \qquad \omega_z = \frac{1}{2}\left(\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y}\right)$$
  *(口诀：**加号是剪切，减号是转动**；轮换顺序 $x\to y\to z\to x$。纯刚体微小转动的充要判据：**所有应变分量全为 0，且转动分量不为 0**。)*

### 2.3 主应变、球/偏应变与应变协调条件（P15–P20）
- **主应变**：求解 $\det[\varepsilon_{ij} - \varepsilon_n \delta_{ij}] = 0 \iff -\varepsilon_n^3 + I_1\varepsilon_n^2 - I_2\varepsilon_n + I_3 = 0$（与主应力完全同构）。
- **球应变与偏应变**：$\varepsilon_{ij} = \tilde{\varepsilon}_{ij} + \hat{\varepsilon}_{ij}$，球应变 $\tilde{\varepsilon}_{ij} = \frac{1}{3}(\varepsilon_x+\varepsilon_y+\varepsilon_z)\delta_{ij}$（体积变），偏应变 $\hat{\varepsilon}_{ij} = \varepsilon_{ij} - \tilde{\varepsilon}_{ij}$（形状变）。
- **典型二维变形辨析（P33）**：各向同性压缩（仅体积变）、纯剪切（仅形状变、$\omega_z=0$）、刚体转动（零应变、$\omega_z\neq 0$）、单轴压缩、**简单剪切（Simple Shear，如推一叠扑克牌，矩阵 $\begin{bmatrix}0 & a\\ 0 & 0\end{bmatrix}$ 不对称 = 纯剪切 + 刚体转动之和）**。
- **应变协调条件（圣维南 1860，P34–P36）**：3 个位移决定 6 个应变（过定义），为保证变形后网格严丝合缝、不撕裂不重叠，应变场必须满足：
  $$\varepsilon_{ij,kl} + \varepsilon_{kl,ij} - \varepsilon_{ik,jl} - \varepsilon_{jl,ik} = 0 \qquad \text{（二维：}\frac{\partial^2\varepsilon_x}{\partial y^2} + \frac{\partial^2\varepsilon_y}{\partial x^2} = 2\frac{\partial^2\varepsilon_{xy}}{\partial x\partial y}\text{）}$$

---

## 三、本构关系、广义胡克定律与应变能（2.1.3，P21–P58）

![](assets/02b_constitutive_strain_energy.svg)

### 3.1 弹性定义与滞回环（P21–P24，对应习题 1、10(1)）
- **本构方程**：描述材料自身固有的应力-应变关系（与形状、加载方式无关）。
- **弹性变形**：**卸载时沿加载路径返回，且没有残余变形**（小变形线弹性下加载与卸载曲线**完全重合**）。
- **非弹性变形**：加载与卸载路径不重合，围成**滞回线（滞回环）**，环所包面积代表耗散的能量。

### 3.2 各向同性线弹性体的广义胡克定律（P25–P40，对应习题 9、15、18）
- **单轴定义**：杨氏模量 $\sigma_x = E\varepsilon_x$；泊松比 $\varepsilon_y = -\nu\varepsilon_x$（纵向拉长时横向按比例收缩）。
- **线弹性叠加原理推导（习题 15）**：
  - $\sigma_x$ 单独作用：$\varepsilon'_x = \dfrac{\sigma_x}{E}$；
  - $\sigma_y$ 单独作用引起 $x$ 向横向收缩：$\varepsilon''_x = -\nu\dfrac{\sigma_y}{E}$；
  - $\sigma_z$ 单独作用引起 $x$ 向横向收缩：$\varepsilon'''_x = -\nu\dfrac{\sigma_z}{E}$；
  - 叠加得三向广义胡克定律（$y, z$ 轮换同理）：
    $$\varepsilon_x = \frac{1}{E}\big[\sigma_x - \nu(\sigma_y + \sigma_z)\big], \quad \varepsilon_y = \frac{1}{E}\big[\sigma_y - \nu(\sigma_x + \sigma_z)\big], \quad \varepsilon_z = \frac{1}{E}\big[\sigma_z - \nu(\sigma_x + \sigma_y)\big]$$
    $$\gamma_{xy} = \frac{\tau_{xy}}{G},\quad \gamma_{yz} = \frac{\tau_{yz}}{G},\quad \gamma_{zx} = \frac{\tau_{zx}}{G} \qquad \left(\varepsilon_{xy} = \frac{\tau_{xy}}{2G}\text{ 等}\right)$$
- **三套常用弹性常数与互换关系（仅 2 个独立常数！）**：
  1. 工程常数 $(E, \nu)$：单轴拉伸测定；
  2. 拉梅常数 $(G, \lambda)$：$G = \dfrac{E}{2(1+\nu)}$（剪切模量），$\lambda = \dfrac{\nu E}{(1+\nu)(1-2\nu)}$；
  3. 体积/剪切模量 $(K, G)$：$K = \dfrac{E}{3(1-2\nu)} = \lambda + \dfrac{2}{3}G$（静水压、纯剪测定）。
- **指标形式与体积/形状解耦（P33–P40）**：
  $$\varepsilon_{ij} = \frac{1+\nu}{E}\sigma_{ij} - \frac{\nu}{E}\sigma_{kk}\delta_{ij}, \qquad \sigma_{ij} = 2G\varepsilon_{ij} + \lambda\varepsilon_{kk}\delta_{ij}$$
  - 体积应变 $\theta = \varepsilon_x+\varepsilon_y+\varepsilon_z = \dfrac{1-2\nu}{E}(\sigma_x+\sigma_y+\sigma_z) = \dfrac{\Theta}{3K}$，故平均应力与体积应变关系为 $\sigma_0 = K\theta = 3K\varepsilon_0$（体积变化）；
  - 偏应力与偏应变关系为 $\sigma'_{ij} = 2G\varepsilon'_{ij}$（形状畸变）。

### 3.3 各向异性线弹性体、Voigt 对称性与独立弹性常数（P57–P70、P79，对应习题 2、10(5)）
- 广义胡克定律一般形式：$\sigma_{ij} = C_{ijkl}\varepsilon_{kl}$，四阶弹性张量 $C_{ijkl}$ 共有 $3^4 = 81$ 个分量。
- **Voigt 对称性（P58–P59、P79 全章总结点名必问！）**：
  $$C_{ijkl} = C_{jikl} = C_{ijlk} = C_{klij}$$
  - 前两条来自应力对称 ($\sigma_{ij}=\sigma_{ji}$) 与应变对称 ($\varepsilon_{kl}=\varepsilon_{lk}$)，将独立常数从 **$81 \to 36$**；
  - 最后一条 $C_{ijkl} = C_{klij}$ 来自弹性应变能存在（$6\times 6$ 矩阵对称），将独立常数从 **$36 \to 21$**！
- **Voigt 缩并记号（P61）**：双下标缩为单下标 $11\to 1,\ 22\to 2,\ 33\to 3,\ 23/32\to 4,\ 13/31\to 5,\ 12/21\to 6$；**注意改写后的 $6\times 6$ 矩阵 $C_{mn}$ 并不是二阶张量**（它只是 4 阶张量的紧凑矩阵写法）。
- **弹性对称面原理（P64–P65）**：存在对称面时，关于该面对称的应力只引起对称应变，反对称的只引起反对称应变（故正交各向异性下**拉压与剪切不耦合**）；沿 $i, j$ 方向性质相同时，对应弹性分量相等。
- **独立弹性常数个数速查表（P70、P79 必记）**：

| 材料对称性类别 | 独立弹性常数个数 | $C_{ij}$ 特征 | 典型代表 |
| :--- | :---: | :--- | :--- |
| 一般各向异性（无对称面） | **21** | $6\times 6$ 对称阵 | 三斜晶体 |
| 1 个弹性对称面 | **13** | 13 个独立项 | 单斜晶体（正长石、云母） |
| 正交各向异性 | **9** | 拉压与剪切不耦合，剪切为对角阵 | 正交晶体（纤维复合材料、木材） |
| 横观各向同性 | **5** | 拉压 4 个、剪切 2 个，$c_{44}=(c_{11}-c_{12})/2$ | 六方晶体、地壳 |
| **各向同性** | **2** | 拉压 2 个、剪切 1 个，$c_{44}=(c_{11}-c_{12})/2$ | 金属（随机多晶） |

### 3.4 应变能密度 $W$ 与应变余能密度 $W_c$（P51–P58，对应习题 10(6)）
- **应变能密度 $W$**（曲线下方，单位体积外力功，状态函数，与变形历史无关）：
  $$W(\varepsilon_{ij}) = \int_0^{\varepsilon_{ij}} \sigma_{ij}\,d\varepsilon_{ij}, \qquad \sigma_{ij} = \frac{\partial W}{\partial \varepsilon_{ij}}\ \text{（格林公式）}$$
- **应变余能密度 $W_c$**（曲线左侧，关于应力积分）：
  $$W_c(\sigma_{ij}) = \int_0^{\sigma_{ij}} \varepsilon_{ij}\,d\sigma_{ij}, \qquad \varepsilon_{ij} = \frac{\partial W_c}{\partial \sigma_{ij}}$$
- **互补关系**：全功矩形 $\sigma_{ij}\varepsilon_{ij} = W + W_c \implies W_c = \sigma_{ij}\varepsilon_{ij} - W$。
- **线弹性特例（P58，习题 10(6)）**：应力-应变呈过原点直线，曲线下方与左侧两三角形全等，因此**应变余能密度等于应变能密度**：
  $$W_c = W = \frac{1}{2}\sigma\varepsilon \quad \left(\text{三维：}\frac{1}{2}\sigma_{ij}\varepsilon_{ij}\right)$$
