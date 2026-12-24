---
type: formula-sheet
topic: 固体力学公式速查
english: Solid Mechanics Formula Sheet
domain: MEMS
tags:
  - mems
  - solid-mechanics
  - cheat-sheet
  - exercises
hub: "[[../学习/半导体器件物理与设计]]"
updated: 2026-12-24
---

# 微纳米固体力学 · 全章公式与考题精解总表（2.1–2.4 全 221 页）

> **覆盖范围**：`2_01弹性力学基础`（79 页）+ `2_02微纳米尺度固体力学现象`（55 页）+ `2_04微纳米振动`（29 页）+ `2_03压电和挠曲电`（58 页），并把《固体部分考前练习题》（**全部计算/推导/论述题 第 11–22 题**）直接嵌入对应公式下方，方便对照公式一遍过关。
> **返回总控**：[半导体器件物理与设计](../学习/半导体器件物理与设计.md)

---

## 一、2.1 弹性力学基础

### 1.1 应力、主应力与屈服判据
- **应力矢量与柯西公式**：
  $$\mathbf{T}^{(n)} = \lim_{\Delta A\to 0}\frac{\Delta \mathbf{F}}{\Delta A}, \qquad \mathbf{T}^{(n)} = \mathbf{n}\cdot\boldsymbol{\sigma}\ \ (T_i^{(n)} = n_j\sigma_{ji})$$
- **柯西应力张量**（对称矩阵，6 个独立分量，正应力拉正压负）：
  $$[\sigma_{ij}] = \begin{bmatrix} \sigma_x & \tau_{xy} & \tau_{xz} \\ \tau_{yx} & \sigma_y & \tau_{yz} \\ \tau_{zx} & \tau_{zy} & \sigma_z \end{bmatrix}, \qquad \tau_{xy}=\tau_{yx},\ \tau_{yz}=\tau_{zy},\ \tau_{zx}=\tau_{xz}$$
- **三维主应力特征方程**：
  $$\det[\sigma_{ij} - \sigma_n \delta_{ij}] = 0 \iff -\sigma_n^3 + I_1\sigma_n^2 - I_2\sigma_n + I_3 = 0$$
  - $I_1 = \sigma_x + \sigma_y + \sigma_z = \sigma_1 + \sigma_2 + \sigma_3$
  - $I_2 = \sigma_x\sigma_y + \sigma_y\sigma_z + \sigma_z\sigma_x - \tau_{xy}^2 - \tau_{yz}^2 - \tau_{zx}^2 = \sigma_1\sigma_2 + \sigma_2\sigma_3 + \sigma_3\sigma_1$
  - $I_3 = \det[\sigma_{ij}] = \sigma_1\sigma_2\sigma_3$
- **平面应力主应力速算**（$\sigma_z=\tau_{yz}=\tau_{zx}=0$）：必有一主应力为 $0$，另两个为
  $$\sigma_{\max,\min} = \frac{\sigma_x + \sigma_y}{2} \pm \sqrt{\left(\frac{\sigma_x - \sigma_y}{2}\right)^2 + \tau_{xy}^2}$$
- **三维莫尔圆最大切应力**：$\tau_{\max} = \dfrac{1}{2}(\sigma_1 - \sigma_3)$（$\sigma_1 \ge \sigma_2 \ge \sigma_3$）。
- **球/偏应力分解与 von Mises 等效应力**：
  $$\tilde{\sigma}_{ij} = \frac{1}{3}(\sigma_x+\sigma_y+\sigma_z)\delta_{ij}, \qquad \sigma'_{ij} = \sigma_{ij} - \tilde{\sigma}_{ij}, \qquad \sigma_{\text{vM}} = \sqrt{\frac{(\sigma_1-\sigma_2)^2 + (\sigma_2-\sigma_3)^2 + (\sigma_3-\sigma_1)^2}{2}}$$
- **质量守恒与雅可比**：$\rho\,dV = \rho_0\,dV_0$，$J = \dfrac{dV}{dV_0} = \dfrac{\rho_0}{\rho}$。

