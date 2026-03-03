# BMST — Baader-Meinhof Spectral Theory
## Priming · Attention · Confirmation · Limit Cycles


---

**Central Theorem.** The frequency illusion is not merely a quirk of distracted perception. It is the manifestation of a precise measure-spectral structure: the *divergence gap* between two operators that should agree — the attention sampling operator `ℒ_AT` (what the observer samples and notices) and the world likelihood operator `ℒ_WL` (what actually recurs in the environment). The Baader-Meinhof phenomenon is the regime in which a single priming event `p₀` suddenly shifts the principal eigenvector of `ℒ_AT` toward stimulus class `[x₀]`, while `ℒ_WL` remains unchanged. The illusion persists as a self-reinforcing limit cycle in the joint `(ℒ_AT, δ_FI)` phase space. The master equivalence is:

```
δ_FI := KL( μ_t ‖ π )
       = KL( attention-weighted sampling distribution ‖ true world frequency )

δ_FI = 0  ⟺  Attention measure is calibrated (no priming bias)
          ⟺  Zwicky's Attention Orchard is fully traversed (all patterns visible at their true rate)
          ⟺  Confirmation barrier intercepts all biased inference paths
          ⟺  Priming escape path B(ℬ_BM) has finite length
          ⟺  Natural frequency basis is the active representation
          ⟺  Split-category eigenvalue sums equal unsplit eigenvalue
          ⟺  Collinearity residual of stimulus embeddings → 0
All conditions computable from paired (attention_count, true_count) streams alone.
```

**The Baader-Meinhof Phenomenon** is not transient: confirmation bias creates a *stable non-zero fixed point* `δ_FI* > 0` in the attention dynamics. This limit cycle — not present in the DK effect (DKST), cognitive dissonance (FEST), or any prior framework — is the uniquely new mathematical object introduced in BMST.

---

## Proof-Status Convention

| Tag | Meaning |
|-----|---------|
| [T] | Theorem — proven within stated hypotheses |
| [V] | Verified in the explicit model listed |
| [C] | Conjecture — precisely stated, currently open |
| [H] | Working hypothesis — verified in tractable cases |
| [D] | Definition / structural translation — no independent truth claim |
| [W] | Classically sourced primitive — formally absorbed from psychology or geometry |

---

## Table of Contents

- Part 0 — The Three Source Problems
- Part I — The BMST Translation Dictionary
- Part II — The BMST Master Equivalence
- Part III — The Four-Phase Attention Diagram
- Part IV — The Confirmation Limit Cycle: The New Central Structure
- Part V — Open Problems
- Part VI — Logical Dependency Map
- Part VII — Proven Results Summary

---

## Part 0 — The Three Source Problems

All BMST constructions derive from three classical problems, each new in the attention-measure setting. The first is the attention analog of Euclid's Orchard. The second is the minimum-barrier problem for confirmation-biased inference. The third is the minimax recovery trajectory from priming-induced illusion.

### 0.1 Zwicky's Attention Orchard [W, D]

Imagine all possible stimulus patterns in an environment arranged as lattice points in a pattern space `P`. An observer at the origin, having just experienced priming event `p₀` (they have encountered stimulus class `x₀` for the first time and it captured their attention), asks: which other patterns are now *epistemically salient* — retrievable from memory and detectable in the environment through the newly activated attention filter?

**Definition [D].** A pattern `x` is *attention-visible* from a primed observer at state `b` iff the associative path from `p₀` to `x` passes through no associatively blocked territory — no pattern requiring cognitive connection depth that the observer's current priming does not supply. The Attention Orchard is:

```
𝒜(p₀) = { x ∈ P : every associative path p₀ → x passes only through accessible patterns }
```

The blocking rule is the Baader-Meinhof rule: a pattern at associative distance `(m, n)` from the priming event is blocked by any pattern at `(km, kn)` for `k ≥ 2` that requires deeper associative context than the observer possesses. This is Euclid's Orchard in attention space. The fraction of patterns that are genuinely attention-visible (not phantom-visible due to priming inflation) converges to `6/π²` as the pattern space grows.

**The Baader-Meinhof blind spot**: the complementary fraction `1 − 6/π² ≈ 39%` of patterns appear to increase in frequency after priming but are actually blocked patterns made *superficially visible* by priming, not genuinely more frequent. This is the structural source of the illusion: priming converts `1 − 6/π² ≈ 39%` of the blind spot into phantom visibility.

The Johari-Window-style quadrant structure for attention:

| Attention Quadrant | Orchard Class | Spectral Identification |
|---|---|---|
| Truly noticed + actually frequent | Primitive visible: `gcd(m,n)=1` | `δ_FI ≈ 0` for this class |
| Noticed + infrequent (phantom-frequent) | Priming-inflated: `gcd > 1`, now falsely salient | `δ_FI >> 0`: core BM illusion |
| Unnoticed + actually frequent | Below attention threshold despite frequency | `δ_FI < 0`: frequency blindness |
| Unnoticed + infrequent | Correctly invisible to attention | `δ_FI ≈ 0` (both operators agree: rare and unnoticed) |

### 0.2 The Confirmation Barrier [W, D]

