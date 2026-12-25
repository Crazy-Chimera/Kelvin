# Unified Mathematical Core 1.0 — Draft

**Project:** Kelvin / Architecture of Existence  
**Status:** Normative mathematical contract draft for layers Φ, Ω, and Ω²-memory  
**Version:** 1.0-draft  
**Date:** 2026-12-25  
**Target:** Crazy-Chimera/Kelvin, branch main

> This document formalizes a computationally usable core. It does not assert that physical, cosmological, quantum, or consciousness hypotheses have been empirically validated. Source statements, author decisions, formal consequences, and hypotheses are distinguished.

## 0. Status vocabulary

- **SOURCE** — stated in the original Φ, Ω, or Ω² source documents.
- **AUTHOR DECISION** — a later explicit decision by the author. Where it changes a source definition, both versions remain recorded.
- **FORMALIZATION** — a precise mathematical interpretation adopted here.
- **HYPOTHESIS** — a proposed claim not derived by the core equations.

Governing rules: never silently rewrite a source equation; never conflate the named memory field Ω² with the algebraic square Ω·Ω; declare types, domains, units, and aggregation semantics; and do not infer empirical truth from dimensional consistency.

## 1. Common mathematical setting

Let X be an explicitly declared spatial domain (for example, a finite graph or a region of ℝⁿ), T=[t₀,t₁] a time interval with declared unit, s(x,t)∈𝒮 a system state, and evolution be specified by either ∂ₜs=F(s,u,t) or a discrete transition sₙ₊₁=Fₙ(sₙ,uₙ).

The spatial representation and temporal semantics are model configuration. No implicit averaging over nodes, volume, or time is permitted.

### 1.1 Default unit/type table

| Quantity | Meaning | Default unit / type |
|---|---|---|
| Φ | structure measure | declared scalar; positive where used in Ω |
| R | recursive-depth measure | dimensionless, continuous; R>0 in Ω |
| Ω | process measure | T⁻² under canonical definition |
| Ωτ | normalized process measure | dimensionless |
| M | memory field (source alias Ω²) | T⁻¹ for canonical integral of Ω |
| K | consistency | dimensionless, [0,1] |
| C | complexity / cost | declared nonnegative scalar |
| E | raw inelegance C/K | units of C if K dimensionless |
| τ₀ | reference timescale | T |
| λ | memory-decay rate | T⁻¹ in leaky-memory equation |

These are default formalization choices, not a claim that every source document already supplies these units.

## 2. Layer Φ — structure

### 2.1 Source definition

**SOURCE:** the Φ document introduces an entanglement/information density:

    Φ_V(t) = (1/V) · Σ_(A,B) I(A:B;t)

where V (written V_P in the Ω source) is a declared physical volume and the sum is over a declared set of pairs. The Ω source additionally describes Φ as a local real scalar field with Φ∈[0,1]. These source formulations do not by themselves establish that the volume-normalized information density is already dimensionless or bounded by 1; that requires a specified information measure, pair-counting convention, and normalization. The computational contract must therefore record whether Φ is the raw density or a normalized local structure field. The source also introduces E=C/K and the ideal reference condition K=1, C=0.

The source does not fully settle whether I(A:B) is Shannon mutual information, quantum mutual information, an entanglement measure, or a separately defined “informion”. These are not interchangeable.

### 2.2 Formal type distinction

Implementations MUST distinguish:

- Φ_V: volume-normalized information/structure density;
- φ(x,t): local scalar structure field, if a local field model is selected;
- Φ_G: graph-based operational statistic, if a finite graph implementation is selected.

A graph statistic divided by node count is not automatically the same quantity as a physical density divided by volume. The selected interpretation and unit must be stored in metadata.

Where Ω is evaluated, the selected structure variable must be positive and differentiable, or have a declared discrete-time analogue.

### 2.3 K, C, and E

**SOURCE:** E=C/K.

**FORMALIZATION:**

    K: S → [0,1]
    C: S → [0,∞)
    E_raw(s) = C(s)/K(s), only when K(s)>0

The source's discussion treats this ratio as a quantity to minimize (raw inelegance / cost ratio), not as a maximized aesthetic score.

For K>0:

    ∂E/∂C = 1/K
    ∂E/∂K = -C/K²

At K=0, E_raw is undefined. The implementation must return an explicit undefined/error state, not silently clamp K or divide by an epsilon.

**AUTHOR DECISION / OPEN:** C and K are state functionals whose operational definitions are domain-specific. Their claimed equivalence to the Φ master equation is not established by this core.

