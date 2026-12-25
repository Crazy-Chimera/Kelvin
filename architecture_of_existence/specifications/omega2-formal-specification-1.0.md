# Ω² Formal Specification 1.0 — Memory Layer

**Project:** Kelvin — Architecture of Existence  
**Version:** 1.0 | **Status:** Formal specification draft | **Branch:** main  
**Depends on:** Φ Formal Specification 1.0, Ω Formal Specification 1.0, Unified Mathematical Core 1.0

> Ω² is the source's name for a memory field. This specification uses M internally to prevent confusion with the algebraic square Ω·Ω. Categories: **SOURCE**, **AUTHOR DECISION**, **FORMALIZATION**, **HYPOTHESIS**.

## 1. Purpose and naming

The Ω² layer represents accumulated or retained process history.

[
M:=	ext{memory field (source symbol }Omega^2	ext{)}.
]

Unless a separate model explicitly states otherwise, M is not the algebraic product Ω·Ω. The source symbol Ω² is retained for compatibility; software SHOULD use memory or M internally.

## 2. Inputs and dimensions

The layer consumes canonical signed Ω, Φ when a Φ-weighted profile is selected, timestamps and time units, initial memory state, explicit profile identifier, and optional decay parameter λ.

Under canonical Ω, [Ω]=T⁻². For dimensionless Φ:
- ∫Ωdt has units T⁻¹;
- ∫ΦΩdt has units T⁻¹;
- in \\dot{M}=ΦΩ−λM, [λ]=T⁻¹.

If Φ has units, the weighted memory has units [Φ]T⁻¹. Units must be computed and recorded, not silently assumed.

## 3. Competing source and author definitions

### 3.1 Original source definition

**SOURCE:** the original Ω² document gives:
[
M_B(x,t)=M_{B,0}(x)+
int_{t_0}^{t}Phi(x,	au)Omega(x,	au),d	au.
]

It also gives the leaky-memory equation:
[
dot M=PhiOmega-lambda M.
]

These are preserved as source-defined profiles. The cumulative integral and leaky ODE are different models for λ>0.

### 3.2 Later canonical author decision

**AUTHOR DECISION M-01:** the later decision document selects the unweighted integral as the canonical cumulative memory for new development:

[
oxed{M_A(x,t)=M_{A,0}(x)+
int_{t_0}^{t}Omega(x,	au),d	au},
qquad
oxed{dot M_A=Omega}.
]

This supersedes the source-weighted integral only for the new canonical profile. It does not delete or rewrite the original equation.

### 3.3 Required profile identifiers

Every result MUST identify its profile:

| Profile ID | Definition | Status |
|---|---|---|
| canonical_cumulative | \\dot{M}A=Ω | author-selected canonical |
| source_weighted_cumulative | \\dot{M}B=ΦΩ | original source profile |
| source_weighted_leaky | \\dot{M}=ΦΩ−λM | original source ODE |
| omega_driven_leaky | \\dot{M}=Ω−λM | new optional model; requires separate approval |

A generic omega2() function without explicit profile selection is non-conforming.

## 4. Cumulative profiles

For initial time t₀ and initial state M₀:

Canonical author profile:
[
M_A(t)=M_{A,0}+int_{t_0}^{t}Omega(	au),d	au.
]

Original source-weighted profile:
[
M_B(t)=M_{B,0}+int_{t_0}^{t}Phi(	au)Omega(	au),d	au.
]

They are not generally equivalent. They coincide only under additional conditions, such as Φ=1 throughout the integration domain and matching initial states.

Cumulative signed memory need not be monotonic. It increases where its input is positive and decreases where its input is negative. The unconstrained integral may be negative.

## 5. Signed history versus nonnegative stock

**AUTHOR DECISION M-04/M-05:** Ω may be signed; negative input is associated with forgetting/degradation, while the author also proposes nonnegative memory and a zero clamp.

These requirements cannot be represented by one unconstrained signed integral without changing its mathematics. This specification distinguishes:

### 5.1 Signed history H

[
H(t)=H_0+int_{t_0}^{t}Omega(	au),d	au.
]

H may be negative. It preserves the signed cumulative history and is the direct integral of Ω.

