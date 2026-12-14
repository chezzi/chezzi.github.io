---
title: "Palatini 推导"
description: "Varying the gravitational action with respect to the connection and deriving metric compatibility."
date: 2026-12-14
tags:
  - general relativity
  - Palatini
---

## The gravitational action

$$
S_{\mathrm{grav}}=-\frac12\int d^4x\,\sqrt{-g}\,(R+2\Lambda),
$$

$$
\begin{aligned}
R &= g^{\alpha\beta}\bigl(
  \partial_\mu\Gamma^\mu_{\alpha\beta}
  -\partial_\beta\Gamma^\mu_{\alpha\mu} \\
  &\qquad
  +\Gamma^\mu_{\alpha\beta}\Gamma^\nu_{\mu\nu}
  -\Gamma^\nu_{\alpha\mu}\Gamma^\mu_{\beta\nu}
  \bigr).
\end{aligned}
$$

In the Palatini method, the metric $g_{\mu\nu}$ and the connection
$\Gamma^\mu_{\alpha\beta}$ are treated as independent. Here the connection is
torsion-free, so $\Gamma^\mu_{\alpha\beta}=\Gamma^\mu_{\beta\alpha}$.

## Variation with respect to the connection

Write $h^{\alpha\beta}=\sqrt{-g}\,g^{\alpha\beta}$. Holding the metric fixed gives

$$
\begin{aligned}
\delta S_{\mathrm{grav}}
 &= -\frac12\int d^4x\,h^{\alpha\beta}\bigl[
 \partial_\mu\delta\Gamma^\mu_{\alpha\beta}
 -\partial_\beta\delta\Gamma^\mu_{\alpha\mu} \\
 &\qquad
 +\delta(\Gamma^\mu_{\alpha\beta}\Gamma^\nu_{\mu\nu})
 -\delta(\Gamma^\nu_{\alpha\mu}\Gamma^\mu_{\beta\nu})
 \bigr].
\end{aligned}
$$

Integrating by parts, with the variation vanishing on the boundary, and
expanding the products gives

$$
\begin{aligned}
\delta S_{\mathrm{grav}}
 &= -\frac12\int d^4x\,
 \bigl[
   -\partial_\mu h^{\alpha\beta}
   +h^{\alpha\beta}\Gamma^\nu_{\mu\nu}
   -2h^{\alpha\nu}\Gamma^\beta_{\mu\nu} \\
 &\qquad\qquad
   +\delta^\beta_\mu
   (\partial_\nu h^{\alpha\nu}
   +h^{\rho\sigma}\Gamma^\alpha_{\rho\sigma})
 \bigr]\delta\Gamma^\mu_{\alpha\beta}.
\end{aligned}
$$

Because $\delta\Gamma^\mu_{\alpha\beta}$ is symmetric in $\alpha,\beta$, we can
replace its coefficient by the symmetric part.

## Covariant derivative of the tensor density

A tensor density transforms with both the tensor Jacobian factors and a
factor from the coordinate volume element. For a tensor $T$ and a density
$\mathcal D$ of weight $\omega$, let

$$
J^\mu{}_\nu=\frac{\partial x'^\mu}{\partial x^\nu},
\qquad J=\det(J^\mu{}_\nu),
\qquad K^\mu{}_\nu=\frac{\partial x^\mu}{\partial x'^\nu}.
$$

The tensor and tensor density obey the following transformation laws.

$$
\begin{aligned}
T'^{u_1\cdots u_n}_{v_1\cdots v_m}(x')
 &= J^{u_1}{}_{p_1}\cdots J^{u_n}{}_{p_n}\,
    K^{q_1}{}_{v_1}\cdots K^{q_m}{}_{v_m}\,
    T^{p_1\cdots p_n}_{q_1\cdots q_m}(x),\\
\mathcal D'^{u_1\cdots u_n}_{v_1\cdots v_m}(x')
 &= |J|^{-\omega}\,
    J^{u_1}{}_{p_1}\cdots J^{u_n}{}_{p_n}\,
    K^{q_1}{}_{v_1}\cdots K^{q_m}{}_{v_m}\,
    \mathcal D^{p_1\cdots p_n}_{q_1\cdots q_m}(x).