> [!example] 考题 11：应力矩阵与主应力
> **题目**：某点应力分量（MPa）：$\sigma_x=100,\ \sigma_y=100,\ \sigma_z=-140,\ \tau_{xy}=-40,\ \tau_{yz}=120,\ \tau_{zx}=0$。写出应力矩阵，求三个主应力并按从大到小排列。
>
> **解**：
> 1. 应力矩阵：
>    $$[\sigma] = \begin{bmatrix} 100 & -40 & 0 \\ -40 & 100 & 120 \\ 0 & 120 & -140 \end{bmatrix}\,\text{MPa}$$
> 2. 三个不变量：
>    - $I_1 = 100 + 100 - 140 = 60$
>    - $I_2 = 100\times 100 + 100(-140) + (-140)(100) - (-40)^2 - 120^2 - 0^2 = -34000$
>    - $I_3 = \det[\sigma] = 100\big(100(-140)-120^2\big) - (-40)\big((-40)(-140)-0\big) = -2\,616\,000$
> 3. 特征方程：$\sigma^3 - 60\sigma^2 - 34000\sigma + 2616000 = 0$，计算器求根并从大到小排列：
>    **$\sigma_1 \approx 169.53\,\text{MPa},\quad \sigma_2 \approx 80.99\,\text{MPa},\quad \sigma_3 \approx -190.52\,\text{MPa}$**。

> [!example] 考题 18（第 1 问）：薄膜中的三维应力矩阵与主应力
> **题目**：各向同性线弹性薄膜处于平面应力状态（厚度为 $z$ 轴），面内应力 $\sigma_x=80\,\text{MPa},\ \sigma_y=20\,\text{MPa},\ \tau_{xy}=40\,\text{MPa}$。写出三维应力矩阵，求三个主应力。
>
> **解**：
> 1. 平面应力即 $\sigma_z=\tau_{yz}=\tau_{zx}=0$，三维应力矩阵：
>    $$[\sigma] = \begin{bmatrix} 80 & 40 & 0 \\ 40 & 20 & 0 \\ 0 & 0 & 0 \end{bmatrix}\,\text{MPa}$$
> 2. 一个主应力为 $0$，另两个面内主应力：
>    $$\sigma_{\max,\min} = \frac{80+20}{2} \pm \sqrt{\left(\frac{80-20}{2}\right)^2 + 40^2} = 50 \pm \sqrt{30^2+40^2} = 50 \pm 50 \implies 100\,\text{MPa},\ 0\,\text{MPa}$$
>    故三个主应力（从大到小）为：**$\sigma_1 = 100\,\text{MPa},\quad \sigma_2 = 0\,\text{MPa},\quad \sigma_3 = 0\,\text{MPa}$**。*(第 2 问见下方 1.3 广义胡克定律)*

---

### 1.2 位移、应变与微小转动
- **小变形分解**：$u_i = u_i^0 + \varepsilon_{ij}\,dx_j + \omega_{ij}\,dx_j$，$\varepsilon_{ij} = \frac{1}{2}(u_{i,j}+u_{j,i})$，$\omega_{ij} = \frac{1}{2}(u_{i,j}-u_{j,i})$。
- **应变-位移关系**（**加号是剪切；张量切应变 $\varepsilon_{ij}$ 必须带 $\frac{1}{2}$！**）：
  $$\varepsilon_x = \frac{\partial u}{\partial x},\quad \varepsilon_y = \frac{\partial v}{\partial y},\quad \varepsilon_z = \frac{\partial w}{\partial z}$$
  $$\gamma_{xy} = \frac{\partial u}{\partial y} + \frac{\partial v}{\partial x},\quad \varepsilon_{xy} = \frac{1}{2}\gamma_{xy} = \frac{1}{2}\left(\frac{\partial u}{\partial y} + \frac{\partial v}{\partial x}\right)\quad\text{（}yz, zx\text{ 轮换）}$$
- **微小转动向量**（**减号是转动**，按 $x\to y\to z\to x$ 轮换）：
  $$\omega_x = \frac{1}{2}\left(\frac{\partial w}{\partial y} - \frac{\partial v}{\partial z}\right), \qquad \omega_y = \frac{1}{2}\left(\frac{\partial u}{\partial z} - \frac{\partial w}{\partial x}\right), \qquad \omega_z = \frac{1}{2}\left(\frac{\partial v}{\partial x} - \frac{\partial u}{\partial y}\right)$$
  *(纯刚体微小转动判据：所有应变分量为 $0$，且转动分量不为 $0$。)*
- **应变协调方程（圣维南）**：$\varepsilon_{ij,kl}+\varepsilon_{kl,ij}-\varepsilon_{ik,jl}-\varepsilon_{jl,ik}=0$（二维：$\dfrac{\partial^2\varepsilon_x}{\partial y^2}+\dfrac{\partial^2\varepsilon_y}{\partial x^2}=2\dfrac{\partial^2\varepsilon_{xy}}{\partial x\partial y}$）。