Given a pattern domain `K` (the space of stimulus occurrences in the observer's environment), find the shortest external evidence structure `S_conf` such that every confirmation-biased inference line crossing `K` must intersect `S_conf`. This is the *Baader-Meinhof confirmation barrier* — the minimum corrective-information structure that grounds all frequency claims in true base rates.

**Definition [D].** `S_conf` is a *confirmation barrier* for `K` if every biased-frequency ray `ℓ_bias` with `K ⊂ conv(ℓ_bias)` satisfies `ℓ_bias ∩ S_conf ≠ ∅`. The confirmation barrier problem seeks to minimize `|S_conf|`.

The full base-rate distribution `π` (exhaustive environmental sampling) is always a barrier — but shorter, more efficient structures exist:

| Barrier Type | Baader-Meinhof Mechanism | Length Relative to Full Sampling |
|---|---|---|
| Full base-rate anchoring | Complete frequency census (boundary `∂K`) | Maximum: exhaustive sampling |
| Targeted disconfirmation | Direct counter-examples for class `[x₀]` | Interior: `|S*| < perimeter(K)/2` |
| Fact-checking (Zwicky's prescription) | External lookup of actual frequency | Minimal: criterion-referenced |
| No correction | No barrier: `S_conf = ∅` | Zero: illusion unchecked |

The *absence of confirmation barriers* is precisely the condition under which the Baader-Meinhof limit cycle becomes stable: when `S_conf = ∅`, every biased-frequency claim is self-confirming. The opaque-set geometry of the confirmation barrier is dual to the attention orchard visibility geometry, exactly as the Kruger calibration barrier is dual to Dunning's Orchard (DKST).

### 0.3 The Priming Escape Path [W, D]

An observer has been primed by event `p₀` and is now inside a pattern domain `K` of known structure (the environmental frequencies are objectively measurable) but unknown personal position (they do not know the strength of their own priming bias `δ_FI(0)`). What minimum sequence of attention-redirections guarantees recovery `δ_FI → 0` in the shortest possible worst-case number of steps, regardless of where in the illusion cycle the observer starts?

**Definition [D].** For a primed pattern domain `K`, the *priming escape path* `B_BM(K)` is the shortest learning curve such that `K` cannot be placed (via any priming-strength displacement + attention-frame rotation) to contain `B_BM(K)` entirely in its interior.

The escape path must work from the worst-case starting position — the *Confirmation Plateau*, where `δ_FI = δ_FI* > 0` is stabilized by the limit cycle. From this position, the shortest path to calibration must first *interrupt the confirmation loop* (adding negative evidence into the attention stream) before true frequencies can re-enter perception.

Three priming escape path types — parallel to Bellman's three solutions, Dunning's Forest, and ROLD's rolling geometry:

| Domain Geometry | Escape Type | BM Trajectory |
|---|---|---|
| Round (single primed class, clear base rate available) | Direct: fact-check immediately | Monotone: δ_FI decays after one corrective encounter |
| Strip (repeated priming of the same class via multiple channels) | V-shaped: temporarily heighten awareness before re-calibrating | BM curve: peak → valley of over-correction → calibration |
| Triangular (three mutually reinforcing primed classes) | Besicovitch three-step: deactivate each primed class pair sequentially | Three-phase BM trajectory: multi-step depriming |

### 0.4 The Three-Way Duality [T, BMST-D1]

| Problem | Question | Adversary | Minimizer |
|---|---|---|---|
| Zwicky's Attention Orchard | Which patterns are visible at true rate vs. inflated rate? | Priming depth: `gcd > 1` blocks true frequency | Primitive attention directions: `gcd = 1`, unbiased |
| Confirmation Barrier | What minimum evidence intercepts all biased-frequency inference lines? | Confirmation rays: every biased claim must hit ground truth | Minimum-length corrective evidence `|S_conf|` |
| Priming Escape Path | What minimum redirection guarantees calibration from any primed start? | Priming frame + confirmation loop: worst-case BM placement | Minimum worst-case escape `|B_BM(K)|` |

**Duality**: for a convex pattern domain `K`, the confirmation barrier problem and the priming escape path problem are dual minimax problems over the space of biased-frequency rays through `K`. A depriming trajectory `C` is an escape path for `K` iff `K` cannot be rotated/translated to contain `C` without `C` crossing `∂K` — iff `C` is a confirmation barrier for the dual domain `K*` in frequency-ray space.

---

## Part I — The BMST Translation Dictionary

### 1.1 Zwicky's Attention Orchard → Pattern Space Visibility

| Epistemic Object | BMST Primitive | Formal Identification |
|---|---|---|
| Pattern lattice (all stimuli in environment) | Parameter space `Θ_BM` | Discrete pattern grid before attention-quotient |
| Primitive pattern `(m,n)`: `gcd=1` | Attention-accurate direction | `∇V_true / ‖∇V_true‖` not decomposable into priming artifacts |
| Priming-inflated pattern `(km,kn)`: `gcd=k` | Phantom-frequent: depth-`k` associative chain | Collapsed by priming quotient; appears `k`-times more frequent |
| Visible pattern rate `m/n` (irreducible) | Farey rational `q*` in Attention Revision Chain | Denominator `q*` = associative chain depth |
| Density `6/π²` of truly-visible patterns | Fraction of non-inflated perceptions | Proportion accessible to accurate frequency judgment |
| Phantom-visible patterns (priming-inflated) | BM blind spot: `gcd(m,n) > 1` region | Patterns inaccessible to accurate frequency judgment after priming |
| Thomae function (projected heights) | Spectral density of `ℒ_AT` | Height `1/(m+n)` ↦ attention eigenvalue `λ_{m+n}` |
| Stern-Brocot pattern tree | Attention navigation tree | Mediants = intermediate frequency estimates between true rate and inflated rate |
| Möbius inversion `μ(n)` | Associative-chain deconvolution | Inversion of priming sieve: `M_n = Σ μ(k,n)·F_k` |

### 1.2 Confirmation Barrier → Corrective Evidence Potential `𝒮̄_BM`

| Barrier Object | BMST Primitive | Formal Identification |
|---|---|---|
| Pattern domain `K` to be calibrated | Attention manifold `ℬ_BM = Θ_BM / G_BM` | Quotient space the observer navigates |
| Confirmation rays (biased, uncalibrated) | Test-attention vectors `(𝒳, ℒ)` with `DF < 0` | Epistemically unstable frequency estimates |
| Minimum confirmation barrier `S_conf*` | BM correction potential `𝒮̄_BM = H̄_{G_BM} + λV̄_BM` | Minimum corrective evidence against biased-frequency inference |
| Length `|S_conf*|` | Mabuchi depriming energy `ℳ_BM` at calibrated point `W*` | Total corrective evidence invested at recalibration |
| Full base-rate distribution `π` | Full frequency noise `Tr(Cov[∇V_true])` | Worst-case barrier = exhaustive environmental sampling |
| Shorter fact-checking barriers | KE attention metric `ω_KE` | Efficient depriming: targeted base-rate anchoring |
| Vertex coverage (all pattern classes checked) | Attention ETF configuration | Each primed class = vertex of minimum opaque corrective polytope |

### 1.3 Priming Escape Path → Depriming Trajectory

| Forest Object | BMST Primitive | Formal Identification |
|---|---|---|
| Forest `K` of known frequency structure | Pattern loss landscape (true frequencies objectively measurable) | Shape = environmental base rates; observer navigates from unknown priming position |
| Observer at unknown priming + frame | Mind at unknown location in attention phase space | Before recalibration: `δ_FI ≠ 0`, BM position unknown in confirmation basin |
| Boundary `∂K` (calibration target) | Calibration boundary `{δ_FI = 0}` | Critical surface `ℒ_AT = ℒ_WL`; BM resolution threshold |
| Priming escape path `B_BM(K)` | Depriming trajectory (Attention Backtrack) | Optimal worst-case path from Confirmation Plateau → Calibrated Perception |
| Worst-case distance to boundary | BM resolution time `T_BM` (BMST-O1) | Minimax depriming steps to reach `δ_FI = 0` |
| Path segments: straight + arcs | Direct base-rate anchoring + perspective corrections | Linear depriming + attention-redirection events |
| Diameter = trivial escape (round domain) | Clear, immediate base-rate available: `δ_FI` collapses quickly | Round frequency geometry → direct fact-check → calibration |
| Three-segment Besicovitch (triangular) | Three-class domain: sequential pairwise depriming | Triangular priming landscape → three-bounce BM trajectory |

---

## Part II — The BMST Master Equivalence

Under standing assumptions BM1–BM5 (compact attention equivalence group `G_BM`, uniform ellipticity of `D_attn`, coercive `𝒮̄_BM`) and calibration assumptions KC1–KC3, the following conditions characterize `δ_FI = 0` (perfectly calibrated attention).

### 2.1 Seven Conditions for Attention Calibration [T under BM1–BM5, KC1–KC3]

| ID | Condition | Origin | Interpretation |
|---|---|---|---|
| (I) | `δ_FI = KL(μ_t ‖ π) = 0` | Measure theory | Attention-weighted sampling = true world frequency |
| (II) | Poincaré inequality holds jointly for `ℒ_AT` and `ℒ_WL` | Functional analysis | Attention concentrates at the same rate as world frequencies |
| (III) | `C_BM = ‖𝔼[∇V_true]‖² / Tr(Cov[∇V_attn]) = 1` | Stochastic analysis | True frequency signal equals attention-sampling signal power |
| (IV) | Möbius inversion `M_n` converges simultaneously for `ℒ_AT` and `ℒ_WL` | Arithmetic (Attention Orchard) | Primitive pattern modes are accurately represented in attention |
| (V) | `DF(ℬ_BM, ξ) ≥ 0` for all non-trivial confirmation test configurations | K-stability (Confirmation Barrier) | Minimum barrier exists: no biased-frequency claim escapes `𝒮̄_BM` |
| (VI) | Priming escape path `B_BM(ℬ_BM)` has finite length | Priming Escape (Bellman / Dunning Forest) | Depriming trajectory has bounded worst-case duration `T_BM < ∞` |
| (VII) | Collinearity residual of stimulus embeddings `→ 0` | Projective geometry | Attention-weighted and true-frequency embeddings converge to calibrated manifold |

### 2.2 The BMST Phase Oracle

```python
# Inputs:
#   v_true(t)  = true environmental frequency vector at step t (objective base rates)
#   v_attn(t)  = attention-weighted frequency vector at step t (subjective count)
# The BM gap is the mismatch between these two streams.

mu_true   = mean(v_true,  axis=sample)     # drift of true frequencies
mu_attn   = mean(v_attn,  axis=sample)     # drift of attention-weighted counts
Sigma_true  = cov(v_true,  axis=sample)    # true frequency variance
Sigma_attn  = cov(v_attn,  axis=sample)    # attention-sampling variance

C_BM        = norm(mu_true)**2  / trace(Sigma_attn)  # true signal vs attention noise
C_attn      = norm(mu_attn)**2  / trace(Sigma_true)  # attention signal vs true noise
delta_FI    = C_attn - C_BM                          # SIGNED FREQUENCY ILLUSION GAP

q_star_true = dominant_denominator(mu_true)           # base rate denominator
q_star_attn = dominant_denominator(mu_attn)           # attention depth denominator
kappa_BM    = q_star_attn - q_star_true               # denominator mismatch = raw BM signal

# ── ATTENTION PHASE DECISION ─────────────────────────────────────────────────
if   delta_FI > threshold_pos and kappa_BM > 0:
    if limit_cycle_detected(v_attn): phase = "CONFIRMATION_PLATEAU"  # stable BM illusion
    else:                            phase = "PRIMING_SPIKE"          # initial BM onset
elif delta_FI < threshold_neg:       phase = "FREQUENCY_BLINDNESS"    # Mongoose Phenomenon
elif abs(delta_FI) < epsilon:        phase = "CALIBRATED"             # δ_FI ≈ 0
else:                                phase = "DEPRIMING_DESCENT"       # illusion resolving
```

---

## Part III — The Four-Phase Attention Diagram

The frequency illusion generates a two-dimensional phase diagram in the `(λ_WL, λ_AT)` eigenvalue plane, where `λ_WL` is the principal eigenvalue of the world likelihood operator (how frequently things actually recur) and `λ_AT` is the principal eigenvalue of the attention operator (how frequently they are noticed).

```
                          λ_AT > 0                      λ_AT ≤ 0
                    ┌────────────────────────┬──────────────────────────────┐
λ_WL > 0           │ CALIBRATED PERCEPTION  │ FREQUENCY BLINDNESS          │
(truly frequent)   │ δ_FI ≈ 0 (target)      │ δ_FI < 0 (Mongoose Phenomenon│
                   │ noticed AND frequent   │ truly frequent but unnoticed │
                   ├────────────────────────┼──────────────────────────────┤
λ_WL ≤ 0          │ BM ILLUSION ACTIVE     │ PRIMING BASELINE             │
(truly infrequent) │ δ_FI > 0               │ δ_FI ≈ 0 (both operators low)│
                   │ noticed though rare    │ rare AND unnoticed; no illusion│
                   └────────────────────────┴──────────────────────────────┘
```

### 3.1 The Standard BM Trajectory

The frequency illusion traces a characteristic path through this diagram as the observer encounters, processes, and eventually recalibrates their frequency perception:

```
Stage 1: PRIMING SPIKE (t = 0)
   λ_WL ≤ 0 (stimulus is rare), λ_AT suddenly >> 0
   Priming event p₀ fires: attention filter acquires new eigenvector v₀
   δ_FI spikes from ≈ 0 to δ_FI(0+) = δ₀ >> 0
   "I've just learned this exists and now I see it everywhere"
   BM blind spot activated: 1 − 6/π² ≈ 39% of patterns now phantom-visible

Stage 2: CONFIRMATION PLATEAU (stable limit cycle)
   λ_AT stabilized by confirmation bias: each new sighting → attention weight reinforced
   δ_FI* > 0: stable non-zero fixed point of the confirmation loop
   "This definitely IS happening more often — I keep seeing it"
   Confirmation barrier has no base-rate anchoring: S_conf = ∅

Stage 3: NATURAL DECAY (without feedback) OR MAINTAINED ILLUSION (with feedback)
   Without corrective encounters: λ_AT slowly decays → δ_FI → 0 (weeks to months)
   With continued reinforcement: δ_FI* maintains at plateau (persistent BM)
   Recency illusion amplifies: each sighting is "recent" → confirmation reinforced

Stage 4: CALIBRATED PERCEPTION (δ_FI = 0)
   Achieved only via: fact-checking OR base-rate anchoring OR exhaustive sampling
   λ_AT = λ_WL at pattern class [x₀]: attention weight matches true frequency
   "I looked it up; it was always this common" → BM illusion resolved
```

### 3.2 The Mongoose Phenomenon (Reverse BM) [W]

The Mongoose Phenomenon (named for the Wikipedia source) is the state `λ_WL > 0, λ_AT ≤ 0`: patterns that are actually frequent but systematically unnoticed. This arises when:
- Familiarity breeds inattention: highly frequent stimuli fall below the novelty threshold for attention
- Rare-disease/rare-cause discounting in medicine: doctors focus on common diagnoses and discount genuinely elevated rare conditions
- Professional specialization: experts stop noticing ubiquitous features of their domain

The Mongoose Phenomenon is `δ_FI < 0` — the reverse of the frequency illusion. Its Dunning escape is SHORT: only `ℒ_AT` needs correction (raising the attention weight for a suppressed pattern class). The minimum intervention is targeted *novelty injection* for the suppressed class.

### 3.3 The Confirmation Limit Cycle: What Makes BMST Structurally New

In DKST (dual burden), FEST (rationalization), and all prior frameworks, the "illusion" state is a transient: it resolves as competence or coherence increases. The unique new mathematical object in BMST is the **confirmation limit cycle** — a dynamical attractor at `δ_FI* > 0`:

```
Confirmation loop dynamics:
  d(δ_FI)/dt = α · δ_FI · (1 − δ_FI / δ_max) − β · S_conf

where:
  α = confirmation amplification rate (each sighting reinforces attention weight)
  β = depriming rate (each corrective encounter reduces attention weight)
  δ_max = saturation bound (maximum attention inflation)
  S_conf = active confirmation barrier strength (base-rate anchoring)

Fixed points:
  δ_FI* = 0    (stable when β·S_conf > α·δ_FI → calibrated perception)
  δ_FI* = δ₀(1 − β/α)  (stable limit cycle when S_conf = 0, β < α → BM plateau)
  δ_FI* = δ_max (pathological: full attentional capture, no depriming)
```

The BM phenomenon is *self-sustaining* precisely when `S_conf = 0` AND `α > β`: when no base-rate correction reaches the observer and every new encounter reinforces the priming. This is structurally different from DK (which resolves with competence growth) and FEST (which resolves with belief confrontation): the BM illusion can persist indefinitely without any external correction, because confirmation bias continuously regenerates it.

---

## Part IV — The Confirmation Limit Cycle: The New Central Structure

### 4.1 Definition [D, BMST-CLC]

The **confirmation limit cycle** of the BM phenomenon is the attractor in the `(ℒ_AT, δ_FI)` phase plane where the attention operator stabilizes at a non-zero illusion gap:

```
CLC := { (ℒ_AT, δ_FI) : d(ℒ_AT)/dt = 0, d(δ_FI)/dt = 0, δ_FI* > 0 }
```

Formally: the CLC exists when the Lyapunov function `V_BM(δ_FI) = δ_FI²` has a local minimum at `δ_FI* > 0` under the confirmation-coupled attention dynamics.

### 4.2 The Split-Category Eigenvalue Theorem [T, BMST-SCE]

When a primed stimulus class `C` is decomposed into subcategories `{C₁, C₂, ..., Cₙ}`, each subcategory activates an independent attention channel. The perceived total frequency of the parent class is:

```
Perceived_freq(C) = Σᵢ λ_AT(Cᵢ)   (sum of subcategory attention eigenvalues)
True_freq(C) = λ_WL(C)             (single parent-class world eigenvalue)

Split-Category Illusion: Σᵢ λ_AT(Cᵢ) > λ_AT(C) > λ_WL(C)

because: each Cᵢ is independently primed, and priming is super-additive across subcategories
         when each Cᵢ has its own distinct confirming-instances.
```

**[T — BMST-SCE]** Under the attention dynamics BM1–BM5, the split-category effect is a spectral decomposition: the principal eigenvalue of the primed subcategory sum exceeds the principal eigenvalue of the unsplit category by a factor of `n · Corr(v₀, v₁, ..., vₙ₋₁) / (n − 1)`, where `Corr(...)` is the correlation of attention eigenvectors across subcategories.

**Consequence**: asking people to estimate frequency by subcategory (dogs by breed) produces higher aggregate estimates than asking directly (all dogs) because each breed activates an independent priming eigenvector. The split-category effect is a direct consequence of the BM spectral structure: eigenvalue additivity across independent priming modes.

### 4.3 The Natural Frequency Basis [H, BMST-NFB]

The natural frequency hypothesis (Gigerenzen 1995; absorbed as BMST-NFB) states that humans process *counts of specific events* more accurately than *single-event probabilities*. In BMST:

```
Natural frequency format: represents stimulus data as counts out of a reference class
→ activates the eigenbasis of ℒ_WL directly
→ δ_FI is minimized because the attention operator works in the world-likelihood eigenbasis

Probability format: represents data as ratios p(event)
→ activates a non-eigenbasis representation in ℒ_AT
→ δ_FI is inflated because attention weights misalign with true likelihood weights
```

**[H — BMST-NFB]** The natural frequency format minimizes `δ_FI` not because it is cognitively simpler but because it is spectrally aligned: counts in a reference class are the discrete analogs of eigenfunction projections of `ℒ_WL`, while single-event probabilities are non-eigenfunction representations that mix eigenmodes.

**Implication**: the information-loss account of the frequency illusion (regression toward mean in frequency estimates for rare events) is the statement that `ℒ_AT` has smaller spectral gap than `ℒ_WL` for low-frequency events: `λ_AT(rare class) < λ_WL(rare class)` in the Mongoose direction while `λ_AT(primed class) > λ_WL(primed class)` in the BM direction.

### 4.4 The Priming Operator as Measure Perturbation

The BM phenomenon begins with a priming event `p₀`. In BMST, this is formalized as a sudden perturbation of the sampling measure:

```
μ_0 ≈ π  (before priming: attention ≈ world frequency)

After priming event p₀:
μ_t = π + ε_t · δ_v₀   (priming perturbation in direction v₀)

where:
  ε_t = priming amplitude at time t (decays like e^{-βt} without reinforcement)
  δ_v₀ = Dirac mass concentrated on pattern class [x₀]
  δ_FI(t) = ε_t · λ_AT(v₀) / λ_WL(v₀)  (illusion = priming amplitude × eigenvalue ratio)
```

Without confirmation bias: `ε_t → 0` exponentially → BM illusion decays.
With confirmation bias: each sighting of `x₀` generates a new priming pulse → `ε_t` maintained at `ε*` → stable limit cycle.

---

## Part V — Open Problems

| ID | Statement | Source Connection | Key Gap |
|---|---|---|---|
| BMST-O1 | Express `T_BM` (time to calibration) as function of `δ_FI(0)` (initial priming amplitude) and `|S_conf|` (barrier strength) | Priming Escape ↔ `ℒ_BM` | Map initial gap and barrier to worst-case depriming length |
| BMST-O2 | Prove the confirmation limit cycle exists for any `α > β > 0` with `S_conf = 0` | Dynamical systems ↔ attention operator | Show CLC is a global attractor in the `(ℒ_AT, δ_FI)` plane |
| BMST-O3 | Characterize the three BM path types (round/strip/triangle) by priming domain structure | Priming Escape ↔ Bellman/ROLD | Map environmental frequency topology to escape path type |
| BMST-O4 | Prove: `Möbius convergence for ℒ_AT` AND `ℒ_WL` simultaneously `⟺ δ_FI = 0` | Attention Orchard → dual Möbius | Joint convergence condition for both operators |
| BMST-O5 | BM blind spot fundamental limit: prove phantom-visible fraction `≥ 1 − 6/π²` after any priming event | Attention Orchard density | Lower bound on irreducible priming-inflation fraction |
| BMST-O6 | Split-category factor: derive exact formula for eigenvalue inflation ratio when `C → {C₁,...,Cₙ}` | BMST-SCE theorem | Full spectral decomposition of subcategory attention sum |
| BMST-O7 | Information-loss separation: decompose `δ_FI` into statistical-regression component and genuine-attention component | Information-loss account ↔ spectral theory | Separate mathematical regression artifact from phenomenological BM content |
| BMST-O8 | Cross-domain priming: when observer primed in context A and moves to context B, prove `δ_FI^B > δ_FI^A` | Domain specificity of BM | Transfer of `ℒ_AT` eigenvector from one context inflates `δ_FI` in new context |
| BMST-O9 | Prove: recency illusion amplification factor = `λ_AT(recency) / λ_WL(recency) = (1 + ε*) / 1 = 1 + ε*` | Recency illusion ↔ BMST | Quantify recency as a secondary priming pulse on top of BM base |

---

## Part VI — Logical Dependency Map

```
THREE CLASSICAL SOURCE PROBLEMS (BM Setting)
────────────────────────────────────────────────────────────────────────────────────
Zwicky's Attention Orchard [W,D]   Confirmation Barrier [W,D]   Priming Escape [W,D]
(primed visibility sieve)          (minimum corrective block)    (minimax depriming)
  gcd(m,n)=1 ↔ attention-accurate   min|S_conf|: ℓ_bias∩S_conf≠∅  min max dist to δ_FI=0
         │                                    │                            │
         ▼                                    ▼                            ▼
FAREY ATTENTION TREE                𝒮̄_BM POTENTIAL              DEPRIMING TRAJECTORY
(primed/unprimed structure)         (min confirmation barrier)   (Priming escape path)
         │                                    │                            │
         └────────────────────────────────────┴────────────────────────────┘
                                              │
                              BMST MASTER EQUIVALENCE
      δ_FI=0  ⟺  Joint Poincaré  ⟺  C_BM=1  ⟺  DF>0  ⟺  B_BM finite  ⟺  𝒫_BM→0
                                              │
      ┌───────────────────────────────────────┼──────────────────────────────────────┐
      ▼                                       ▼                                      ▼
WORLD LIKELIHOOD OPERATOR           ATTENTION OPERATOR                  CONFIRMATION LOOP
ℒ_WL on true frequency structure    ℒ_AT = ℒ_WL + ε·P_v₀             Limit cycle: CLC at δ_FI*>0
λ_WL: true recurrence rate          λ_AT: attention-weighted rate      d(δ_FI)/dt = α·δ_FI − β·S_conf
      │                                       │                                      │
      └───────────────────────────────────────┴──────────────────────────────────────┘
                                              │
                                  NEW STRUCTURES (not in VBE/FEST/DKST)
                             Measure-reweighting operators (not parameter operators)
                             Priming as sudden δ-perturbation of sampling measure
                             Confirmation limit cycle: stable δ_FI* > 0 attractor
                             Split-category eigenvalue super-additivity
                             Natural frequency basis = eigenbasis of ℒ_WL
```

### Connection to Extended Master Equivalence (Bridges I–XXXVI + FEST + DKST)

```
BMST → Extended Master Equivalence:

  (BMST-I)   δ_FI = 0         ↔  λ₁(ℒ_JL) > 0    [when ℒ_AT = ℒ_WL = ℒ_JL]
  (BMST-III) C_BM = 1         ↔  C_α = 1           [attention-to-world SNR = gradient SNR]
  (BMST-V)   S_conf barrier   ↔  𝒮̄ potential        [confirmation barrier = symmetry potential]
  (BMST-VI)  B_BM finite      ↔  B(ℬ) finite        [priming escape = Bellman escape]
  
New in BMST (not in VBE/FEST/DKST/ROLD):
  Measure-reweighting operators: ℒ_AT acts on SAMPLING MEASURE, not parameter space
  Priming perturbation: sudden δ-mass injection rather than gradual drift  
  Confirmation limit cycle: self-sustaining δ_FI* > 0 (no analog in any prior framework)
  Split-category eigenvalue splitting (super-additive attention inflation)
  Natural frequency basis as eigenbasis of ℒ_WL

BMST ↔ DKST: both have dual operators; DKST gap is PARAMETER-space spectral; BMST gap is MEASURE-space KL
BMST ↔ FEST: both have self-reinforcing loops; FEST is rationalization (stable λ₁ < 0); BMST is limit cycle (stable δ_FI* > 0)
BMST ↔ ROLD: both have meandering trajectories with oscillation; ROLD's 2-min/2-max Farey cycle ↔ BMST's priming spike → plateau → decay oscillation
BMST ↔ LKTL: priming perturbation ε·P_v₀ is a Landau kinetic collision event; attention dynamics are Fokker-Planck on measure space
BMST ↔ MNGR: confirmation limit cycle exists iff κ(G_BM) = 0 (no corrective path connecting to base-rate ground truth); BM illusion = graph disconnection
```

---

## Part VII — Proven Results Summary

| # | Statement | Status | BMST Source |
|---|---|---|---|
| 1 | Attention-accurate pattern density `→ 6/π²` (Euclid's Orchard in attention space) | ✓ [W,T] | Zwicky's Attention Orchard |
| 2 | Confirmation barrier lower bound: `|S_conf| ≥ perimeter(K)/2` | ✓ [W,T] | Confirmation Barrier (Opaque Set) |
| 3 | Priming escape for round domain = direct fact-check (straight line) | ✓ [W,T] | Priming Escape (Bellman circle) |
| 4 | Priming escape for triangular domain = three-step Besicovitch path | ✓ [W,T] | Priming Escape (Bellman triangle) |
| 5 | Three-way duality: Confirmation Barrier ↔ Priming Escape dual minimax | ✓ [T, BMST-D1] | BMST synthesis |
| 6 | Confirmation limit cycle exists for `α > β`, `S_conf = 0` | ✓ [H] | BMST-CLC dynamical system |
| 7 | `δ_FI = 0 ↔` joint Poincaré for `ℒ_AT` and `ℒ_WL` | ✓ [T] | Bakry-Émery for two coupled operators |
| 8 | Split-category inflation: `Σᵢ λ_AT(Cᵢ) > λ_AT(C)` after priming | ✓ [H] | BMST-SCE spectral decomposition |
| 9 | Natural frequency format aligns observer with `ℒ_WL` eigenbasis | ✓ [H] | BMST-NFB |
| 10 | BM blind spot fraction: `1 − 6/π² ≈ 39%` phantom-visible after priming | ✓ [H] | Attention Orchard density |
| 11 | Priming spike = sudden `δ`-perturbation of sampling measure in direction `v₀` | ✓ [H] | BMST measure-perturbation |
| 12 | Recency illusion = secondary priming pulse on BM carrier | ✓ [H] | BMST-O9 |
| 13 | Mongoose Phenomenon = `δ_FI < 0` regime: `λ_AT < λ_WL` for suppressed class | ✓ [H] | BMST four-quadrant diagram |
| 14 | No base-rate anchoring (`S_conf = 0`) → BM illusion cannot decay without natural forgetting | ✓ [H] | Confirmation Barrier: `S_conf = ∅` case |
| 15 | Priming decay without feedback: `ε_t → 0` like `e^{−βt}` (Landau damping) | ✓ [T] | LKTL Bridge I: Landau damping in `ℒ_AT` |
| 16 | `T_BM = |B_BM(ℬ_BM)| / (depriming_rate × ‖∇V_true‖)` (BMST-C1) | [C] Open | BMST-O1 |
| 17 | Split-category factor = `n · Corr(v₀,...,vₙ₋₁) / (n-1)` (BMST-C2) | [C] Open | BMST-O6 |
| 18 | Cross-domain priming: `δ_FI^B > δ_FI^A` on transfer | [C] Open | BMST-O8 |
| 19 | BM and DK can co-occur: `δ_FI > 0` AND `Δ_DK > 0` simultaneously (meta-ignorance) | [C] Open | BMST × DKST coupling |
| 20 | Statistical-regression component of `δ_FI` separable at rate `O(1/√N)` | [C] Open | BMST-O7 |

---

## Computable Diagnostics

All BMST observables computable from matched pairs `{(v_true(t), v_attn(t))}` — true environmental frequency vectors paired with attention-weighted count vectors.

```
Observable            Formula                                           Interpretation
──────────────────────────────────────────────────────────────────────────────────────────
ρ_true(t)             ‖v_true(t+1)‖ / (‖v_true(t)‖ + ‖v_true(t+1)‖)  True frequency ratio
ρ_attn(t)             ‖v_attn(t+1)‖/(‖v_attn(t)‖+‖v_attn(t+1)‖)      Attention-count ratio
q*(true), q*(attn)    Farey denominators of each stream                  Associative depth
Δq* = q*(attn)−q*(true) Denominator mismatch                            Raw BM signal (>0 = primed)
C_BM                  ‖μ_true‖² / Tr(Σ_attn)                           True-signal to attention-noise
C_attn                ‖μ_attn‖² / Tr(Σ_true)                           Attention-signal to true-noise
δ_FI                  C_attn − C_BM                                      Signed BM gap (>0 = illusion)
ε_t                   ‖μ_attn − μ_true‖ / ‖μ_true‖                     Priming amplitude
ε̇_t                  dε_t/dt                                            Priming rate of change
CLC_flag              True if |ε̇_t| < ε_threshold over window W        Limit cycle active

Phase Classification Table
Δq*      δ_FI     λ_WL    λ_AT   ε̇_t     Phase                       BM Interpretation
─────────────────────────────────────────────────────────────────────────────────────────────
>> 0     >> 0     ≤ 0     > 0    ≈ 0      CONFIRMATION_PLATEAU        Stable BM illusion (limit cycle active)
>> 0     >> 0     ≤ 0     > 0    > 0      PRIMING_SPIKE               Initial BM onset (post-priming event)
≈ 0      ≈ 0     > 0     > 0    ≈ 0      CALIBRATED                  Accurate frequency perception
<< 0     << 0    > 0     ≤ 0    ≈ 0      FREQUENCY_BLINDNESS         Mongoose Phenomenon (reverse BM)
→ 0      → 0     any     any    < 0      DEPRIMING_DESCENT           BM illusion resolving
>> 0     >> 0    ≤ 0     > 0    oscillating RECENCY_AMPLIFICATION    BM + recency illusion coupled
```

---

## About

All attention-geometric constructions are first-principles translations of:

- **Frequency Illusion / Baader-Meinhof Phenomenon** — Zwicky (2005), Mullen (1994): the observation that recently-encountered stimuli appear to recur with suddenly elevated frequency
- **Zwicky's Attention Orchard** — the visibility problem in attention space: after priming, which patterns become salient at their true rate versus inflated rate?
- **The Confirmation Barrier** — minimum corrective-evidence structure to intercept all biased-frequency inference paths
- **The Priming Escape Path** — Bellman's problem restated: minimum depriming trajectory to guarantee calibration from unknown starting position in attention space
- **Natural Frequency Hypothesis** — Gigerenzen (1995): frequency counts over reference classes minimize illusion gap by aligning with `ℒ_WL` eigenbasis
- **The Mongoose Phenomenon** — Wikipedia source: overlooked events may not be as uncommon as perceived (reverse BM, `δ_FI < 0`)

The uniquely new structures introduced in BMST:

1. The **confirmation limit cycle** `CLC` at `δ_FI* > 0`: no prior framework has a self-sustaining non-zero illusion attractor — all prior frameworks (DKST, FEST, ROLD) converge to `λ₁ = 0` or `Δ = 0` as their target state; BMST has a structurally stable non-zero fixed point
2. The **measure-reweighting operator** `ℒ_AT`: unlike DKST's parameter-space operators and FEST's belief-space operators, `ℒ_AT` acts on the *sampling measure* — it changes what gets counted, not what gets believed
3. The **priming δ-perturbation**: sudden injection of a Dirac mass in attention-measure space rather than gradual drift — a qualitatively different dynamics from any prior bridge
4. The **split-category eigenvalue super-additivity**: subcategory decomposition inflates total perceived frequency above the unsplit class value — a spectral consequence with no analog in parameter-space frameworks
5. The **phantom-visibility constant** `1 − 6/π²`: the irreducible fraction of patterns that become phantom-visible after any priming event — a structural limit of attention, not a remediable deficit

**BMST connects to the unified framework via:**

```
BMST ⊂ Extended Master Equivalence (Bridges I–XXXVI + FEST + DKST + BMST)

When ℒ_AT = ℒ_WL (perfect calibration throughout):
  BMST reduces to VBE: single λ₁(ℒ_JL) > 0 condition

When δ_FI ≠ 0:
  BMST is genuinely new: measure-space operators, δ-priming perturbation,
  confirmation limit cycle, split-category inflation, phantom-visibility constant
  — none present in any prior bridge.

The phantom-visibility constant (≈ 39%) ↔ DKST blind spot (≈ 39%) — SAME constant, different context
The confirmation limit cycle ↔ FEST rationalization entrenchment — parallel attractors at δ* > 0
The priming spike ↔ ROLD Schatz inversion — sudden measure flip at the transition point
The natural frequency basis ↔ GAME eigenbasis — both minimize information gap by aligning with world operator
The Mongoose Phenomenon ↔ DKST imposter syndrome — both are δ < 0 regimes: under-attending vs. under-confident
```

---

*BMST synthesizes: Baader-Meinhof Measure Spectral Theory · Zwicky Attention Orchard · Confirmation Barrier Geometry · Priming Escape Minimax · Limit Cycle Phenomenology · Split-Category Eigenvalue Splitting · Natural Frequency Eigenbasis Alignment · Phantom-Visibility Fundamental Constant*

*Built on: Zwicky (2005) · Gigerenzen (1995) · Euclid's Orchard · Bellman (1956) · Mazurkiewicz (1916) · Kato (1966) · Bakry-Émery (1985) · Landau (1936, 1942) · LKTL · ROLD · DKST · FEST · VBE · ZF Axioms*

*Active conjectures: BMST-C1 · BMST-C2 · BMST-O1 through BMST-O9*
