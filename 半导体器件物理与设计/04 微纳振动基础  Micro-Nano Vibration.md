---
type: topic-note
topic: 微纳振动基础
english: Micro-Nano Vibration Fundamentals
domain: MEMS
tags:
  - mems
  - solid-mechanics
  - vibration
  - scaling-law
hub: "[[../学习/半导体器件物理与设计]]"
updated: 2026-12-23
---

# 微纳振动基础（Micro-Nano Vibration Fundamentals）

> **定位**：逐页对齐更新后的讲义 `2_04微纳米振动.pdf`（29 页，对应课程大纲 2.3 微纳振动基础），并直接覆盖《固体力学部分考前练习题集》**第 19 题**。
> **返回总控**：[半导体器件物理与设计](../学习/半导体器件物理与设计.md)

---

![](assets/04_micro_vibration.svg)

## 一、单自由度无阻尼自由振动（P4–P11）

- **背景示例（P4）**：压电悬臂梁交流驱动 $V(t) = V_{\text{ac}}\cos(\omega t) \implies$ 等效力 $F_{\text{eq}}(t) = \Gamma V_{\text{ac}}\cos(\omega t)$。
- **运动微分方程（P6–P9）**：
  $$m\ddot{x} + kx = 0 \iff \ddot{x} + \omega_n^2 x = 0$$
  通解 $x(t) = D_1\cos\omega_n t + D_2\sin\omega_n t = A\sin(\omega_n t + \varphi_0)$；给定初值 $x(0)=x_0,\ \dot{x}(0)=\dot{x}_0$ 时：
  $$x(t) = x_0\cos(\omega_n t) + \frac{\dot{x}_0}{\omega_n}\sin(\omega_n t), \qquad A = \sqrt{x_0^2 + \frac{\dot{x}_0^2}{\omega_n^2}}, \qquad \varphi_0 = \arctan\frac{x_0\omega_n}{\dot{x}_0}$$
- **固有频率与周期（P10–P11）**：
  $$\omega_n = \sqrt{\frac{k}{m}}\ (\text{rad/s}), \qquad f_n = \frac{\omega_n}{2\pi} = \frac{1}{2\pi}\sqrt{\frac{k}{m}}\ (\text{Hz}), \qquad T = \frac{1}{f_n} = 2\pi\sqrt{\frac{m}{k}}\ (\text{s})$$
  - **概念辨析（P10）**：$\omega_n$ 是系统的**固有数值特征**，与系统是否在振动、如何振动毫无关系；而振幅 $A$ 和初相 $\varphi_0$ 由初始条件决定，**不是**系统固有属性。

---

## 二、微悬臂梁等效参数、几何缩放律与质量传感（P12–P15，对应习题 19(2)）

- **矩形微悬臂梁（长 $L$、宽 $b$、厚 $h$，P12）**：
  $$I = \frac{bh^3}{12}, \qquad k_{\text{eq}} = \frac{3EI}{L^3} = \frac{Ebh^3}{4L^3}, \qquad m_{\text{eq}} \approx 0.243\,\rho b h L$$
- **几何相似缩放下的振动尺度律（P13，必考！）**：
  当材料不变（$E, \rho$ 不变）、无附加质量，且**所有线性尺寸同时乘以比例系数 $\alpha$** 时：
  - 截面惯性矩：$I \propto \alpha^4$
  - 端刚度：$k_{\text{eq}} \propto \dfrac{\alpha^4}{\alpha^3} = \mathbf{\alpha}$
  - 等效质量：$m_{\text{eq}} \propto \mathbf{\alpha^3}$
  - **固有频率**：
    $$f_n = \frac{1}{2\pi}\sqrt{\frac{k_{\text{eq}}}{m_{\text{eq}}}} \propto \frac{h}{L^2}\sqrt{\frac{E}{\rho}} \propto \sqrt{\frac{\alpha}{\alpha^3}} = \mathbf{\alpha^{-1}}$$
  > **核心结论**：所有线性尺寸减半（$\alpha = 1/2$）$\implies$ 刚度减半、质量缩为 $1/8$ $\implies$ **$f_n$ 变为原来的 2 倍**！（缩小到 $1/100$，频率升高到 $100$ 倍。）