> [!example] 考题 12：线性位移场
> **题目**：已知 $u = u_0 + C_{11}x + C_{12}y + C_{13}z$，$v = v_0 + C_{21}x + C_{22}y + C_{23}z$，$w = w_0 + C_{31}x + C_{32}y + C_{33}z$，求 6 个独立应变分量和 3 个微小转动分量。
>
> **解**（常数项 $u_0, v_0, w_0$ 求偏导为 0）：
> - 6 个独立应变分量：
>   $$\varepsilon_x = C_{11},\quad \varepsilon_y = C_{22},\quad \varepsilon_z = C_{33}$$
>   $$\varepsilon_{xy} = \frac{1}{2}(C_{12}+C_{21}),\quad \varepsilon_{yz} = \frac{1}{2}(C_{23}+C_{32}),\quad \varepsilon_{zx} = \frac{1}{2}(C_{31}+C_{13})$$
>   *(注：工程剪应变为 $\gamma_{xy}=C_{12}+C_{21}$ 等，不除以 2。)*
> - 3 个微小转动分量：
>   $$\omega_x = \frac{1}{2}(C_{32}-C_{23}),\quad \omega_y = \frac{1}{2}(C_{13}-C_{31}),\quad \omega_z = \frac{1}{2}(C_{21}-C_{12})$$

> [!example] 考题 13：指定点的应变和转动
> **（1）平面问题**，$(x,y)=(1,2)$：$u=(2x^2-10)\times 10^{-2},\ v=3xy\times 10^{-2}$。
> - 偏导在 $(1,2)$：$\frac{\partial u}{\partial x}=4x=4,\ \frac{\partial u}{\partial y}=0,\ \frac{\partial v}{\partial x}=3y=6,\ \frac{\partial v}{\partial y}=3x=3$（均 $\times 10^{-2}$）。
> - 应变张量：$[\varepsilon] = \begin{bmatrix} 4 & 3 \\ 3 & 3 \end{bmatrix}\times 10^{-2}$；
> - 微小转动向量：$\omega_z = \frac{1}{2}(6-0)\times 10^{-2} = 3\times 10^{-2}$，即 **$\boldsymbol{\omega} = (0,\ 0,\ 3\times 10^{-2})$**。
>
> **（2）空间问题**，$(x,y,z)=(2,1,3)$：$u=(4x^2+3z)\times 10^{-2},\ v=8yz\times 10^{-2},\ w=(z^2-3xy)\times 10^{-2}$。
> - 偏导在 $(2,1,3)$（单位 $\times 10^{-2}$）：
>   $\frac{\partial u}{\partial x}=8x=16,\ \frac{\partial u}{\partial y}=0,\ \frac{\partial u}{\partial z}=3$；
>   $\frac{\partial v}{\partial x}=0,\ \frac{\partial v}{\partial y}=8z=24,\ \frac{\partial v}{\partial z}=8y=8$；
>   $\frac{\partial w}{\partial x}=-3y=-3,\ \frac{\partial w}{\partial y}=-3x=-6,\ \frac{\partial w}{\partial z}=2z=6$。
> - 切应变：$\varepsilon_{xy}=\frac{1}{2}(0+0)=0$，$\varepsilon_{yz}=\frac{1}{2}(8-6)=1$，$\varepsilon_{zx}=\frac{1}{2}(-3+3)=0$（$\times 10^{-2}$）。
> - 应变张量：$[\varepsilon] = \begin{bmatrix} 16 & 0 & 0 \\ 0 & 24 & 1 \\ 0 & 1 & 6 \end{bmatrix}\times 10^{-2}$；
> - 微小转动向量：
>   $\omega_x = \frac{1}{2}(-6-8)=-7$，$\omega_y = \frac{1}{2}(3-(-3))=3$，$\omega_z = \frac{1}{2}(0-0)=0$（$\times 10^{-2}$），
>   即 **$\boldsymbol{\omega} = (-7,\ 3,\ 0)\times 10^{-2}$**。