### 5.2 Nonnegative stock M₊

An optional stock satisfies M₊≥0 and requires a separately declared positivity-preserving rule. One possible reflected rule is:
[
dot M_+=
egin{cases}
q(t),&M_+>0,\
max(0,q(t)),&M_+=0,
end{cases}
]
where q is the declared input (Ω or ΦΩ according to the profile).

This is a nonlinear constrained model, not the unconstrained integral. It must not be described as mathematically identical to H. “Negative input means forgetting” is an interpretation, not a theorem. No silent clipping is permitted.

## 6. Leaky memory

### 6.1 Source leaky profile

**SOURCE:**
[
dot M=PhiOmega-lambda M,qquadlambdage0.
]

For q(t)=Φ(t)Ω(t), constant λ, and initial value M₀ at t₀:
[
M(t)=M_0e^{-lambda(t-t_0)}
+int_{t_0}^{t}e^{-lambda(t-	au)}q(	au),d	au.
]

For λ=0 it reduces to source-weighted cumulative memory. For constant q and λ>0:
[
M_*=rac{q}{lambda}.
]
This equilibrium is not a universal maximum.

### 6.2 Variable decay rate

A time- or state-dependent λ(t), such as λ₀f(Φ(t)), is an advanced optional extension. It requires λ(t)≥0 for the decay interpretation, units T⁻¹, a specified function and domain, a new profile/version identifier, and independent tests.

## 7. Initial conditions and maximum

Default for a newly initialized cumulative system:
[
M(t_0)=0.
]
Existing systems may use a nonzero baseline or imported initial state, but it must be explicit.

A finite Mmax does not follow from cumulative integration. It requires a saturation, capacity or boundary model.

A Bekenstein-style information bound may constrain information capacity under specified assumptions. The conventional bit bound has the form:
[
N_{m bits}lerac{2pi ER}{hbar cln2},
]
where E is system energy and R a characteristic radius. This bound cannot be applied directly to M while M has units T⁻¹. A conversion such as Nbits=κM requires a separately defined, dimensionally valid calibration. Numerical estimates for brains, computers, civilizations or the observable universe are not adopted as constants without supporting assumptions and sources.

## 8. Spatial memory density and transport

If a spatial volume representation is selected, define:
[
ho_M(x,t)=rac{M(x,t)}{V}
]
with V explicitly defined (local cell volume, control volume, or another measure).

If M has units T⁻¹, then in three spatial dimensions ρM has units T⁻¹L⁻³. It is not automatically bits per cubic metre.

**SOURCE:** Jμ=∇μM. This is a gradient covector, not by itself a transport flux or conservation law.

A separate diffusion model may define:
[
mathbf J=-D
ablaho_M,
]
and a balance equation:
[
partial_tho_M+
ablacdot(mathbf vho_M)
=D
abla^2ho_M+S.
]

For the units above, [D]=L²T⁻¹ and [S]=T⁻²L⁻³. Geometry, boundary conditions, velocity field and source/sink definitions must be specified. This optional transport model is not implied by the source gradient alone.

## 9. Atemporal bootstrap

The cumulative integrals here are causal, time-ordered constructions depending on a lower integration boundary t₀. They do not by themselves define an atemporal memory field containing past, present and future.

The source statement S₀=E⁻¹(S*) is retained as a conceptual hypothesis. It cannot be treated as an executable boundary condition until the state space, map E, inverse, existence, uniqueness and boundary formulation are specified.

A bootstrap/global-memory model requires its own formal specification and must not be merged into canonical_cumulative by implication.

## 10. Coupling to recursive depth R

The author decision document proposes:
[
dot R=alpha Mleft(1-rac{R}{R_{max}}ight),
qquad
dot M=eta ROmegaleft(1-rac{M}{M_{max}}ight).
]

This is an optional coupled dynamical ansatz, not a consequence of the canonical memory integral. It must specify signed/nonnegative status of M, Rmax and Mmax with units, initial conditions, parameter units/signs, positivity handling when Ω<0, and whether it replaces or supplements cumulative memory.