### 2.4 Substrate*

The source's ideal reference condition is K=1, C=0. This is a formal target point in the selected metric space. Reachability, stability, existence in a physical system, and attainability are not implied.

## 3. Layer Ω — process

### 3.1 Canonical definition

**SOURCE and AUTHOR DECISION O-01:** preserve the source equation as canonical:

    Ω(x,t) = (∂ₜΦ(x,t)/Φ(x,t)) · (∂ₜR(x,t)/R(x,t))

For a trajectory x(t), use the material derivative where appropriate:

    Dq/Dt = ∂ₜq + v·∇q

The specification must declare whether Ω is evaluated at a fixed spatial point (partial derivative) or along a moving trajectory (material derivative). Default: fixed x.

### 3.2 Domain and regularity

The continuous expression requires Φ(x,t)>0, R(x,t)>0, differentiability in the selected time coordinate, and both derivatives against the same time parameterization.

At Φ=0 or R=0, the expression is undefined. Boundary limits are trajectory-dependent. No universal divergence or finite continuation is implied.

The author decision treats R as continuous real-valued recursive depth, R∈[0,∞); the logarithmic derivative additionally requires R>0. Local, average, network, and maximum R are distinct aggregates and must not be interchanged without declared operators and weights.

### 3.3 Dimensions and sign

If Φ and R are dimensionless, each relative derivative has units T⁻¹, hence [Ω]=T⁻².

- Ω>0: relative rates have the same sign (both increase or both decrease).
- Ω<0: relative rates have opposite signs.
- Ω=0: at least one relative rate is zero; this does not imply both fields are static.

Therefore Ω's sign alone does not mean progress, regression, improvement, or degradation.

### 3.4 Normalization

**AUTHOR DECISION O-02/O-03, formalized with dimensional correction:**

Choose and declare a positive reference timescale τ₀ appropriate to the modeled domain:

    Ω_τ₀ = τ₀² · Ω

This is dimensionless. The reference timescale is metadata and must be recorded with rationale and units.

A bounded comparison transform may be defined for nonnegative Ω:

    Ω_hat = (Ω/Ω_s) / (1 + Ω/Ω_s), with Ω_s>0 and Ω≥0

It maps [0,∞) to [0,1). It is not defined at Ω=−Ω_s, and signed-domain behavior must be handled explicitly. It is not the canonical Ω and MUST NOT be substituted into dynamical equations unless a separate model version says so.

The uncorrected expression Ω/(1+Ω) is invalid when Ω is dimensional and is not accepted as a general signed transform.

### 3.5 Elegance-rate quantity is separate

The source Ω is not generally equal to the relative rate of change of E. Given E=C/K, C>0, K>0:

    -(dE/dt)/E = (dK/dt)/K - (dC/dt)/C

Define, if needed, a separate quantity:

    Ω_E := -(dE/dt)/E, with [Ω_E]=T⁻¹

Ω_E is not a synonym for canonical Ω. Any proposed coupling such as Ω_E=τ_c·Ω is a separate hypothesis requiring derivation and validation.

### 3.6 Source equation for E dynamics

The source also gives a relation of the form dE/dt=−Ω·E. With dimensionless E and canonical [Ω]=T⁻², this is dimensionally inconsistent. It is retained as a source statement but is not accepted as a valid consequence of the canonical Ω definition. A correction requires an additional coefficient with units of time or a different Ω-like variable; no correction is silently selected here.

## 4. Layer Ω² — memory

### 4.1 Naming

The source calls the memory field Ω². Internally this specification uses M to avoid confusing it with the algebraic square Ω·Ω:

    M := memory field (source symbol Ω²)

No identity M=Ω·Ω is assumed.

### 4.2 Competing source and author definitions

**SOURCE, original Ω² document:**

    M_B(x,t) = M_B,0(x) + ∫[t₀,t] Φ(x,τ)·Ω(x,τ) dτ

It also gives the leaky-memory equation:

    dM/dt = Φ·Ω − λ·M

**AUTHOR DECISION M-01 (later decision):** the canonical cumulative memory profile is instead:

    M_A(x,t) = M_A,0(x) + ∫[t₀,t] Ω(x,τ) dτ
    dM_A/dt = Ω

This later author decision is adopted as the canonical profile for new implementations. The original Φ-weighted source profile is preserved as a separately named source profile. Neither is silently substituted for the other.