> [!example] 考题 14：指定点的应变状态
> **（1）平面问题**，$(x,y)=(0,2)$：$u=(3x^2+20)\times 10^{-2},\ v=4xy\times 10^{-2}$。
> - 在 $(0,2)$：$\frac{\partial u}{\partial x}=6x=0,\ \frac{\partial u}{\partial y}=0,\ \frac{\partial v}{\partial x}=4y=8,\ \frac{\partial v}{\partial y}=4x=0$（$\times 10^{-2}$）。
> - 应变张量：**$[\varepsilon] = \begin{bmatrix} 0 & 4 \\ 4 & 0 \end{bmatrix}\times 10^{-2}$**。
>
> **（2）空间问题**，$(x,y,z)=(1,3,4)$：$u=(6x^2+15)\times 10^{-2},\ v=8zy\times 10^{-2},\ w=(3z^2-2xy)\times 10^{-2}$。
> - 在 $(1,3,4)$（$\times 10^{-2}$）：
>   $\frac{\partial u}{\partial x}=12x=12,\ \frac{\partial u}{\partial y}=0,\ \frac{\partial u}{\partial z}=0$；
>   $\frac{\partial v}{\partial x}=0,\ \frac{\partial v}{\partial y}=8z=32,\ \frac{\partial v}{\partial z}=8y=24$；
>   $\frac{\partial w}{\partial x}=-2y=-6,\ \frac{\partial w}{\partial y}=-2x=-2,\ \frac{\partial w}{\partial z}=6z=24$。
> - 切应变：$\varepsilon_{xy}=0$，$\varepsilon_{yz}=\frac{1}{2}(24-2)=11$，$\varepsilon_{zx}=\frac{1}{2}(-6+0)=-3$（$\times 10^{-2}$）。
> - 应变张量：**$[\varepsilon] = \begin{bmatrix} 12 & 0 & -3 \\ 0 & 32 & 11 \\ -3 & 11 & 24 \end{bmatrix}\times 10^{-2}$**。

> [!example] 考题 17：区分剪切变形和刚体转动
> **题目**：$a = 2.0\times 10^{-3}$，两组平面位移场 `1) u = -ay, v = ax`、`2) u = ay, v = ax`。分别求 $\varepsilon_{xy}, \gamma_{xy}, \omega_z$，并指出哪组对应刚体微小转动及依据。
>
> **解**：
> - **第 1 组（$u=-ay,\ v=ax$）**：$\frac{\partial u}{\partial x}=0,\ \frac{\partial v}{\partial y}=0,\ \frac{\partial u}{\partial y}=-a,\ \frac{\partial v}{\partial x}=a$：
>   - **$\varepsilon_{xy} = 0,\quad \gamma_{xy} = 0,\quad \omega_z = \frac{1}{2}(a - (-a)) = a = 2.0\times 10^{-3}\,\text{rad}$**。
> - **第 2 组（$u=ay,\ v=ax$）**：$\frac{\partial u}{\partial x}=0,\ \frac{\partial v}{\partial y}=0,\ \frac{\partial u}{\partial y}=a,\ \frac{\partial v}{\partial x}=a$：
>   - **$\varepsilon_{xy} = a = 2.0\times 10^{-3},\quad \gamma_{xy} = 2a = 4.0\times 10^{-3},\quad \omega_z = \frac{1}{2}(a - a) = 0$**。
> - **判断与依据**：**第 1 组对应刚体微小转动**。依据：第 1 组所有应变分量（$\varepsilon_x = \varepsilon_y = \varepsilon_{xy} = 0$）全为零（无形状与尺寸变形），仅绕 $z$ 轴的微小转动角 $\omega_z = a \neq 0$；第 2 组 $\omega_z=0$ 但 $\varepsilon_{xy}\neq 0$，是纯剪切变形。

---

### 1.3 广义胡克定律、弹性常数与应变能
- **各向同性三向广义胡克定律**（叠加法推导，$y, z$ 轮换）：
  $$\varepsilon_x = \frac{1}{E}\big[\sigma_x - \nu(\sigma_y + \sigma_z)\big], \qquad \gamma_{xy} = \frac{\tau_{xy}}{G} \ \left(\varepsilon_{xy} = \frac{\tau_{xy}}{2G}\right)$$
  指标形式：$\varepsilon_{ij} = \dfrac{1+\nu}{E}\sigma_{ij} - \dfrac{\nu}{E}\sigma_{kk}\delta_{ij}$，$\sigma_{ij} = 2G\varepsilon_{ij} + \lambda\varepsilon_{kk}\delta_{ij}$。
- **三套弹性常数互换**（各向同性仅 **2** 个独立常数）：
  $$G = \frac{E}{2(1+\nu)}, \qquad K = \frac{E}{3(1-2\nu)} = \lambda + \frac{2}{3}G, \qquad \lambda = \frac{\nu E}{(1+\nu)(1-2\nu)}$$
  体积/形状解耦：$\theta = \varepsilon_x+\varepsilon_y+\varepsilon_z = \dfrac{1-2\nu}{E}\Theta = \dfrac{\Theta}{3K}$，$\sigma_0 = K\theta = 3K\varepsilon_0$，$\sigma'_{ij} = 2G\varepsilon'_{ij}$。