\end{aligned}
$$

In four dimensions the coordinate volume form is
$\omega_x=dx^0\wedge dx^1\wedge dx^2\wedge dx^3$. Applying the covariant
derivative to each factor gives

$$
\begin{aligned}
\nabla_\mu\omega_x
 &= (\nabla_\mu dx^0)\wedge dx^1\wedge dx^2\wedge dx^3+\cdots\\
 &= -\Gamma^0_{\mu\rho}\,dx^\rho\wedge dx^1\wedge dx^2\wedge dx^3+\cdots\\
 &= -\Gamma^\nu_{\mu\nu}\,\omega_x.
\end{aligned}
$$

Using $\nabla_\mu(\omega_x T)=(\nabla_\mu\omega_x)T+\omega_x\nabla_\mu T$,
the derivative of the weight-one density $h^{\alpha\beta}$ is

$$
\begin{aligned}
\nabla_\mu h^{\alpha\beta}
 &= \partial_\mu h^{\alpha\beta}
   +\Gamma^\alpha_{\mu\nu}h^{\nu\beta}
   +\Gamma^\beta_{\mu\nu}h^{\alpha\nu}
   -\Gamma^\nu_{\mu\nu}h^{\alpha\beta},\\
\nabla_\mu h^{\mu\beta}
 &= \partial_\mu h^{\mu\beta}
   +\Gamma^\beta_{\mu\nu}h^{\mu\nu}.
\end{aligned}
$$

## Connection equation and metric compatibility

The symmetrized variation now reads

$$
\begin{aligned}
\delta S_{\mathrm{grav}}
 &=-\frac12\int d^4x\left(
   -\nabla_\mu h^{\alpha\beta}
   +\tfrac12\delta^\beta_\mu\nabla_\nu h^{\alpha\nu}
   +\tfrac12\delta^\alpha_\mu\nabla_\nu h^{\beta\nu}
   \right)\delta\Gamma^\mu_{\alpha\beta}.
\end{aligned}
$$

Stationarity gives

$$
\nabla_\mu h^{\alpha\beta}
-\tfrac12\delta^\beta_\mu\nabla_\nu h^{\alpha\nu}
-\tfrac12\delta^\alpha_\mu\nabla_\nu h^{\beta\nu}=0.
$$

Contracting $\mu$ with $\beta$ in four dimensions gives

$$
\left(1-\frac42-\frac12\right)\nabla_\nu h^{\alpha\nu}
=-\frac32\nabla_\nu h^{\alpha\nu}=0.
$$

Substituting this into the connection equation yields $\nabla_\mu h^{\alpha\beta}=0$.
Expanding the density factor gives

$$
\begin{aligned}
0=\nabla_\mu h^{\alpha\beta}
 &= \bigl(\partial_\mu\sqrt{-g}-\Gamma^\nu_{\mu\nu}\sqrt{-g}\bigr)
    g^{\alpha\beta}+\sqrt{-g}\,\nabla_\mu g^{\alpha\beta}\\
 &= \sqrt{-g}\left(
    \tfrac12 g^{\alpha\beta}g^{\rho\sigma}\nabla_\mu g_{\rho\sigma}
    +\nabla_\mu g^{\alpha\beta}\right).
\end{aligned}
$$

Contracting with $g_{\alpha\beta}$ and using
$g_{\alpha\beta}\nabla_\mu g^{\alpha\beta}
=-g^{\rho\sigma}\nabla_\mu g_{\rho\sigma}$ gives

$$
\left(\frac42-1\right)g^{\rho\sigma}\nabla_\mu g_{\rho\sigma}=0.
$$

Both covariant derivatives vanish, so the connection is metric-compatible.

$$
\nabla_\mu g^{\alpha\beta}=0,
\qquad
\nabla_\mu g_{\alpha\beta}=0.
$$