For dimensionless Φ and canonical [Ω]=T⁻², both M_A and M_B have units T⁻¹, but they encode different inputs and interpretations.

### 4.3 Memory profiles

An implementation must identify the profile explicitly:

- canonical_cumulative: dM_A/dt=Ω;
- source_weighted_cumulative: dM_B/dt=Φ·Ω;
- source_weighted_leaky: dM/dt=Φ·Ω−λ·M;
- any leaky model driven directly by Ω is a new profile and must receive a distinct identifier and specification.

For the source leaky profile, λ≥0, [λ]=T⁻¹, and:

    M(t) = M₀·exp(−λ(t−t₀))
           + ∫[t₀,t] exp(−λ(t−τ))·Φ(τ)·Ω(τ) dτ

For constant input q=Φ·Ω and λ>0, equilibrium is M*=q/λ. This is not a universal maximum.

### 4.4 Signed history and nonnegative memory stock

The author decision allows signed Ω input but also proposes that memory M remain nonnegative and be clamped at zero. These are not the same mathematical object.

The core distinguishes:

- H(t)=H₀+∫Ωdt: signed cumulative history; it may be negative;
- M₊(t)≥0: optional nonnegative memory stock, governed by an explicitly selected positivity-preserving rule.

For example, a reflected stock driven by q may use:

    dM₊/dt = q,       when M₊>0
    dM₊/dt = max(0,q), when M₊=0

This is a nonlinear constrained model, not the unconstrained integral. It must not be described as mathematically identical to H. “Negative input means forgetting” is an interpretation, not a theorem.

### 4.5 Initial conditions and maximum

- New cumulative system default: M(t₀)=0, unless the run declares a baseline or imported initial state.
- Existing system: initial memory is explicit input.
- A bootstrap or global maximum requires a separate boundary-value or saturation model.
- A finite maximum does not follow from cumulative integration alone.

A Bekenstein-style information bound may constrain a separately defined information capacity, but it does not directly bound M until a conversion between M's units and information units is specified. Any numerical capacity estimate must state the physical system, energy, radius, boundary, and assumptions.

### 4.6 Spatial transport

The source expression J_μ=∇_μM is a gradient covector. It is not automatically a transport flux or a conservation law.

A separate transport model may define:

    J = −D·∇ρ_M, with ρ_M=M/V

for an explicitly defined volume/density representation, followed by a balance equation such as:

    ∂ₜρ_M + ∇·(v·ρ_M) = D·∇²ρ_M + S

The dimensions of D, S, and ρ_M, the spatial domain, and boundary conditions must be declared. If M has units T⁻¹, then ρ_M is not automatically measured in bits per volume.

### 4.7 Atemporal bootstrap

A causal integral over [t₀,t] is time-ordered and depends on a temporal boundary. It is not, by itself, an atemporal field containing past, present, and future.

The source's bootstrap statement S₀=E⁻¹(S*) is retained as a conceptual/source hypothesis. It is outside the canonical cumulative-memory definition until the state space, map E, inverse, existence, uniqueness, and boundary conditions are formally specified.

## 5. Cross-layer relationships

The accepted dependency chain for the new canonical profile is:

    (Φ,R) → Ω → M_A

For the original Φ-weighted source profile:

    (Φ,Ω) → M_B

The following are not implied:

- Ω does not automatically imply an increase in K or a decrease in C;
- M does not automatically imply consciousness, quantum collapse, gravity, dark matter, dark energy, or retrocausality;
- a memory gradient is not automatically a flux;
- positive Ω does not imply nonnegative M unless initial conditions and input history ensure it;
- a finite M maximum is not implied by cumulative memory.

A coupled R–M dynamical system may be explored as a separate model family. For example:

    dR/dt = α·M·(1−R/R_max)
    dM/dt = β·R·Ω·(1−M/M_max)

This is a model ansatz, not an identity derived from the core. It requires declared bounds, initial conditions, parameter units, and positivity handling. With signed Ω, the second equation can drive M below zero unless constrained.

## 6. Downstream equation admission contract

Any equation imported from source appendices or future layers Γ–ΙΩΤΑ must include:

1. variable definitions and mathematical types;
2. units for every term and parameter;
3. domain and singularity conditions;
4. tensor-rank / scalar / vector compatibility;
5. initial and boundary conditions;
6. derivation status: identity, consequence, ansatz, or hypothesis;
7. limiting-case behavior;
8. a reproducible test or a stated reason why it is not computationally testable.