- **各向异性与 Voigt 对称性**：$\sigma_{ij} = C_{ijkl}\varepsilon_{kl}$，$C_{ijkl}=C_{jikl}=C_{ijlk}=C_{klij}$；独立常数个数：**21（三斜）→ 13（单斜）→ 9（正交）→ 5（横观各向同性）→ 2（各向同性）**。
- **应变能密度与应变余能密度**：
  $$W = \int_0^{\varepsilon}\sigma\,d\varepsilon\ \left(\sigma_{ij}=\frac{\partial W}{\partial\varepsilon_{ij}}\right), \qquad W_c = \int_0^{\sigma}\varepsilon\,d\sigma, \qquad W + W_c = \sigma_{ij}\varepsilon_{ij}$$
  **线弹性特例**：$W_c = W = \dfrac{1}{2}\sigma\varepsilon$。

> [!example] 考题 15：从单轴拉伸推导三向应力下的应变
> **题目**：分别考虑 $\sigma_x,\ \sigma_y,\ \sigma_z$ 单独作用时产生的 $x$ 向应变，由杨氏模量与泊松比定义，利用线性叠加原理推导 $\varepsilon_x$。
>
> **推导**：
> 1. $\sigma_x$ 单独作用时，由杨氏模量定义产生纵向伸长：$\varepsilon'_x = \dfrac{\sigma_x}{E}$；
> 2. $\sigma_y$ 单独作用时，沿 $y$ 向产生 $\varepsilon_y = \dfrac{\sigma_y}{E}$，由泊松比定义在垂直的 $x$ 向产生横向收缩：$\varepsilon''_x = -\nu\varepsilon_y = -\nu\dfrac{\sigma_y}{E}$；
> 3. $\sigma_z$ 单独作用时，同理在 $x$ 向产生横向收缩：$\varepsilon'''_x = -\nu\varepsilon_z = -\nu\dfrac{\sigma_z}{E}$；
> 4. 由线弹性叠加原理，三者相加得：
>    $$\varepsilon_x = \varepsilon'_x + \varepsilon''_x + \varepsilon'''_x = \frac{1}{E}\big[\sigma_x - \nu(\sigma_y + \sigma_z)\big]$$

> [!example] 考题 18（第 2 问）：薄膜应变与厚度变化
> **题目**：接 18(1)，已知 $E = 160\,\text{GPa} = 160\times 10^3\,\text{MPa}$，$\nu = 0.25$，$\sigma_x=80\,\text{MPa},\ \sigma_y=20\,\text{MPa},\ \sigma_z=0$，原厚度 $t = 2.0\,\mu\text{m}$。求 $\varepsilon_x,\ \varepsilon_z$ 及厚度变化。
>
> **解**：
> - $\varepsilon_x = \dfrac{1}{E}[\sigma_x - \nu(\sigma_y + \sigma_z)] = \dfrac{80 - 0.25\times 20}{160\times 10^3} = \mathbf{4.6875\times 10^{-4}}$；
> - $\varepsilon_z = \dfrac{1}{E}[\sigma_z - \nu(\sigma_x + \sigma_y)] = \dfrac{-0.25\times(80 + 20)}{160\times 10^3} = \mathbf{-1.5625\times 10^{-4}}$；
> - 厚度变化：$\Delta t = t\cdot \varepsilon_z = 2.0\,\mu\text{m}\times(-1.5625\times 10^{-4}) = -3.125\times 10^{-4}\,\mu\text{m} = \mathbf{-0.3125\,\text{nm}}$（薄膜**变薄 $0.3125\,\text{nm}$**）。

---

## 二、2.2 微纳米尺度固体力学现象

- **球形纳米晶界面体积分数**：$C_i = \dfrac{3d\delta(d-\delta)+\delta^3}{d^3}$；短程有序条件：$r_a \le \dfrac{d}{2}$。
- **Gryaznov 位错稳定临界尺寸**：$l_p = \dfrac{G\cdot b}{\sigma_p}$（金属约 $15\,\text{nm}$）。
- **经典 Hall-Petch 关系**：$\sigma_s = \sigma_0 + k d^{-1/2}$，$H = H_0 + k d^{-1/2}$（晶粒细于临界尺寸后位错机制失效转为晶界滑移 $\implies$ 反 Hall-Petch，屈服强度降低）。
- **纳米压痕 Oliver–Pharr 公式**：$H = \dfrac{P_{\max}}{A}$，$S = \dfrac{dP}{dh} = \dfrac{2}{\sqrt{\pi}}E_r\sqrt{A}$，$\dfrac{1}{E_r} = \dfrac{1-\nu^2}{E} + \dfrac{1-\nu_i^2}{E_i}$，$h_c = h_{\max} - \varepsilon\dfrac{P_{\max}}{S}$。
- **微观摩擦公式**：黏着摩擦 $F = A_r\tau_m + F_p$；界面摩擦 $F = C_1 P^{2/3} + C_2 P + C_3 P^{4/3}$。