- **自由端附加质量 $\Delta m$ 引起的频移（P15）**：
  假设 $k_{\text{eq}}$ 近似不变：
  $$f'_n = \frac{f_n}{\sqrt{1 + \Delta m / m_{\text{eq}}}} \implies \frac{\Delta f}{f_n} \approx -\frac{\Delta m}{2 m_{\text{eq}}}$$

---

## 三、有阻尼自由振动与微梁损耗通道（P16–P25，对应习题 19(1)）

- **阻尼来源与微纳损耗通道（P17–P18）**：干摩擦、润滑滑动摩擦、气体/液体介质阻尼（如微梁薄气隙 $g$ 压膜阻尼）、支承损耗、热弹性损耗、表面与材料内部损耗；总品质因数按倒数叠加：
  $$\frac{1}{Q} = \sum_i \frac{1}{Q_i}$$
- **粘性阻尼标准方程（P19）**：粘性阻尼力 $F_c = -c\dot{x}$，运动方程
  $$m\ddot{x} + c\dot{x} + kx = 0 \iff \ddot{x} + 2\xi\omega_0\dot{x} + \omega_0^2 x = 0$$
  定义阻尼系数 $\delta = \dfrac{c}{2m}$、无阻尼固有频率 $\omega_0 = \sqrt{\dfrac{k}{m}}$、**阻尼比** $\xi = \dfrac{\delta}{\omega_0} = \dfrac{c}{2\sqrt{km}}$；特征根 $\lambda_{1,2} = -\xi\omega_0 \pm \omega_0\sqrt{\xi^2 - 1}$。
- **三种阻尼类型判别（P20–P25）**：

| 阻尼类型 | 阻尼比条件 | 运动形态 | 核心公式 |
| :--- | :---: | :--- | :--- |
| **欠阻尼** | **$0 < \xi < 1$** ($c < 2\sqrt{km}$) | 衰减往复振动 | $x(t) = A e^{-\xi\omega_0 t}\sin(\omega_d t + \theta)$；$\omega_d = \omega_0\sqrt{1-\xi^2}$，**$f_d = f_n\sqrt{1-\xi^2} < f_n$**，$T_d > T_n$ |
| **临界阻尼** | **$\xi = 1$** | 最快指数回零（非振动） | $x(t) = [x_0 + (\dot{x}_0 + \omega_0 x_0)t]e^{-\omega_0 t}$ |
| **过阻尼** | **$\xi > 1$** | 缓慢指数回零（非振动） | $x(t) = C_1 e^{\lambda_1 t} + C_2 e^{\lambda_2 t}$ |

---

## 四、单自由度系统的简谐受迫振动（P26–P29）

- **微分方程（P26–P28）**：$m\ddot{x} + c\dot{x} + kx = F\sin\omega t$（复指数法用 $F e^{j\omega t}$ 替代）。
- **通解结构**：**非齐次通解 = 齐次通解（暂态响应，阻尼自由振动，逐渐衰减）+ 非齐次特解（稳态响应，持续等幅简谐振动）**：
  $$x(t) = A e^{-\xi\omega_0 t}\sin(\omega_d t + \psi) + X\sin(\omega t - \varphi)$$
  其中稳态振幅与相位滞后角为：
  $$X = \frac{F}{\sqrt{(k - m\omega^2)^2 + c^2\omega^2}}, \qquad \varphi = \arctan\frac{\omega c}{k - m\omega^2}$$
- **两条重要结论（P29）**：
  1. 稳态响应频率**严格等于激振频率 $\omega$**，相位滞后激振力 $\varphi$；
  2. 稳态振幅 $X$ 与相位 $\varphi$ 只取决于系统自身物理参数 $(m,k,c)$ 及激振力 $(F,\omega)$，**与初始条件无关**。
