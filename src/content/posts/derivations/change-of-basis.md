---
title: "基底变换与对易关系"
description: "以暴涨中的模函数为例，从等时正则对易关系推出产生与湮灭算符的对易关系。"
date: 2026-12-14
tags:
  - inflation
  - canonical quantization
---

## 傅里叶展开

以暴涨为例，考虑 $(\boldsymbol{k},-\boldsymbol{k})$ 的子空间。先从场 $\chi$
和共轭动量 $\pi$ 的等时对易关系出发。

$$
\begin{aligned}
[\chi(\boldsymbol{x},t),\pi(\boldsymbol{y},t)]
 &= i\delta^{(3)}(\boldsymbol{x}-\boldsymbol{y}),\\
[\chi(\boldsymbol{x},t),\chi(\boldsymbol{y},t)]
 &= [\pi(\boldsymbol{x},t),\pi(\boldsymbol{y},t)] = 0.
\end{aligned}
$$

模算符的归一化取决于模函数内积的选取。$\chi$ 的傅里叶展开为

$$
\begin{aligned}
\chi(\boldsymbol{x},t)
 &= \frac{1}{\sqrt{2}}\int\frac{d^3k}{(2\pi)^{3/2}}
 \bigl(e^{i\boldsymbol{k}\cdot\boldsymbol{x}}v_k^*(t)a_k^-
 +e^{-i\boldsymbol{k}\cdot\boldsymbol{x}}v_k(t)a_k^+\bigr)\\
 &= \frac{1}{\sqrt{2}}\int\frac{d^3k}{(2\pi)^{3/2}}\,
 e^{i\boldsymbol{k}\cdot\boldsymbol{x}}
 \bigl(v_k^*(t)a_k^-+v_{-k}(t)a_{-k}^+\bigr).
\end{aligned}
$$

第二行在产生算符项中作了积分变量替换 $\boldsymbol{k}\mapsto-\boldsymbol{k}$。
同理，$\pi$ 的展开为

$$
\begin{aligned}
\pi(\boldsymbol{x},t)
 &= \frac{1}{\sqrt{2}}\int\frac{d^3k}{(2\pi)^{3/2}}
 \bigl(e^{i\boldsymbol{k}\cdot\boldsymbol{x}}v_k^{*\,\prime}(t)a_k^-
 +e^{-i\boldsymbol{k}\cdot\boldsymbol{x}}v_k'(t)a_k^+\bigr)\\
 &= \frac{1}{\sqrt{2}}\int\frac{d^3k}{(2\pi)^{3/2}}\,
 e^{i\boldsymbol{k}\cdot\boldsymbol{x}}
 \bigl(v_k^{*\,\prime}(t)a_k^-+v_{-k}'(t)a_{-k}^+\bigr).
\end{aligned}
$$

## 反解模算符

用 $\widetilde{\chi}_k$ 和 $\widetilde{\pi}_k$ 表示逆傅里叶变换后的系数。

$$
\begin{aligned}
v_k^*a_k^-+v_{-k}a_{-k}^+
 &= \sqrt{2}\,\widetilde{\chi}_k
  = \sqrt{2}\int\frac{d^3x}{(2\pi)^{3/2}}\,
    e^{-i\boldsymbol{k}\cdot\boldsymbol{x}}\chi(\boldsymbol{x},t),\\
v_k^{*\,\prime}a_k^-+v_{-k}'a_{-k}^+
 &= \sqrt{2}\,\widetilde{\pi}_k
  = \sqrt{2}\int\frac{d^3x}{(2\pi)^{3/2}}\,
    e^{-i\boldsymbol{k}\cdot\boldsymbol{x}}\pi(\boldsymbol{x},t).
\end{aligned}
$$

因为 $v_k$ 和 $v_{-k}$ 满足相同的方程，取相同初始条件便有 $v_k=v_{-k}$。
模函数满足 Wronskian 归一化条件

$$
\frac{v_k'v_k^*-v_kv_k^{*\,\prime}}{2i}=1.
$$

于是解得

$$
\begin{aligned}
a_k^-
 &= \sqrt{2}\frac{v_k'\widetilde{\chi}_k-v_k\widetilde{\pi}_k}
                    {v_k'v_k^*-v_kv_k^{*\,\prime}}\\
 &= -\frac{i}{\sqrt{2}}\bigl(v_k'\widetilde{\chi}_k-v_k\widetilde{\pi}_k\bigr),\\
a_{-k}^+
 &= \frac{i}{\sqrt{2}}
 \bigl(v_k^{*\,\prime}\widetilde{\chi}_k-v_k^*\widetilde{\pi}_k\bigr).
\end{aligned}
$$

## 产生与湮灭算符的对易关系

计算 $[a_p^-,a_q^+]$ 时，只有 $\chi$ 与 $\pi$ 的交叉项有贡献。其中

$$
\begin{aligned}
[\widetilde{\chi}_p,\widetilde{\pi}_{-q}]
 &= i\int\frac{d^3x\,d^3y}{(2\pi)^3}\,
    e^{-i\boldsymbol{p}\cdot\boldsymbol{x}+i\boldsymbol{q}\cdot\boldsymbol{y}}
    \delta^{(3)}(\boldsymbol{x}-\boldsymbol{y})\\
 &= i\int\frac{d^3x}{(2\pi)^3}\,
    e^{-i(\boldsymbol{p}-\boldsymbol{q})\cdot\boldsymbol{x}}\\
 &= i\delta^{(3)}(\boldsymbol{p}-\boldsymbol{q}),
\end{aligned}
$$

而 $[\widetilde{\pi}_p,\widetilde{\chi}_{-q}]=-i\delta^{(3)}(\boldsymbol{p}-\boldsymbol{q})$。
代入上面的模算符表达式，得到

$$
\begin{aligned}
[a_p^-,a_q^+]
 &= \tfrac12\bigl(
    -v_p'v_q^*[\widetilde{\chi}_p,\widetilde{\pi}_{-q}]
    -v_pv_q^{*\,\prime}[\widetilde{\pi}_p,\widetilde{\chi}_{-q}]\bigr)\\
 &= \frac{i}{2}\bigl(-v_p'v_q^*+v_pv_q^{*\,\prime}\bigr)
    \delta^{(3)}(\boldsymbol{p}-\boldsymbol{q})\\
 &= \delta^{(3)}(\boldsymbol{p}-\boldsymbol{q}).
\end{aligned}
$$