> [!example] 考题 16：用固体力学原理改进 MEMS/NEMS 器件（论述参考示范）
> **题目**：任选一种 MEMS/NEMS 传感器或执行器，举例说明如何利用应力集中、弹性模量或压电效应等原理优化器件性能，指出调整的设计参数并解释如何影响输出。
>
> **参考答法（以压阻式 MEMS 压力传感器为例）**：
> - **调整的设计参数**：在硅弹性膜片边缘（或梁根部）压敏电阻布置区**开设局部应力集中槽/减薄局部厚度 $h$**，或在允许范围内选用更低弹性模量 $E$ 的膜片材料。
> - **影响输出的力学链路**：由板/梁弯曲理论，结构弯曲刚度正比于 $Eh^3$；减薄厚度并引入几何截面突变会在压敏电阻区产生显著**应力集中**，在相同待测气压 $P$ 下使该处局部主应力 $\sigma$ 大幅放大 $\implies$ 由压阻效应 $\Delta R/R = \pi_l\sigma_l + \pi_t\sigma_t$，惠斯通电桥输出电压显著增大 $\implies$ **传感器灵敏度大幅提升**（设计中需控制最大主应力低于硅的断裂强度并避免过低刚度导致带宽/量程恶化）。

---

## 三、2.3 微纳振动基础

- **单自由度无阻尼固有频率**：
  $$\omega_n = \sqrt{\frac{k}{m}}\ (\text{rad/s}), \qquad f_n = \frac{\omega_n}{2\pi} = \frac{1}{2\pi}\sqrt{\frac{k}{m}}\ (\text{Hz}), \qquad T = \frac{1}{f_n}$$
  *(高频避坑：**`1 ng = 10⁻¹² kg`**；求 $f_n$ 务必除以 **$2\pi$**！)*
- **矩形微悬臂梁与几何相似缩放律**：
  $$I = \frac{bh^3}{12}, \qquad k_{\text{eq}} = \frac{3EI}{L^3} = \frac{Ebh^3}{4L^3}, \qquad m_{\text{eq}} \approx 0.243\,\rho b h L$$
  全尺寸同乘 $\alpha$（材料不变）：$I \propto \alpha^4,\ k_{\text{eq}} \propto \alpha,\ m_{\text{eq}} \propto \alpha^3 \implies \mathbf{f_n \propto \dfrac{h}{L^2}\sqrt{\dfrac{E}{\rho}} \propto \alpha^{-1}}$。
- **自由端附加质量频移**：$f'_n = \dfrac{f_n}{\sqrt{1 + \Delta m / m_{\text{eq}}}} \implies \dfrac{\Delta f}{f_n} \approx -\dfrac{\Delta m}{2m_{\text{eq}}}$。
- **粘性阻尼自由振动与品质因数**：
  $$m\ddot{x} + c\dot{x} + kx = 0 \iff \ddot{x} + 2\xi\omega_n\dot{x} + \omega_n^2 x = 0, \qquad \xi = \frac{c}{2\sqrt{km}}, \qquad \frac{1}{Q} = \sum_i \frac{1}{Q_i}$$
  - **$0 < \xi < 1$（欠阻尼，衰减振动）**：$\omega_d = \omega_n\sqrt{1-\xi^2}$，**$f_d = f_n\sqrt{1-\xi^2} < f_n$**；
  - $\xi = 1$（临界阻尼）、$\xi > 1$（过阻尼）：均为指数衰减，非振动。
- **简谐受迫振动稳态响应**（稳态频率恒等于 $\omega$，与初值无关）：
  $$X = \frac{F}{\sqrt{(k - m\omega^2)^2 + c^2\omega^2}}, \qquad \varphi = \arctan\frac{\omega c}{k - m\omega^2}$$