This applies to source master equations, gravity modifications, quantum operators, entropy relations, cosmological expansion formulas, consciousness thresholds, and information-flow equations. They remain hypotheses or research targets unless separately derived and validated.

## 7. Computational acceptance criteria

### 7.1 Ω

- Constant Φ or constant R gives Ω=0.
- Φ=Φ₀·exp(a·t), R=R₀·exp(b·t) gives Ω=a·b.
- Both fields increasing exponentially gives Ω>0.
- Both fields decreasing exponentially also gives Ω>0.
- Opposite relative trends give Ω<0.
- Rescaling time t'=s·t gives Ω'=Ω/s².
- Φ≤0 or R≤0 is rejected for the continuous canonical formula.
- Partial-time and material derivatives are tested as distinct modes.
- Normalized Ω and Ω_E are not confused with canonical Ω.

### 7.2 Memory

- Canonical cumulative profile matches analytic integration for zero, constant, and piecewise-constant Ω.
- Source-weighted profile matches analytic integration of Φ·Ω.
- The two cumulative profiles are shown to differ for nonconstant/nonunit Φ.
- Signed history is not silently clamped.
- Nonnegative stock obeys its declared boundary rule at zero.
- Leaky profile with λ=0 reduces to its corresponding cumulative input profile.
- Leaky profile with zero input decays as M₀·exp(−λt).
- Constant-input leaky profile approaches q/λ for λ>0.
- Negative input and initial conditions are tested explicitly.
- Seconds/milliseconds conversion preserves physical results when parameters and inputs are converted consistently.

### 7.3 Shared

- Reject NaN and infinite inputs unless a model explicitly supports them.
- Require strictly increasing time samples for numerical integration.
- Never silently regularize a singularity.
- Store profile identifiers, units, reference timescale, initial conditions, and derivative mode with every result.
- Tests establish mathematical/software behavior only, not physical truth.

## 8. Open decision register

- **U-01:** exact operational meaning and measure of Φ for each domain;
- **U-02:** continuous-time, discrete-time, or both for Ω, including discretization;
- **U-03:** aggregation rules for R_local, R_avg, R_net, and R_max;
- **U-04:** domain-specific choice and provenance of τ₀;
- **U-05:** whether M is signed, nonnegative, or represented by both H and M₊ in each application;
- **U-06:** whether and how source-weighted and author-canonical memory profiles are compared or converted;
- **U-07:** information-unit conversion for M, if required;
- **U-08:** formal bootstrap boundary-value model;
- **U-09:** derivation or rejection of source equation dE/dt=−Ω·E;
- **U-10:** empirical status of proposed thresholds and physical couplings;
- **U-11:** exact transport and conservation laws for spatial memory;
- **U-12:** whether a coupled R–M system is adopted as a separate optional model.

## 9. Decision log

| ID | Decision | Status |
|---|---|---|
| D-Φ-01 | Preserve source Φ density and distinguish graph/local operational variants | accepted |
| D-Φ-02 | Preserve E=C/K as raw inelegance to minimize; undefined at K=0 | accepted |
| D-Ω-01 | Canonical Ω remains product of relative Φ and R rates | accepted |
| D-Ω-02 | Canonical Ω has units T⁻² when Φ,R are dimensionless | accepted under assumptions |
| D-Ω-03 | Use τ₀²·Ω for dimensionless normalization | accepted |
| D-Ω-04 | Keep Ω signed; use corrected sign semantics | accepted |
| D-Ω-05 | Keep Ω_E separate from Ω | accepted |
| D-M-01 | New canonical memory is ∫Ωdt | author decision adopted |
| D-M-02 | Preserve original ∫ΦΩdt as source-weighted profile | accepted |
| D-M-03 | Preserve source leaky ODE as separate profile | accepted |
| D-M-04 | Distinguish signed history from nonnegative memory stock | accepted |
| D-M-05 | Atemporal bootstrap is not identified with causal integration | accepted |
| D-ALL-01 | Physical and empirical claims require independent derivation/evidence | accepted |

## 10. Versioning and implementation gate

This file is a **draft mathematical contract**, not an implementation approval. It is the common reference for the next formalization pass.

Before coding Ω and memory modules, freeze remaining implementation choices that affect behavior (especially discrete-time differentiation/integration, memory positivity policy, and profile selection). Implement each profile as an explicitly named strategy with tests. Do not write one ambiguous omega2() function that hides which memory equation it uses.

No physical claim is promoted to validated status by inclusion in this document.