If R is dimensionless, M has units T⁻¹ and Ω has units T⁻², α and β are dimensionless in this parameterization. Different unit choices change these requirements.

The M equation can drive M negative when Ω<0 unless constrained. No constraint is implicit.

## 11. Downstream equations

Source proposals for gravity, quantum measurement, black-hole information, dark energy, dark matter, cosmological expansion, recursive depth and consciousness thresholds remain hypotheses or ansätze. None follows from the memory definition alone.

Every dependent equation must declare variables/types, units and parameter dimensions, domain/singularities, tensor rank and geometric conventions, initial/boundary conditions, derivation status, limiting cases, and measurable predictions/falsification criteria if empirical.

A logarithm requires a positive dimensionless argument; an exponential requires a dimensionless exponent; a square-root radicand must be nonnegative. Proposed consciousness thresholds are not measurements of consciousness without independent operational validation.

## 12. Interface contract

The memory layer consumes typed Ω and, for source-weighted profiles, typed Φ. It returns:
- M or H value;
- memory profile ID and unit;
- initial condition and integration origin;
- timestamp and spatial identity;
- signed/nonnegative policy;
- λ and decay semantics, if applicable;
- numerical integration method and uncertainty.

For sampled data, integration method and interpolation assumptions must be explicit. Reject non-increasing timestamps and non-finite inputs unless a model explicitly supports them.

## 13. Acceptance tests

### Cumulative
1. zero input preserves initial state;
2. constant q yields M(t)=M₀+q(t−t₀);
3. piecewise-constant input matches analytic integration;
4. source-weighted and canonical profiles differ when Φ is not identically one;
5. negative input decreases signed history and is not silently clipped;
6. seconds/milliseconds conversion preserves the same physical result when all quantities are converted consistently.

### Nonnegative stock
7. declared boundary rule prevents values below zero;
8. at M₊=0, negative input does not drive stock negative;
9. behavior is tested separately from signed history.

### Leaky source profile
10. λ=0 reduces to source-weighted cumulative memory;
11. zero input yields M(t)=M₀exp(−λ(t−t₀));
12. constant q and λ>0 approach q/λ;
13. negative q and initial states are tested;
14. λ<0 is rejected unless a separately named growth model is specified.

### Shared
15. reject NaN/infinite values unless explicitly supported;
16. require strictly increasing sample times;
17. store profile ID, units, initial conditions, integration method and λ;
18. tests validate software behavior, not physical or metaphysical claims.

## 14. Open decisions

- M-01: discrete-time integration and interpolation scheme;
- M-02: whether applications need signed history, nonnegative stock, or both;
- M-03: calibrated conversion between M and information units;
- M-04: capacity/saturation model if Mmax is required;
- M-05: variable λ and definition of f(Φ);
- M-06: spatial geometry and boundary conditions for transport;
- M-07: formal atemporal bootstrap model;
- M-08: whether coupled R–M dynamics is a separate optional profile;
- M-09: derivation/testing of each proposed physical coupling.

## 15. Decision log

| ID | Decision | Status |
|---|---|---|
| M-D01 | Use M internally for the named Ω² memory field | accepted |
| M-D02 | New canonical cumulative profile is ∫Ωdt | author decision adopted |
| M-D03 | Preserve original ∫ΦΩdt as source-weighted profile | accepted |
| M-D04 | Preserve source leaky ODE as separate profile | accepted |
| M-D05 | Distinguish signed history from nonnegative stock | accepted |
| M-D06 | Do not infer finite maximum from cumulative integration | accepted |
| M-D07 | Gradient is not automatically a flux | accepted |
| M-D08 | Causal integral is not the atemporal bootstrap | accepted |
| M-D09 | Coupled R–M dynamics remains optional ansatz | pending |
| M-D10 | Physical claims require independent derivation and evidence | accepted |

## 16. Implementation gate

This specification defines memory profiles and their mathematical behavior. It does not yet authorize one default positivity policy or discrete-time numerical method across all applications. Implement profiles separately, with explicit identifiers and tests. Do not silently clamp signed integrals, replace ΦΩ with Ω, or conflate M with Ω squared.

No physical claim is promoted to validated status by inclusion in this specification.