> [!example] 考题 19：微悬臂梁的固有频率
> **题目**：微悬臂梁等效刚度 $k = 0.80\,\text{N/m}$，等效质量 $m = 5.0\,\text{ng}$，阻尼比 $\xi = 0.10$。
> （1）判断阻尼类型，求 $f_n$ 和 $f_d$；（2）材料不变、所有线性尺寸减半、无附加质量，$f_n$ 变为原来的几倍？说明理由。
>
> **解**：
> - **（1）**：因 $0 < \xi = 0.10 < 1$，为**欠阻尼**自由振动。
>   换算 $m = 5.0\,\text{ng} = 5.0\times 10^{-12}\,\text{kg}$：
>   $$\omega_n = \sqrt{\frac{0.80}{5.0\times 10^{-12}}} = 4.0\times 10^5\,\text{rad/s} \implies f_n = \frac{\omega_n}{2\pi} \approx \mathbf{63.66\,\text{kHz}}$$
>   $$f_d = f_n\sqrt{1 - \xi^2} = 63.66\times\sqrt{1 - 0.10^2} \approx \mathbf{63.34\,\text{kHz}}$$
> - **（2）**：设线性尺寸缩放比例 $\alpha = \frac{1}{2}$，材料（$E,\rho$）不变且无附加质量：
>   $k_{\text{eq}} = \dfrac{Ebh^3}{4L^3} \propto \alpha = \dfrac{1}{2}$，$m_{\text{eq}} \propto \rho bhL \propto \alpha^3 = \dfrac{1}{8}$，
>   故 $f_n = \dfrac{1}{2\pi}\sqrt{\dfrac{k_{\text{eq}}}{m_{\text{eq}}}} \propto \sqrt{\dfrac{1/2}{1/8}} = \mathbf{2}$ —— **$f_n$ 变为原来的 2 倍**（质量下降比刚度更快）。

---

## 四、2.4 压电与挠曲电力学基础

### 4.1 四类压电方程与器件换算
- **宏观器件 4 座换算桥**：
  $$\chi = \frac{F}{A}\ (\text{拉正压负}), \qquad \Delta t = t x, \qquad |U| = t|E|, \qquad |Q| = A|D|$$
  *(电位移 $\mathbf{D} = \varepsilon_0\mathbf{E} + \mathbf{P}$，零电场时 $D = P$；等效电容电压 $U_a = q/C_a$。)*
- **四类压电方程**（上排已知 $E \to$ `d, e`；下排已知 $D \to$ `g, h`；求 $\chi$ 或 $E$ 时交叉项带负号）：
  - **`d` 型**（自变量 $\chi, E$，**母方程**）：$x = s^E\chi + d^t E,\quad D = d\chi + \varepsilon^\chi E$
  - **`e` 型**（自变量 $x, E$）：$\chi = c^E x - e^t E,\quad D = e x + \varepsilon^x E$
  - **`g` 型**（自变量 $\chi, D$）：$x = s^D\chi + g^t D,\quad E = -g\chi + \beta^\chi D$
  - **`h` 型**（自变量 $x, D$）：$\chi = c^D x - h^t D,\quad E = -h x + \beta^x D$
  - **系数互换**：$c^E=(s^E)^{-1},\ \beta^\chi=(\varepsilon^\chi)^{-1},\ \beta^x=(\varepsilon^x)^{-1}$；$e=dc^E,\ g=\beta^\chi d,\ h=\beta^x e$；$\varepsilon^x=\varepsilon^\chi-dc^Ed^t,\ s^D=s^E-d^t\beta^\chi d,\ c^D=c^E+e^t\beta^x e$。
  - **边界条件暗语**：自由 $\chi=0$、夹持 $x=0$、短路/电荷放大器 $E=0$、开路/高阻电压表 $D=0$。

> [!example] 考题 20：四类压电方程的选用
> **题目**：写出已知的两个物理量，并从 `d, e, g, h` 型中选用对应压电方程。
>
> **解**：
> 1. 已知轴向应力 + 接近似短路电荷放大器 $\implies$ 已知 **$(\chi,\ E)$**（$E\approx 0$）$\implies$ 选 **`d` 型**；
> 2. 两端固定长度不变 + 施加已知电压 $\implies$ 已知 **$(x,\ E)$**（$x = 0$）$\implies$ 选 **`e` 型**；
> 3. 爆震传感器已知应力 + 接高阻电压表近似开路 $\implies$ 已知 **$(\chi,\ D)$**（$D\approx 0$）$\implies$ 选 **`g` 型**；
> 4. 贴梁压电薄膜已知应变 + 开路且初始无自由电荷 $\implies$ 已知 **$(x,\ D)$**（$D = 0$）$\implies$ 选 **`h` 型**。

> [!example] 考题 22：同一块压电陶瓷片的传感与驱动（压轴综合题）
> **已知**：$A=10\,\text{mm}^2=10^{-5}\,\text{m}^2$，$t=0.50\,\text{mm}=5.0\times 10^{-4}\,\text{m}$；$x=s^E\chi+d_{33}E,\ D=d_{33}\chi+\varepsilon^\chi E$；$s^E=1.25\times 10^{-11}\,\text{Pa}^{-1}$，$d_{33}=250\times 10^{-12}\,\text{C/N}$，$\varepsilon^\chi=1.25\times 10^{-8}\,\text{F/m}$。
>
> **解**：
> 1. **短路测压（$E=0,\ F=10\,\text{N}$ 压缩）**：
>    $\chi = -\dfrac{F}{A} = \mathbf{-1.0\,\text{MPa}}$；$D = d_{33}\chi = -2.5\times 10^{-4}\,\text{C/m}^2$；$|Q| = A|D| = d_{33}F = \mathbf{2.5\,\text{nC}}$。
> 2. **开路测压（$D=0,\ \chi=-1.0\,\text{MPa}$）**：
>    $0 = d_{33}\chi + \varepsilon^\chi E \implies E = -\dfrac{d_{33}\chi}{\varepsilon^\chi} = +2.0\times 10^4\,\text{V/m} \implies |U| = t|E| = \mathbf{10\,\text{V}}$。
>    若 $A$ 加倍而 $t, F$ 不变：$\chi=-F/A$ 减半 $\implies |E|$ 减半 $\implies$ **开路电压减半（变 $5\,\text{V}$）**。
> 3. **自由驱动（$\chi=0,\ U=100\,\text{V}$ 沿极化方向）**：
>    $E = \dfrac{U}{t} = 2.0\times 10^5\,\text{V/m}$；$x = d_{33}E = \mathbf{5.0\times 10^{-5}}$；$\Delta t = tx = \mathbf{25\,\text{nm}}$。
>    本问利用**逆压电效应**，前两问利用**正压电效应**。
> 4. **两端固定驱动（$x=0,\ E=2.0\times 10^5\,\text{V/m}$）**：
>    $0 = s^E\chi + d_{33}E \implies \chi = -\dfrac{d_{33}E}{s^E} = \mathbf{-4.0\,\text{MPa}}$（压应力）；对支座作用力 $|F| = A|\chi| = \mathbf{40\,\text{N}}$。
>    **原因**：外加电场使陶瓷片产生自由伸长趋势（$+d_{33}E$），刚性支座阻止其伸长并迫使内部产生等大反向的弹性压缩应变（$s^E\chi = -d_{33}E$）使总位移为零，从而产生内部压应力并对支座输出推力（阻挡力）。

### 4.2 挠曲电与总电极化公式
- **非均匀变形介电体总电极化**：
  $$P_i = k_{ij}^e E_j + d_{ijk}\varepsilon_{jk} + \mu_{ijkl}\frac{\partial\varepsilon_{kl}}{\partial x_j}$$
- **正挠曲电**（中心对称材料，零电场纯弯曲）：$P_z = \mu\dfrac{\partial\varepsilon_{xx}}{\partial z}$；**负（逆）挠曲电**：$\sigma_{ij} = \mu_{ijkl}E_{k,l} + c_{ijkl}\varepsilon_{kl}$。

> [!example] 考题 21：弯曲介电薄膜的极化
> **题目**：中心对称介电薄膜零电场下纯弯曲，$\varepsilon_{xx}(z) = -\kappa z$，$\kappa = 200\,\text{m}^{-1}$；已知 $P_z = \mu\dfrac{\partial\varepsilon_{xx}}{\partial z}$，$\mu = 8.0\,\text{nC/m}$。求中性面和上表面的 $P_z$；若改为均匀拉伸，极化如何变化？
>
> **解**：
> 1. 求应变梯度：$\dfrac{\partial\varepsilon_{xx}}{\partial z} = -\kappa = -200\,\text{m}^{-1}$（沿厚度方向为**常数**，与 $z$ 无关！）；
> 2. **中性面（$z=0$）与上表面的 $P_z$ 相等**（中性面虽应变为 0，但应变梯度不为 0）：
>    $$P_z = \mu(-\kappa) = (8.0\times 10^{-9})\times(-200) = -1.6\times 10^{-6}\,\text{C/m}^2 = \mathbf{-1.6\,\mu\text{C/m}^2}$$
> 3. **改为均匀拉伸**：应变 $\varepsilon_{xx}$ 为常数 $\implies$ 应变梯度 $\dfrac{\partial\varepsilon_{xx}}{\partial z} = 0$；又因中心对称（无压电效应）且零电场 $\implies$ **极化强度 $P_z$ 变为 0**。
