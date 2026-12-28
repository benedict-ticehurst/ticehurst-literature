---
title: 'Glass Transition of Supported Polymer Films: Which Ingredients Raise Tg Above Bulk?'
description: 'A pre-registered coarse-grained molecular dynamics study of a Kremer-Grest bead-spring polymer, testing which ingredients can raise the glass transition of a supported film above that of the matched bulk, including substrate roughness, adsorption strength, chain length, chemical bonding, annealing, and grafted brushes.'
pubDate: 2026-11-30
---

**Benedict Ticehurst**
*Yr 4, Machine Learning and AI, University of Southampton*

## Abstract

This report documents a molecular dynamics study of the glass transition temperature Tg of thin films of a Kremer–Grest bead–spring polymer, free-standing and supported on smooth walls and on an atomically rough, frozen FCC(100) crystal. The study ran in 50 numbered phases, one of them skipped, and about 3700 LAMMPS runs.

The guiding question was which ingredients, in one simple model, can raise a supported film's Tg above that of the matched bulk polymer, as experiments report for strongly attractive substrates. Free surfaces lower Tg through a mobile layer that reaches about 5σ by the α-relaxation; a free-standing 5σ film is 0.11ε below bulk by potential energy. A rough, adsorbing crystal creates a genuinely slow bound layer, with a relaxation time more than 18 times bulk. Its influence reaches 4–5σ into the film, carried by string-like cooperative motion, and it recovers about two thirds of the free-surface depression. But no film of 5σ or thicker was resolved above bulk for any ingredient tested: adsorption strength over a ninefold range, chain length up to N=1000, strongly binding sites, permanent and reversible single bonds, immobilised polymer layers, annealing, and grafted brushes up to 100 beads long.

Films thinner than about 4σ on crystals more attractive than the polymer itself do exceed bulk Tg by energy, by +0.04 to +0.06 at 2.7σ (+0.02 to +0.07 across fit methods). This is mainly a composition effect. The bound layer becomes most of the film, about half the rise is the polymer–substrate energy term itself, and by motion the polymer above the bound layer is at or below bulk. A layer-by-layer model shows that the layers interact: a free surface within a few bead layers weakens the bound layer, so the excess grows with slower cooling as the layer recovers. Mapped onto real polymers, the effect needs films a few nanometres thick. Films 16–64σ thick, comparable to those in which experiments report Tg above bulk, sit at bulk within 0.002 at both cooling rates tested, because each interface's effect is confined to a few monolayers. At simulation rates, therefore, the model does not account for those experiments.

Annealed growth of the bound layer is lost on reheating by a single thermally activated desorption process (activation energy ≈5ε), and only long-lived bonds retain it. Tethered chains raise the film's own Tg only when frozen in place, and still not above bulk. Smooth walls of the same adsorption energy reach as far into the film as the rough crystal, but give no above-bulk thin film: the composition effect needs a rough surface that holds the bound layer in place.

The report gives the model, protocols and analysis methods in enough detail to reproduce the work. It sets out the results as an argument in four steps, followed by a discussion against the literature, an uncertainty budget, and the methodological lessons, several of which come from apparent effects that did not survive a second observable or more samples.

## Contents

1. Introduction
   1. Background
   2. Question and Approach
   3. Conventions
   4. Report Structure
2. Model and Protocols
   1. Polymer Model
   2. Melt Preparation
   3. Films
   4. Substrates
   5. Cooling Protocol
   6. Annealing and Heating
   7. Isothermal Runs
   8. Numerical Settings
3. Analysis Methods
   1. Hinge Fit
   2. Tg Observables
   3. Layer Definitions
   4. Layer-Transfer Model
   5. Dynamics
   6. String Analysis
   7. Adsorption Observables
   8. Continuity Guard
   9. Statistics
   10. Uncertainty Budget
   11. Pre-Registration
4. The Free Surface
   1. Bulk Reference
   2. Free-Film Tg
   3. Mobile Surface Layer
   4. Surface Reach
   5. Cooling Rate
5. The Substrate
   1. Smooth Walls
   2. Rough Crystal
   3. Bound-Layer Shift
   4. Substrate Reach
   5. Whole-Film Tg
   6. Dynamic and Energy Tg
6. Modifying the Bound Layer
   1. Annealing
   2. Desorption
   3. Strong Sites
   4. Grafts and Reversible Bonds
   5. Chain Length
   6. Immobile Layers
   7. Tethered Brushes
7. Films Above Bulk
   1. Films Below 4σ
   2. Energy Decomposition
   3. Cooling Rate
   4. Layer Interaction
   5. Surface Roughness
   6. Experimental Thickness
8. Discussion
   1. Working Picture
   2. Ingredients Compared
   3. Relation to Experiments
   4. Comparison with ZDS
   5. Limitations
9. Method Lessons
   1. References and Samples
   2. Observables
   3. Layers and Fits
   4. Films and Grading
10. Conclusions
    1. Main Findings
    2. Further Work
11. References

## 1. Introduction

### 1.1 Background

**Free surfaces.** The glass transition of a polymer confined to a film tens of nanometres thick departs from that of the bulk. Keddie, Jones and Cory found that the Tg of supported polystyrene films falls by tens of kelvin as they are thinned below a few tens of nanometres, following roughly a relation of the form Tg(h) = Tg∞[1 − (h0/h)δ] [1]. Free-standing films lose much more, over 50 K at a few tens of nanometres [2]. Fluorescence measurements on multilayer films showed that the perturbation from a free surface reaches several tens of nanometres into a film [3]. The accepted explanation is a layer of enhanced mobility at the free surface, whose influence extends into the film; how far, and how it depends on temperature, is still debated [4].

**Substrates and adsorption.** The substrate's role is less settled. Fryer *et al.* varied the interfacial energy of a substrate continuously and found that the Tg of 18–80 nm polystyrene and PMMA films rises with it. Films on low-energy surfaces were below bulk and films on high-energy surfaces above bulk, with the shift growing as the films got thinner [5]. Napolitano and Wübbenhorst linked the deviations from bulk to the slow, irreversible adsorption of chains during annealing. In their picture the confinement effect is a metastable state whose lifetime is set by the ratio of the annealing time to the adsorption time [6]. Monnier, Napolitano and Cangialosi later observed the desorption of an adsorbed melt directly, by fast-scanning calorimetry, as an endothermic overshoot that grows with annealing time [7]. On the theory side, Long and Sotta argued that the Tg shift of a supported film is controlled by the adsorption energy per monomer and saturates for strong adsorption [8].

**Simulations.** Coarse-grained simulations reproduce the free-surface depression and the faster dynamics of confined films [9–12]. Lang and Simmons related the interfacial dynamic length scale in free-standing films to cooperative motion [13]. Hanakata, Douglas and Starr found that the interfacial mobility length scales with the length L of string-like cooperative displacements, for supported films with substrates of varied strength and rigidity [14]. Zhang, Douglas and Starr (ZDS) studied films on attractive substrates in detail. They found that a strongly attractive substrate forms a bound layer that adds a slow relaxation process and "cloaks" the substrate from the rest of the film [15]. They also found that a thermodynamic Tg, from film height or energy, falls with thinning at all substrate attractions, while a dynamic Tg from the whole-film relaxation rises once the substrate is attractive enough [16].

**Tethered chains.** End-tethered chains offer another way to modify the interface. Next to tethered polystyrene on silica, the local Tg of a polystyrene matrix rises by 45–50 K. The increase is largest at intermediate grafting densities, near the mushroom-to-brush transition, and is nearly independent of graft length [17, 18]. The film-average Tg of polystyrene on polystyrene brushes varies non-monotonically with grafting density [19].

**Open questions.** Experiments show Tg above bulk for strongly interacting substrates at thicknesses of tens of nanometres, a dependence on annealing, and large local increases next to tethered chains. Simulations agree that attractive substrates slow nearby segments, but not on whether this can lift a whole film above bulk, or by what mechanism. The study reported here tests candidate mechanisms one at a time, within one model and one protocol.

### 1.2 Question and Approach

This study asks a narrower, operational question: *in one simple, well-characterised polymer model, which candidate ingredients raise the Tg of a supported film above that of the matched bulk, and by how much?*

The approach was to start from the simplest system that shows a confinement effect, a free-standing film, and add one ingredient at a time. Each ingredient was tested with enough independent samples to resolve differences of about 0.01ε, or 2% of Tg.

The first ingredients came from the experimental picture. After free films had set the baseline, the study added a substrate (first smooth, then atomically rough), varied how strongly it attracts the polymer, and annealed the films to grow the adsorbed layer. When those did not lift the film above bulk, it turned to the features a real adsorbed layer might have that a simple Lennard-Jones contact lacks: longer, entangled chains; a few strongly binding sites; permanent and reversible chemical bonds to the surface; and a layer of polymer that is simply immobile.

Later phases tested cooling rate, films thinner than 4σ, and end-tethered brushes. The last phases turned the resulting explanations into quantitative tests (Phase 48), checked whether the substrate's roughness matters (Phase 49), and measured films as thick as those in the experiments (Phase 50). The order was not planned in advance: each phase was designed in response to what the previous ones had found, and the results sections follow that thread.

Two features of the approach shaped the results as much as the physics did. The first is **pre-registration**. From Phase 11 on, each phase's predictions and numerical pass criteria were written into the project README before any of its production data existed. The phase was then graded against them, and failed predictions are reported as failures. Analyses devised after seeing the data are labelled post hoc.

The second is the use of **second observables and replication**. Several early "effects" turned out to be artefacts of a single observable or of too few samples. As a result, the study moved from film thickness to potential energy as its primary Tg observable, added a dynamic Tg taken from the α-relaxation, and replicated any isolated result on fresh films before building on it. The lessons from these episodes are collected in Section 9.

### 1.3 Conventions

All quantities are in Lennard-Jones (LJ) units: lengths in σ, energies and temperatures in ε (with kB = 1), and times in τ = σ√(m/ε). At the standard cooling rate q = 10⁻³τ⁻¹, bulk Tg is about 0.43 by energy and 0.46 by volume. A shift ΔTg can be converted to an order-of-magnitude polystyrene equivalent by the ratio of glass temperatures, roughly 800 K per unit. This is an illustration only: simulated cooling is about 10¹⁰ times faster than experiment, and, as Phase 43 shows, film shifts themselves depend on rate.

"Phase n" refers to the project's numbered stages, each with its own folder of inputs, data, analysis script, log and figure. Intervals are 95% unless stated, and a difference is called "resolved" when its 95% interval excludes zero.

Films are labelled by build size (h3, h4, h6, h10, h20). The text quotes their measured thicknesses at T = 0.44: about 2.7, 3.4 (or 3.8), 5, 8 and 17σ respectively. Phase 50 added h40 and h80, and quotes all its films by their glass thickness at T = 0.2, which is slightly smaller (2.6, 16, 32 and 64σ for h3, h20, h40 and h80).

### 1.4 Report Structure

Section 2 describes the model and every simulation protocol. Section 3 explains how Tg and the other observables are extracted, how layers and cooperative motion are measured, and how the statistics, uncertainties and pre-registration were handled.

The results are told as an argument in four steps, each section answering one question and handing the next one on:

1. What is the baseline? A matched bulk reference, and the free surface's deficit (Section 4).
2. What does a substrate add? A slow bound layer, its reach, and why films stay below bulk (Section 5).
3. Can the bound layer be made to matter? Annealing, bonds, long chains, immobile layers and brushes (Section 6).
4. When does a film exceed bulk? Very thin films on sticky crystals, and what that rise consists of (Section 7).

Each section opens with its question and a short answer, and phases are cited where they supply the evidence. Section 8 draws the results together and compares them with experiment and with ZDS. Section 9 sets out the methodological lessons, and Section 10 concludes.

## 2. Model and Protocols

This section describes the polymer model, how melts and films were prepared, the substrates and their variants, and the thermal protocols. Table 1 collects the default parameters, and Figure 1 shows the main systems.

![Model systems: glasses at T = 0.2 on a 5σ film, a 2.7σ film, a free-standing film, and a dewetted film](./thin-film-glass-transition/fig01.png)

> **Figure 1.** Model systems: glasses at T = 0.2, with polymer beads in red and the frozen FCC(100) crystal in blue. (a) A 5σ film on the standard crystal (εps = 0.78). (b) A 2.7σ film on εps = 1.3, whose energy Tg lies above bulk. (c) A free-standing 5σ film. (d) The same 2.7σ amount on εps = 0.5, which dewets; such films are detected and excluded (Section 3.8). Rendered with OVITO Basic 3.17.2 [20].

### 2.1 Polymer Model

The polymer is the Kremer–Grest (KG) bead–spring model [21]. Non-bonded beads interact through a Lennard-Jones potential with ε = σ = m = 1,

ULJ(r) = 4ε[(σ/r)¹² − (σ/r)⁶].

During melt equilibration this potential is cut at 2^(1/6)σ, which makes it purely repulsive (the WCA form) and lets the chains relax quickly. For all work on the glass it is cut at 2.5σ and shifted to zero at the cutoff. The attraction this restores is what holds a film together and keeps a free surface stable.

Bonded neighbours along a chain are joined by FENE springs, UFENE = −½KR0²ln[1 − (r/R0)²], with K = 30ε/σ² and R0 = 1.5σ, and also keep their LJ interaction.

Unless stated otherwise, chains have N = 50 beads. Other lengths were used for particular questions: N = 10–100 for the bulk chain-length study; N = 200 in Phase 19; N = 1000 in Phases 37–39. The entanglement length of the model is Ne ≈ 65–85, so most films here are unentangled, and N = 1000 chains are 12–15 entanglement lengths long.

### 2.2 Melt Preparation

Bulk melts (Phase 1) were grown as random walks at density ρ = 0.85. Overlapping beads were first pushed apart with a capped integrator under a Langevin thermostat at T = 1. The melt was then equilibrated with WCA interactions at T = 1 under a Langevin thermostat with friction Γ = 0.5τ⁻¹, following the Kremer–Grest protocol [21].

A melt counted as equilibrated when its mean-square internal distance ⟨R²(n)⟩/n (MSID) had reached its plateau and did not drift, between the two halves of the run, by more than its error (Figure 2). All lengths up to N = 100 met this criterion; N = 100 needed a second run of 4×10⁶ steps, over which the mid-chain MSID moved from 1.70 to 1.72, within error.

![Mean-square internal distances of equilibrated bulk melts, N = 10-100](./thin-film-glass-transition/fig02.png)

> **Figure 2.** Phase 1: mean-square internal distances of the equilibrated bulk melts, N = 10–100. Every later melt was validated against this criterion.

The early bulk references used different velocity seeds applied to a single melt. Phase 29 checked whether this biased the reference or understated its scatter. It built 16 independent N = 50 melts with the same protocol and found neither (Section 4.1).

Chains of N = 1000 (Phases 37–38) relax far too slowly for plain MD, so they were equilibrated for 40,000τ by MD combined with double-bridging bond swaps [22]. Two systems were prepared: four independent melts of 64×1000 beads, and films of 18×1000 beads in a 60×60σ² box. The swap move needs care. In the smoke test, molecule IDs assigned per chain corrupted the topology, producing rings and duplicated bonds. IDs were therefore assigned by mirrored position along each chain, so that every swap preserves linear chains, and the topology was verified in every saved snapshot.

### 2.3 Films

Films are periodic in x and y with a 30×30σ² cross-section. The box-size checks in Phases 32, 38 and 41 used 60×60σ². A film is built as a slab of random-walk chains between two repulsive (WCA) walls at the bulk density. It is pushed off and then equilibrated as a melt at T = 1 for 5000τ; the Phase 47 brushes were given twice as long. The amount of polymer defines the film. For example, h6 is 92 chains of N = 50, or 4600 beads, about 5σ thick in the glass.

For a free-standing film both walls are removed and the z boundary becomes shrink-wrapped. For a supported film the lower wall is replaced by the substrate and the upper wall is removed.

Thickness is measured as h = √(12·var(z)) over all polymer beads, which equals the slab width for a uniform slab. It is quoted at T = 0.44 unless stated.

### 2.4 Substrates

**Smooth wall.** Phases 6–7 used a structureless 9–3 wall at the bottom of the box, with wall strength εw = 0.5, 1.0 and 2.0. Phase 49 returned to this wall at εw = 2.0, 3.70 and 6.36, calibrated to match the adsorption energy of the crystals with εps = 0.78, 1.3 and 2.0. Because the wall has no lateral structure, beads slide freely along it. As Section 5 shows, this turned out to matter more than its strength.

**Rough crystal.** From Phase 8 on, the substrate is three frozen layers of an FCC(100) crystal with lattice constant a = 1.875σ, at z = 0, −0.94 and −1.88σ. Each layer has 16×16 cells, giving 1536 atoms in a 30σ box. The surface net is square with a nearest-neighbour distance of a/√2 = 1.33σ, so beads settle into four-fold hollow sites and cannot slide easily. The crystal atoms carry zero velocity and are excluded from the neighbour list among themselves. They interact with polymer beads through an LJ potential with strength εps, σps = 1 and cutoff 2.5σ.

To compare the crystal fairly with the smooth walls, εps was calibrated so that the adsorption energy per unit area matches. εps = 0.235 and 0.78 reproduce the walls with εw = 0.5 and 2.0 to within 1%. The value εps = 0.78 became the reference, or "standard", crystal. Later phases also used εps = 0.5, 1.0, 1.3 and 2.0, so εps spans 0.235–2.0, a factor of about 9. Since the polymer's own attraction is ε = 1, crystals with εps ≥ 1.3 are "stickier than the polymer".

**Crystal variants.** Several phases modified the standard crystal to give the adsorbed layer properties that a plain LJ contact lacks.

*Strong sites* (Phases 20–21): one top-layer atom in eight (64 of 512) is given εsite = 3 or 6, while the rest stay at εps = 0.78.

*Permanent grafting* (Phase 22): 256 or 64 top-layer sites can each form one permanent bond to a polymer bead within 1.3σ. A bead that is already grafted cannot form a second graft. Grafting was run in two ways: in the "fast" version, grafting saturates during the melt relax; in the "activated" version, a candidate bond is accepted with an Arrhenius probability (activation energy 2). These films were cooled with or without a 4000τ anneal at T = 0.52. Films reached up to about 2.8 grafts per chain.

*Reversible single bonds* (Phase 42): 256 sites are used, and each site and each bead can hold at most one bond. Bonds form with probability pon within a capture radius and break with probability poff; both probabilities are independent of temperature. The arms differ in the ratio K = pon/poff (1 or 5) and in the bond lifetime (1600, 5400 or 21,600τ).

*Immobilised polymer layers* (Phases 23 and 25–27), made in two ways: in a *converted* layer, every bead below a height d (0, 1.35, 2.5 or 4σ) is frozen after the T = 1 relax; in an *added* layer, thicker films are built and exactly their lowest 2650 beads (Phase 25) or 4200 beads (Phase 26) are frozen, leaving the mass of a 5σ or a 3.8σ mobile film on top. In both cases the frozen beads keep their liquid structure and interact as ordinary polymer.

*End-tethered brushes* (Phase 47) are chains of Ng = 10, 20, 50 or 100 beads grafted at a constant total mass of σg·Ng = 2 beads/σ². This corresponds to grafting densities σg = 0.2, 0.1, 0.04 and 0.02 chains/σ². The first bead of each chain is fixed 0.7σ above a randomly chosen hollow site. The brush is equilibrated with WCA at T = 1 for 2×10⁶ steps under the h6 film (92 chains of N = 50). It is then cooled either *mobile*, or *frozen* in its T = 1 melt structure. Brush beads interact like film beads, with ε = 1 toward the polymer and εps = 0.78 toward the crystal.

### 2.5 Cooling Protocol

After being placed on its substrate (or released, for a free film), each film is relaxed for 500τ at T = 1 with full LJ attraction; Phase 3b used 250τ. It is then cooled linearly from T = 1.0 to 0.2 at rate q under a Nosé–Hoover thermostat with damping 0.5τ, at fixed lateral area. The default rate is q = 10⁻³τ⁻¹, and the rate studies used 10⁻² to 10⁻⁴. Observables are averaged over temperature windows of ΔT = 0.01, giving 80 windows per cooling.

The bulk reference deserves particular care. A film cooled at fixed area can contract only along z. A bulk melt cooled isotropically can contract in all three directions, and it turns out to have a volume Tg 0.025 lower. Phase 3 came close to reporting thick films above bulk because of this mismatch. Bulk references were therefore cooled at the *same fixed lateral area* as the films, with a Nosé–Hoover barostat (P = 0, damping 5τ) acting only along z. The one exception is the bulk chain-length study of Phase 2, which predates this and used isotropic NPT at P = 0.

### 2.6 Annealing and Heating

An *anneal* interrupts the cooling at a temperature Ta (0.60 or 0.52) and holds the film there for 1000–10⁴τ before cooling resumes. Experiments measure an annealed sample by reheating and recooling it, so a *reheat cycle* was used to do the same here: the glass is reheated from 0.2 to Tr (0.65 or 0.80) and recooled at the same rate q with no hold.

To follow the annealed layer as it disappears, Phase 45 heated annealed and reference glasses continuously from 0.2 to 1.2 at q = 10⁻², 3×10⁻³, 10⁻³ and 3×10⁻⁴, recording the density of beads in the first layer throughout.

### 2.7 Isothermal Runs

For the α-relaxation, films are cooled to the target temperature, aged, and then run at constant T for 500–1500τ (longer for the slowest layers), with bead positions saved on a logarithmic time grid. Two time origins, separated by the run length, test for aging. The layer touching the crystal is still aging below T ≈ 0.50, so its relaxation times there are lower bounds. First-layer residence times (Phase 45) were measured at T = 0.7–1.2 over windows of 1000τ.

### 2.8 Numerical Settings

Through Phase 42, all runs used a time step dt = 0.005τ and a neighbour skin of 0.3σ. Before Phase 43, three changes were tested together: a time step of 0.01τ, a neighbour skin of 0.5σ, and sampling every 50 steps. Together they made the simulations about 1.8× faster. The larger time step changes energy Tg by −0.002 in both bulk and films, and the film-bulk difference by only −0.0002. However, it raises absolute potential energy and volume by 0.1–0.4%. Data taken at different time steps are therefore never compared directly. The τα runs kept dt = 0.005.

LAMMPS ran on CPUs with OpenMP on a 16-core workstation (under WSL2), with one film per core. A double-precision KOKKOS–CUDA build was also tested. With one film per core already, several films sharing the GPU only took turns on it, so it gave no gain in throughput and was not adopted.

**Table 1.** Default simulation parameters (LJ units).

| Quantity | Value |
|---|---|
| Bead mass, ε, σ | 1 |
| LJ cutoff (glass work / equilibration) | 2.5σ, shifted / 2^(1/6)σ |
| FENE K, R0 | 30ε/σ², 1.5σ |
| Chain length N | 50 (10–1000 in specific phases) |
| Lateral box | 30×30σ² (60×60σ² in size checks) |
| Crystal | FCC(100), a = 1.875σ, 3 frozen layers, 1536 atoms |
| Polymer–crystal εps | 0.78 (0.235–2.0 scanned) |
| Melt equilibration | WCA, T = 1, Langevin Γ = 0.5, 5000τ (films) |
| Relax before cooling | 500τ at T = 1, full LJ |
| Cooling | T = 1.0→0.2, q = 10⁻³τ⁻¹, Nosé–Hoover 0.5τ |
| Bulk barostat | Pzz = 0, damping 5τ, fixed lateral area |
| Time step | 0.005τ (Phases 1–42), 0.01τ (43–50, except τα) |
| Seeds per condition | 6 (Phases 3–20), 12–48 (21 on), 6–8 (32–64σ) |

## 3. Analysis Methods

Almost every result in this report is a difference between two glass transition temperatures. This section covers how a Tg is extracted from a cooling curve; which observables it was extracted from, and why the choice changed during the study; how films were divided into layers; how dynamics, cooperative (string-like) motion and adsorption were measured; how broken films were excluded; and the statistics, uncertainty budget and pre-registration procedure.

### 3.1 Hinge Fit

The basic estimator is a continuous two-line (hinge) fit to an observable y(T) recorded on cooling, y(T) = c0 + c1(T − Tb) + c2·max(T − Tb, 0), fitted by least squares over T ≤ 0.8. The break point Tb, which is taken as Tg, is scanned from 0.25 to 0.75 in steps of 0.001. The upper limit of 0.8 keeps the melt branch close to linear: at higher temperatures the liquid branch curves and biases Tb.

A hinge is a crude model of a transition that is in reality curved over about 0.1 in T, and the absolute Tg it returns depends on the fit window. For bulk, Tg moves by about 0.025 across reasonable choices. From Phase 28 on, every data set was therefore fitted with five recipes: hinge fits over T ≤ 0.7, 0.8 and 0.9; and two intersections of straight lines, one with glass window 0.22–0.36 and melt window 0.58–0.78, the other with 0.22–0.32 and 0.65–0.85. A film-bulk shift counts as resolved only if all five recipes agree on its sign. Relative shifts between two films are much less sensitive to the recipe than absolute ones, because both films carry the same systematic error.

### 3.2 Tg Observables

For the first 26 phases, Tg was taken from the hinge in film thickness h(T), or in the box length Lz for bulk, the simulation analogue of ellipsometry. This dilatometric Tg has two weaknesses in thin films: its scatter from one film to the next is 0.05–0.09, and Phase 27 showed that it is sensitive to the shape of the film surface.

From Phase 27 on, the primary observable was the mean potential energy (PE) per bead. Its hinge scatters by only 0.005–0.016 per film, three to six times less than thickness. In bulk the energy Tg lies 0.032 below the volume Tg (0.431 against 0.463 in Phase 27), so shifts are only ever compared within one observable.

Energy has a further advantage: it can be split into parts to separate what the interfaces contribute. Three versions were used. The *total PE* per polymer bead includes half of the polymer–substrate pair energy Eps. The *polymer-internal energy* Uint = PE − Eps/2 removes that term. For brushes the equivalent is Uf = PEf − Efb/2 − Efs/2, which removes both the film–brush and the film–substrate terms. Finally, the *polymer–polymer pair energy* Epp (for brushes, Eff) keeps only the interactions among polymer beads. As later sections show, whether a film is "above bulk" can depend on which of these is used.

Besides fitting each film separately, the seed-averaged curve of a set can be fitted once, with a bootstrap over seeds for its interval. These pooled fits are used where single-film curves are too noisy, which is mostly for sub-regions of a film.

### 3.3 Layer Definitions

The first attempt at a local Tg (Phases 10–12) divided the film into eight slabs holding equal numbers of beads and fitted each slab's thickness as if it were a film. It produced an apparent local Tg 0.13 to 0.15 above bulk at the substrate, which turned out to be an artefact. Next to a layered interface, slab thickness tracks how the beads pack, not their volume (Section 5.3).

Phase 13 replaced it with per-bead probes in 0.5σ bins: the Voronoi volume of each bead, and the Debye–Waller factor (DWF) ⟨u²⟩, the mean-square displacement over 1τ. The DWF's kink lies about 0.045 above the dilatometric Tg everywhere in the film, so it is used for differences only. A later re-analysis of the weak-substrate case fixed the bins to the substrate instead of to the film's half-density surface; the choice of reference surface turned out to matter (Section 5.3).

From Phase 33 on, layers were defined by counting beads from an interface, not by fixed heights: S1 is the 1 bead/σ² (900 beads) closest to the crystal, and S2 is the next such layer; Lk and Fk are the k-th σ-equivalent below a free surface. Unlike fixed slabs, these layers keep a constant share of the beads as the film contracts on cooling. Fixed slabs gain and lose beads with temperature and produce staircase artefacts (Phase 28). Beads are assigned to layers afresh in each frame. Beads labelled once, at one temperature, and followed through the cooling are atypical: they relax back toward the average, and this mimics a transition (Phase 33).

### 3.4 Layer-Transfer Model

Total potential energy is additive: a film's energy curve is exactly the bead-weighted sum of the curves of its layers. Phase 48 used this to test whether the energy Tg of a thin film follows from its composition alone. Layers are defined by bead count from the 1σ slab files, with slabs split fractionally and PE taken as uniform within a slab: B1 and B2 are the lowest 900 and the next 900 beads (1 bead/σ² each); T1 and T2 are the top 900 and the next 900.

The layer curves are measured in 5σ films at the same εps and cooling rate. The interior is represented by the bulk melts. A synthetic film of N beads is filled bottom-up with B1 and B2, then top-down with T1 and T2, and the remainder with interior. It is then fitted with the same pooled hinge as the measured film. If the layers are transferable between thicknesses, the synthetic and measured Tg agree. Because both are fitted the same way, the non-additivity of a single hinge (Section 6.6) is built into the test. The intervals come from bootstrapping the reference films, the bulk melts and the target films independently.

### 3.5 Dynamics

Relaxation is measured with the in-plane self-intermediate scattering function, Fs(q,t) = ⟨cos(**q**·[**r**∥(t) − **r**∥(0)])⟩, with q = 7.1σ⁻¹, taken near the first peak of the structure factor. It is computed per layer, with each bead assigned to the layer it starts in. The α-relaxation time τα is the time at which Fs falls to 1/e.

From Phase 35 on, each layer is also given a *dynamic Tg*: the temperature at which its τα reaches 100τ, interpolated in ln(τα) over the temperature grid. Crossings outside the grid are reported as bounds, and any extrapolation beyond it is labelled post hoc.

In Phase 24, a layer's τα was also mapped onto a Vogel–Fulcher–Tammann fit to the interior. This turns a ratio of relaxation times into an equivalent local temperature shift, ΔT(ζ), at distance ζ from the interface.

Exchange between the first layer and the rest of the film is measured by the fraction of first-layer beads still in the layer after a time window (Phases 16, 39 and 45). In Phase 45, a residence time obtained from the decay of this fraction was fitted to an Arrhenius law.

### 3.6 String Analysis

Strings follow the definition used by Hanakata, Douglas and Starr [14]. Over a lag t, the 6.5% of beads in a region with the largest displacements are the mobile beads. Two mobile beads i and j belong to the same string if min(|ri(t) − rj(0)|, |rj(t) − ri(0)|) < 0.43σ, that is, if one has moved into the place the other left. The string length is the weight-averaged cluster size, L(t) = Σn²P(n)/ΣnP(n). L* is its maximum over t ≥ 1τ, and t* is where that maximum occurs. In the string model of glassy relaxation the activation free energy grows in proportion to L*, so ln(τα) should be linear in L*/T. Mobile beads must be selected within narrow height bands (Phase 48); selecting them across a whole region picks out its most mobile part, the free surface.

### 3.7 Adsorption Observables

The basic adsorption quantity is the first-layer density n1, the number of beads per σ² in the first adsorbed layer above the crystal. Several quantities derive from it: the *annealed excess* (annealed minus reference n1 at the same temperature); the *kept fraction* (the excess left after a reheat cycle, as a fraction of the excess before it); and the *desorption temperature* Td (Phase 45, where the excess falls to zero on heating). A Kissinger analysis [23] of ln(q/Td²) against 1/Td gives an apparent activation energy for desorption. In Phases 22 and 42, bond and graft counts play the same role as n1.

### 3.8 Continuity Guard

Thin films on weakly adsorbing substrates can dewet, breaking into droplets on the crystal. The thickness-from-variance h(T) still produces a "Tg" for such a broken film, so every glass configuration is tested. Its projected bead density is histogrammed on a lateral grid of cells about 5σ across. If any cell holds less than a quarter of the mean count, the film counts as dewetted. Dewetted films are excluded from the Tg analysis and reported separately.

### 3.9 Statistics

Independent samples are films cooled with different velocity seeds and, from Phase 21 on, built separately. From Phase 29 on, bulk references use independent melts. Sample sizes grew as the effects of interest shrank: 6 seeds per condition in Phases 3–20; 12–48 from Phase 21 on, including 30 for the 5σ substrate comparisons and 48 in Phases 25–27; 8 and 6 for the 32 and 64σ films of Phase 50, whose cost grows with thickness.

Intervals for differences of means are 95% Welch t intervals. Paired t intervals are used where two arms share seeds, or, in Phase 47, the same T = 1 melt. Bootstrap percentile intervals (1000 resamples) are used for pooled-curve fits. Three other tests appear: Fisher's exact test for dewetting counts, a one-way ANOVA for melt-to-melt variance, and a χ² test for the joint test of the additive model (Phase 26).

After the false alarm described in Section 6.3, Phase 21 fixed a rule that every later phase used: a film counts as above bulk only if the lower bound of its 95% interval exceeds zero *and* all five fit recipes agree on the sign.

### 3.10 Uncertainty Budget

Table 2 collects every source of uncertainty that affects the Tg shifts in this report, with its size, what it applies to, and how it was handled. Three points matter most for reading the results.

*Relative and absolute shifts differ in trustworthiness.* A difference between two films measured with the same observable and fit (for example, two substrates at the same thickness) carries only its statistical interval, typically ±0.005–0.010 by energy. A shift of a film from bulk also carries the choice of fit recipe. For large shifts that choice changes the size, though not the sign: the free 5σ film is −0.093 to −0.216 below bulk depending on the recipe, and the 2.7σ film on εps = 1.3 is +0.021 to +0.068 above it (Phase 40). Headline numbers in this report use the baseline hinge, and their recipe range is given where it matters.

*Observables give different absolute shifts.* Energy and volume Tg differ by 0.032 in bulk, and the same substrate layer is +0.02 to +0.07 above bulk depending on the local probe (Phase 13). Only comparisons within one observable are quantitative.

*Multiplicity.* 217 predictions in 39 phases were graded with no correction for multiple comparisons. At the 95% level, a handful of passes and failures are expected by chance alone. Conclusions in this report rest on results that were replicated, or that hold across several phases.

**Table 2.** Uncertainty budget for Tg shifts (LJ units).

| Source | Size | Applies to; how handled |
|---|---|---|
| Statistics, energy Tg | ±0.004–0.010 (95%, 12–30 films) | every comparison; Welch or paired intervals |
| Statistics, thickness Tg | ±0.015–0.025 | Phases 3–26; superseded by energy |
| Fit recipe, absolute shift | sign stable; size up to ×2 for large shifts (free 5σ: −0.09 to −0.22; 2.7σ, εps=1.3: +0.02 to +0.07); ±0.02 near zero | film-bulk only; above-bulk rule requires all five recipes to agree in sign |
| Fit recipe, relative shift | small (same recipe, same systematic) | film vs film; baseline hinge |
| Observable | energy vs volume 0.032 in bulk; local probes differ by up to 0.05 | compare within one observable only |
| Bulk reference | ±0.0009 (energy), ±0.0012 (volume); single vs independent melts ≤0.004 | all film-bulk shifts; independent melts from Phase 29 |
| Time step | dt=0.01 vs 0.005: −0.002 absolute, −0.0002 film-bulk | Phases 43 on; never mixed |
| Box size | ≤0.004 (30 vs 60σ) | all films; but small boxes hide dewetting (Phase 32) |
| Chain length | N=1000 vs 50: films −0.002 to −0.003; bulk +0.005 | all; N=1000 melts not fully validated (Phase 37) |
| Cooling rate | bulk −0.0095 per decade; film-bulk +0.023 (2.7σ, adsorbed) to −0.008 (free) per decade | all; rate fixed at 10⁻³ except in rate studies |
| Censoring and aging | S1 τα are lower bounds below T≈0.5; crossings outside the grid are bounds | dynamic Tg; graded as bounds |
| Layer transfer | ±0.02–0.04 (Phase 48) | composition estimates; not used quantitatively |
| Multiplicity | 217 graded predictions, no correction | grades; rely on replicated results |

### 3.11 Pre-Registration

From Phase 11 on, every phase went through the same sequence: the design; a smoke test of the inputs and the analysis on short runs; predictions with numerical pass criteria, written into the README; launch; analysis by a script whose grading block encodes those criteria; inspection of the figures; and a grade, recorded as it fell, followed by updates to the README, the lab notebook and the summary documents.

Analyses added after the data were in are marked post hoc, both in the logs and in this report. Grades of pre-registered predictions, which exist from Phase 11 on, are shown in square brackets as [passed/graded]. A typical phase had about five graded predictions, and no correction for multiple comparisons was applied, so a single result at the edge of its interval should be read with care.

## 4. The Free Surface

*Question.* Every result in this report is a shift relative to bulk, and most supported films are thin enough for their free surface to matter. Before a substrate can be judged, two things have to be known: what "bulk" means for a film, and how far below it a free surface pulls the film.

*Answer in brief.* The bulk reference must be cooled the way films are cooled, at fixed lateral area; the usual isotropic reference makes thick films look above bulk. Against the matched reference, a free surface lowers Tg through a mobile layer whose influence reaches about 5σ into the film by motion and about 3σ by energy. A free-standing 5σ film is 0.11 below bulk by energy, and the deficit deepens when the film is cooled more slowly. This is the baseline that every substrate in the following sections has to overcome.

### 4.1 Bulk Reference

The first bulk references were ordinary melts cooled isotropically at zero pressure (Phases 1–2). Their volume Tg rises with chain length, from 0.430 at N = 10 through 0.437 and 0.441 to 0.443 at N = 100. A Flory–Fox fit, Tg(N) = Tg∞ − K/N, gives Tg∞ = 0.444 and K = 0.14, so chains of N = 50 are within 0.003 of the long-chain limit. This is close to the Tg ≈ 0.41 that Binder and co-workers report for a similar FENE bead–spring model with N = 10, a different LJ cutoff and slower cooling [24].

The first film comparison (Phase 3) showed that this reference was the wrong one. A film is cooled at fixed lateral area, so it can only contract along z. A bulk melt cooled in the same way, at fixed area with Pzz = 0, has a volume Tg of 0.466 ± 0.004, which is 0.025 higher than the isotropic value. Against the isotropic reference, thick free films seemed to sit 0.01 *above* bulk; against the matched one, every free film is below it. The matched reference was used from then on. With 18 seeds it is 0.4628 ± 0.0019 (Phase 21).

One weakness remained: all those seeds came from a single melt. Phase 29 [3/4] compared them with 16 independent melts. The two references differ by −0.0039 [−0.0086, +0.0007] by volume and −0.0018 [−0.0047, +0.0011] by energy, and there is no detectable variance from melt to melt (ANOVA p = 0.42 and 0.59). The revised reference, 0.4589 ± 0.0012 by volume and 0.4292 ± 0.0009 by energy, moves earlier shifts toward zero by at most 0.004 and changes no conclusion.

### 4.2 Free-Film Tg

With the matched reference, Phase 3 cooled 15 free-standing films from about 5 to 25σ thick (Figure 3). Tg falls with thinning, reaching 0.403 at 5.2σ, 0.063 below bulk by thickness. The data follow the Keddie form with δ = 1.2–1.3 and h0 ≈ 1σ. When Tg∞ is left free in the fit it comes out at 0.464, the fixed-area bulk value, an independent confirmation that the matched reference is the right one.

![Free-standing films: thickness on cooling, and thickness Tg against thickness](./thin-film-glass-transition/fig03.png)

> **Figure 3.** Free-standing films (Phase 3). Left: normalised thickness on cooling at fixed area. Right: thickness Tg against thickness, with Keddie fits (bulk reference 0.466 at fixed area; 6 seeds at h=8 and 12σ).

### 4.3 Mobile Surface Layer

Resolving the dynamics by depth shows why (Phase 4, Figure 4). In a 16.5σ film, the outermost layer relaxes 3 times faster than bulk at T = 0.60 and 40 times faster at 0.47. The fast region also widens on cooling: measured as the depth at which τα reaches half its bulk value, it grows from 1.5 to 4.7σ. By T = 0.47 even the centre of the film relaxes at 0.75 times the bulk τα, which is why a film as thick as 16σ still has a lower Tg.

![Depth-resolved dynamics of a free-standing film](./thin-film-glass-transition/fig04.png)

> **Figure 4.** Depth-resolved dynamics of a free-standing film (Phase 4). Left: Fs by depth at T=0.47. Centre: τα against depth (dashed lines: bulk). Right: width of the mobile layer on cooling, from an exponential fit and from the depth at which τα = τα(bulk)/2.

### 4.4 Surface Reach

Film thickness says how much a whole film is shifted, but not where. Two later observables answered that. The first is potential energy, which proved three to six times more precise than thickness (Section 3.2) and can be fitted layer by layer. Pooled fits over bead-count layers (Phase 33 [2/7], post hoc; confirmed on fresh films in Phase 34 [7/8]) show that layers 1–3σ below any free surface freeze 0.05–0.10 below bulk; the outermost 1σ shows no energy transition at all; and the interior of a thick supported film is at bulk. The profile is the same under the free surface of a free-standing film and of a thick supported one.

The second observable is the α-relaxation itself, which gives each layer a dynamic Tg at τα = 100τ (Phase 35 [4/6], Figure 5c). It shows that the surface reaches deeper by motion than by energy. Relative to the film interior (0.456–0.459), the layers 1–2σ below the surface arrest about 0.066 lower, 2–3σ 0.037 lower, 3–4σ about 0.02 lower and 4–5σ about 0.01 lower. The outermost 1σ never arrests on the simulated time scale: at T = 0.40 its τα is still about 5τ, which is why it has no energy kink. Free and supported 17σ films agree within 0.003 at every depth, so the surface does not "know" what lies beneath the film.

A 5σ free film is therefore surface all the way through. Its centre arrests 0.081 below a thick film's interior, and the film as a whole only below the temperature grid (Phase 36 [4/7, plus 2 by bound]). By energy the whole film is 0.11 below bulk (Phase 28).

![Whole-film and layer-resolved Tg across Phases 28-38](./thin-film-glass-transition/fig05.png)

> **Figure 5.** Whole-film and layer-resolved Tg (Phases 28–38). (a) Film-bulk by thickness (open) and energy (filled) for free and rough-supported films, plus the 5σ film on a frozen layer and N=1000 films (diamonds). (b) Energy Tg by bead-count layer in 17σ films (Phase 34). (c) Dynamic Tg (τα=100τ) by layer in 17 and 5σ films (Phases 35–36); open markers are post hoc extrapolations below the grid.

### 4.5 Cooling Rate

An early three-seed test hinted that the film shift depends on cooling rate, but could not resolve it (Phase 5). With energy and more samples, the answer is clear. Cooled three times more slowly, a free 5σ film moves from −0.104 to −0.112 below bulk (Phase 30 [4/4]). Over a wider range of rates, it moves −0.008 [−0.014, −0.003] further below bulk per decade of slower cooling, while bulk Tg itself falls by 0.0095 per decade (Phase 43, Figure 19). This matches the sign seen in experiments, where the depression of thin supported polystyrene films shrinks at fast cooling [25]. As Section 7 shows, an adsorbed interface responds to rate in the opposite direction.

*What this leaves open.* A supported film has one free surface instead of two. The substrate replaces the second surface's deficit with whatever it does to the polymer next to it. The next section asks what that is.

## 5. The Substrate

*Question.* Experiments report Tg above bulk on strongly attractive substrates. What does a substrate do to the polymer next to it, how far does its influence reach, and is that enough to lift a whole film?

*Answer in brief.* The answer depends on the substrate's structure as much as on its attraction. A smooth wall gives a *fast* interfacial layer, because beads slide along it. An atomically rough crystal gives a genuinely *slow*, bound layer, whose relaxation is slowed over 4–5σ near Tg and is carried into the film by cooperative, string-like motion. This recovers about two thirds of the free-surface deficit. But the surplus is concentrated in one or two bead layers, while the surface deficit reaches 3–5σ. Films of 5σ and thicker therefore stay below bulk by energy, and the strongest adsorption only brings them up to bulk.

### 5.1 Smooth Walls

The first substrate was a structureless 9–3 wall (Phases 6–7). At every strength it roughly halved the free-film depression below 8σ, but no film went above bulk. The layer dynamics show why it helped so little: next to a smooth wall the polymer relaxes *faster* than bulk, because beads can slide along a surface with no lateral structure. At T = 0.47 the weakest wall carries a fast layer 4.8σ wide, as wide as at a free surface. In effect it is a second free surface. Much stronger smooth walls, beyond the range of these phases, do slow their first layer, but partly by ordering it in-plane (Section 7.5).

### 5.2 Rough Crystal

A real substrate is not smooth on the scale of a segment, so the wall was replaced by a frozen FCC(100) crystal, calibrated to the same adsorption energy per area (Phase 8, Figure 6). Roughness changes the interfacial dynamics qualitatively. On the εps = 0.78 crystal the bottom layer is slower than bulk (Figure 7 shows the same contrast on a weaker and a stronger crystal), by factors of 1.8, 4.9 and 10 at T = 0.60, 0.55 and 0.50. At 0.47 its correlation has decayed only to 0.42 after 1500τ, so its τα is more than 18 times bulk. On the weaker crystal (εps = 0.235), the layer is still fast, like the smooth walls.

Yet the slow layer did not show up in the film's Tg, measured by thickness. An apparent +0.013 at h = 6 became −0.021 when a third seed was added. Making the crystal much stickier did not change this either: film Tg levelled off about 0.012 below bulk for adsorption energies from 1.3 to 5.7 per σ² (Phase 9). The free surface on the other side seemed to set a floor that the substrate could not lift. Two questions followed: how strongly is the bound layer itself shifted, and how far into the film does it reach?

![Relaxation time ratio across 17σ films on rough and smooth substrates](./thin-film-glass-transition/fig06.png)

> **Figure 6.** τα(z)/τα(bulk) across 17σ films on rough and smooth substrates of matched adsorption energy, T=0.47–0.60 (Phase 8). The rough εps=0.78 crystal creates a slow layer; the weak crystal and the smooth walls create fast ones. The free-surface side is unchanged.

![Bead displacement over 50τ in 5σ films on weak and strong substrates](./thin-film-glass-transition/fig07.png)

> **Figure 7.** How far beads move in 50τ at T=0.46 in 5σ films (Phase 44 isothermal runs, one seed). Side slices, 6σ thick: red beads have moved at least 0.5σ, yellow beads less; the crystal is blue. (a) On the weak εps=0.5 crystal the bottom layer is nearly as mobile as the film above it (35% of its beads moved, against 51%). (b) On εps=1.3 it barely moves (1%, against 34% above).

### 5.3 Bound-Layer Shift

The first local measurement gave a dramatic answer that turned out to be wrong, and the way it went wrong shaped the rest of the study. Dividing 16.5σ films into eight slabs of equal bead count and fitting each slab's thickness (Phase 10, Figure 8), the bottom slab on the crystal appeared to freeze at T ≈ 0.53–0.61, far above bulk. A blind replication on six new seeds confirmed it: +0.11 on the new seeds and +0.13 pooled, in 8 of 9 seeds (Phase 11 [4/5]).

Yet it was not a glass transition (Phase 12 [2/4]). At its apparent Tg of about 0.61, the layer still relaxes in about 3τ. What freezes there is the slow *filling* of the first adsorbed layer, which keeps packing more beads as the film cools and falls out of equilibrium near 0.62. The adsorbed layer runs on two clocks: a fast segmental one, in equilibrium down to about 0.5, and a slow packing one. Slab thickness at a layered interface measures packing, not free volume. Replication could not catch this, because the artefact replicates perfectly; only a second, independent observable could.

![Equal-count slab local Tg of 16.5σ films, free and supported](./thin-film-glass-transition/fig08.png)

> **Figure 8.** The equal-count slab "local Tg" of 16.5σ films, free and on the rough εps=0.78 crystal. The +0.14 in the bottom slab replicated across seeds but is not a glass transition (Phase 12): slab thickness tracks the slow filling of the layered interface. The scatter of the interior slabs (±0.05) is the noise floor of this observable.

Two per-bead probes in fixed bins then gave the real shift: +0.02 by the Debye–Waller factor and +0.04 by Voronoi volume at εps = 0.78, and about +0.07 on stickier crystals (Phase 13 [2/4]). A remaining anomaly at the weakest crystal, +0.16 by Voronoi volume despite fast dynamics, was a second artefact. Its reference surface slid 0.24σ on cooling as the layer filled. With bins fixed to the substrate, that layer sits at the interior Tg [3/3]. Measured by its own relaxation, the bound layer on the standard crystal is +0.05 or more above the film interior, a lower bound because it is still aging (Phase 35). On crystals stickier than the polymer it is at least +0.12 (Phase 41).

### 5.4 Substrate Reach

The early probes suggested that the substrate's influence stops after about one bead layer. That was a limitation of the probes. Measured by the α-relaxation, the slowing next to the crystal, or next to a frozen layer of the same polymer, extends over 4–5σ near Tg (Phase 24 [5/5], Figure 9). At T = 0.47, τα is 13 times the interior value 1.25σ from a frozen layer and still 1.5 times at 4σ. The decay length grows on cooling, from 0.53σ at T = 0.70 to 1.48σ at 0.47. The 1τ rattle probe, in the same runs, sees only the first 1σ. Converted to temperature, the slowing is worth a local Tg rise of about +0.03 to +0.04, averaged over the first 3σ.

![Reach of an interface: relaxation time and temperature shift profiles](./thin-film-glass-transition/fig09.png)

> **Figure 9.** Reach of an interface (Phase 24). (a) τα(ζ) relative to the interior next to a frozen 4σ layer (solid) and the bare crystal (dashed), T=0.47–0.70. (b) The 1τ rattle probe in the same runs sees only ≈1σ. (c) τα(1/T) with VFT fits to the interior. (d) Equivalent local temperature shift at T=0.50.

What carries the influence that far is cooperative motion (Phase 48, post hoc, Section 3.6). Within the second and third bead layers above the crystal, the string-like clusters of mobile beads lengthen as the crystal gets stickier: in the third layer at T = 0.46, the peak string length L* grows from 1.30 to 1.52 between εps = 0.5 and 2.0, while τα grows from 12 to 416τ. Over every crystal and temperature, these points fall on one line, ln(τα) = A + 4.9·L*/T, with r = 0.95 (Figure 20c). The free-surface layer follows a different, much flatter relation, which is why a region-wide measurement first hid the effect. Chain connectivity is not the carrier: at matched height, beads on chains anchored in the bound layer relax at most 1.7 times more slowly than beads on unanchored chains.

### 5.5 Whole-Film Tg

The decisive measurement of whole films came only once a second observable was used. Up to then, thickness had placed supported films "within about 0.01 of bulk" down to 5σ (Phase 17 [2/4]; Figure 10). Energy, recorded in bit-for-bit reruns of the same coolings, told a different story (Phases 27 [2/5] and 28 [5/7], Figure 11). Every supported film on the standard crystal is resolvably below bulk: −0.012 at 17σ, −0.020 at 8σ and −0.039 at 5σ, under all five fit recipes. Thickness had not shown these films at bulk; it had simply been too noisy to resolve them. The relative result survives both observables: at 5σ the crystal recovers +0.068 of the free film's −0.106 by energy, about two thirds. In thick supported films the remaining deficit lies in the outer 3σ, under the free surface.

![Synthesis of thickness Tg and local probes from Phases 3-17](./thin-film-glass-transition/fig10.png)

> **Figure 10.** Synthesis made in Phase 18: thickness Tg against film thickness, and the local probes of Phases 3–17. It records the state of knowledge at that point. Supported films that appear at bulk by thickness are below bulk by energy (Figure 11), and the local Tg at the substrate depends on the probe (Section 5.3).

![Thickness and energy Tg in the same runs, Phase 28](./thin-film-glass-transition/fig11.png)

> **Figure 11.** Thickness and energy Tg in the same runs (Phase 28). (a) Film-bulk by both observables; by energy every film is below bulk. (b) PE per bead of 17σ films by region, showing the deficit at the free surface. (c) Per-seed values for 5σ films on the plain crystal and on a frozen layer.

Making the crystal stickier helps, but only up to bulk. With 30 seeds, crystals of εps = 1.3 and 2.0 raise a 5σ film by +0.035 [+0.030, +0.040] and +0.037 [+0.028, +0.045] by energy, to −0.002 and +0.000 ± 0.007 relative to bulk (Phase 31 [2/5]). By the polymer's own pair energy they remain below bulk. The gain sits in the first 2σ. These conclusions do not depend on box size, although a larger box reveals that thin films dewet more readily than the standard box suggests (Phase 32 [6/6]).

### 5.6 Dynamic and Energy Tg

Zhang, Douglas and Starr reported that a thermodynamic Tg falls with thinning on every substrate, while the dynamic Tg of the whole film rises on strongly attractive ones [16]. Within their thickness range this reproduces here (Phase 44 [6/8], Figure 12). Energy Tg falls with thinning on every crystal from εps = 0.5 to 2.0. Meanwhile the whole-film dynamic Tg of a 5σ film crosses above the thick-film interior between εps = 1.0 and 1.3 (−0.017 to +0.010), reaching +0.055 at 2.0. The split arises because the dynamic measure is dominated by the slowest beads, the bound layer, while energy weighs every bead equally.

What does not reproduce is their "cloaking" [15]. If the bound layer shielded the film above it, the polymer above the first bead layer would stop depending on εps once that layer had formed. Instead it keeps slowing, from −0.054 at εps = 0.78 to −0.005 at 2.0, and its strings keep lengthening (Section 5.4). The crystal's roughness is not the reason. On smooth walls of the same adsorption energy, the third bead layer slows almost as much with wall strength (3.1 times from the middle to the strongest wall, against 3.5 times on the crystals), on nearly the same string relation (Phase 49; Section 7.5).

![Dynamic Tg layer profiles and whole-film split at 5σ](./thin-film-glass-transition/fig12.png)

> **Figure 12.** Dynamic Tg (τα=100τ). (a) Layer profile of 17σ films (free and supported overlap), with the first two bead layers S1, S2 at the εps=0.78 crystal. (b) 5σ films on crystals of increasing εps: S1, the rest of the film, and the whole film, relative to the 17σ interior (0.459); open triangles are bounds. (c) The split at 5σ: whole-film dynamic Tg against polymer-internal energy Tg.

*What this leaves open.* The bound layer is real, slow, and reaches several σ, but it is too small a part of a 5σ film to outweigh the surface. Real adsorbed layers have properties this plain contact lacks: they grow when annealed, can be chemically bonded, and may hold entangled chains. The next section asks whether any of these makes the bound layer matter more.

## 6. Modifying the Bound Layer

*Question.* Real adsorbed layers differ from the plain Lennard-Jones contact of Section 5. They grow slowly during annealing, which is thought to explain why measured Tg depends on sample history [6]. They may be chemically bonded, hold long entangled chains, or be effectively immobile. Can any of these make the bound layer lift a film of 5σ or more above bulk?

*Answer in brief.* No. Two findings recur through this section. First, a layer that has room to grow does not keep its growth, because the growth is removed by a single activated desorption on reheating; a layer that keeps its growth was already full. Second, even layers that grow and survive, or that do not move at all, leave the film's Tg where it was. The only ingredient that raised the polymer's own Tg was immobile material threaded *through* the film, and even that stopped short of bulk.

### 6.1 Annealing

The two clocks of Section 5.3 suggested a route to the experimental annealing effect. If the bound layer falls out of equilibrium on cooling, holding the film where the layer can still fill should grow it. It does (Phase 14 [3/4]): 4000τ at T = 0.52, about 0.05 above Tg, adds 0.028 beads/σ² to the first layer (3%) in every seed and leaves it denser in the glass. A hold at 0.60, where the layer is near equilibrium, does nothing. The film's Tg is unchanged either way.

Experiments measure an annealed sample by reheating and recooling it, and so did Phase 15 [2/5, 1 inconclusive]: most of the growth is gone after a reheat to 0.65, and all of it after 0.80. On stickier crystals the layer becomes nearly permanent, with residence rising from 0.64 to 0.97 and 75% of the growth kept at εps = 2.0. But there, ordinary cooling already fills the layer, and annealing adds only 0.1% (Phase 16 [3 pass, 1 narrow fail, 1 ungradeable]). *A layer with room to grow does not keep its growth, and a layer that keeps it has no room to grow.* Long chains do not escape this. At N = 1000 every adsorbed chain stays anchored, yet half the beads touching the crystal are replaced, and the annealed growth is lost just as at N = 50 (Phase 39 [4/5]).

### 6.2 Desorption

Phase 45 [6/7] followed the annealed excess while heating at four rates (Figure 13). It disappears at a desorption temperature Td that depends strongly on rate: on εps = 0.78, Td falls from 0.805 at the fastest heating to 0.553 at the slowest. The Kissinger activation energy, 4.95 [4.05, 5.91], matches the Arrhenius energy of a single bead's residence in the first layer, 4.41. On εps = 1.0 the corresponding energies are 5.56 and, for εps = 1.3, 5.17. Losing an annealed layer is therefore one thermally activated process, a race between the heating rate and how long a bead stays on the surface. Every reheat to 0.80 in the earlier phases lay above Td, which is why every one erased the growth. A post hoc detail is that the excess first grows by 20–35% on heating before it drops.

![Desorption of the annealed layer: heating curves, Kissinger plot, Arrhenius plot](./thin-film-glass-transition/fig13.png)

> **Figure 13.** Desorption of the annealed layer (Phase 45). (a) Annealed excess on heating at four rates, εps=0.78 (solid) and 1.0 (dashed). (b) Kissinger plot. (c) Arrhenius plot of first-layer residence; open symbols are censored at 1000τ.

### 6.3 Strong Sites

If a uniform contact cannot hold its growth, a few very strong sites might. One surface atom in eight was given εsite = 3.0 or 6.0, about four or eight times the background 0.78 (Phase 20 [1/5]). The sites stiffen the layer, raising its local Tg by 0.025 and bead residence from 0.64 to 0.83. But they fill already in the melt, so annealing adds only weak background contacts, which reheating erases.

Phase 20 also produced the study's most instructive false alarm. With six seeds, the 5σ film on the strong-site crystal appeared to sit 0.017 *above* bulk, exactly the result being looked for. Before anything was built on it, Phase 21 [4/5] repeated it with 30 seeds per substrate and a pre-declared rule for "above bulk": a 95% lower bound above zero, with all five fit recipes agreeing. The sites gave +0.003 ± 0.009 and +0.007 ± 0.010, the plain crystal −0.004 ± 0.009, and the free film −0.050 ± 0.007. The 24 new seeds averaged −0.001: the hint had been noise. The rule was used for the rest of the study.

### 6.4 Grafts and Reversible Bonds

Bonding chains to the crystal finally gave a layer that both grows and survives (Phase 22 [3/5]). With activated grafting, an anneal raises the grafted fraction of sites from 31% to 51%, and a reheat keeps all of it. Yet after the reheat, annealed and unannealed films have the same Tg (+0.000 ± 0.010), and fully grafted crystals give the same Tg as plain ones. A hinge fitted straight through a cooling curve containing an anneal had given a spuriously precise −0.026: the anneal leaves a step in the curve, and only a reheat measures the annealed glass.

Reversible bonds, which form and break like hydrogen bonds, behaved exactly as simple kinetics predicts (Phase 42 [4/6], Figure 14). With no fitted parameter, a first-order kinetic model matches the bond excess before and after a reheat in every arm. How much a bond population remembers is set by its relaxation time, 1/(kon + koff), not by the bond lifetime. But remembering bonds is not the same as remembering a layer. One arm keeps 87% of its extra bonds but only 4% of its extra first-layer beads, because the extra bonds formed on beads already in the layer. Only the densest arm keeps a resolved bead excess (37%), and no arm moves Tg by more than ±0.004. Phase 46, which would have made bond formation thermally activated, depended on reversible bonds keeping beads; since they did so only at the densest coverage, it was skipped by agreement.

![Reversible bonds: excess bonds, first-layer beads, and kept fraction](./thin-film-glass-transition/fig14.png)

> **Figure 14.** Reversible bonds (Phase 42). (a) Excess site-bead bonds after annealing (filled) and after the 0.80 cycle (open), with the first-order model (×). (b) Excess first-layer beads before and after. (c) Kept bead excess against the recool Tg shift; grey band ±0.010.

### 6.5 Chain Length

Entangled chains might tie the bound layer to the rest of the film. They do not change the outcome. With N = 200, film shifts match N = 50 within 0.005 and the bound layer within 0.007 (Phase 19 [4/6]). Chains of N = 1000, about 12–15 entanglement lengths, were equilibrated with bond-swap moves (Phase 37 [3/4]). Their bulk Tg is 0.005 above N = 50, as Flory–Fox predicts. Their films match N = 50 within 0.002–0.003, with the same substrate effect (Phase 38 [5/6]), and their annealed growth is lost in the same way (Phase 39).

### 6.6 Immobile Layers

The limiting case of a bound layer is one that does not move at all. Freezing every bead below 1.35, 2.5 or 4σ in 8σ films left the mobile part within 0.013 of the unfrozen film, even with half the film frozen (Phase 23 [1/5]). Beads next to the frozen layer rattle 40% less, but freeze at the same temperature.

The 4–5σ reach of Section 5.4 made this puzzling, and a simple additive model offered an explanation. Converting part of the film into a frozen layer thins the mobile film, so the free surface gains as much weight as the frozen layer adds. The model predicted a clear gain if a frozen layer were *added* beneath an unchanged mobile film. The gain was +0.005 ± 0.008, against +0.018 predicted (Phase 25 [2/5]). A thinner mobile film on the frozen layer was *below* bulk, against a predicted larger gain (Phase 26 [3/5]). Jointly, the two phases reject the model (χ² = 16.8, p < 0.001). With energy, a small gain from the added frozen layer is resolved, +0.008 to +0.0095 (Phases 27–28), but it is an order of magnitude below what a bulk-crossing film would need. A film's Tg is not a simple bead-weighted sum of its layers' local values.

### 6.7 Tethered Brushes

End-tethered chains offered a last variation, and the one with a direct experimental counterpart [17–19]. The 5σ film was placed over brushes of 10 to 100 beads at constant grafted mass, cooled either mobile or frozen in place (Phase 47 [3/5], Figures 15 and 16). Length decides where the brush sits. The short, dense brush forms a separate mat that lifts the film off the crystal, while the long, sparse brush threads through the whole film (overlap 0.46 rising to 1.00). Mobile brushes change the film's Tg by less than 0.01 at every length; the longest is +0.014 above the shortest.

Freezing the brush matters far more than its length. Frozen chains raise the film's own energy Tg (with the film–brush and film–crystal terms removed) by +0.018 to +0.035 relative to the same brush mobile, at every length. This contrasts with the frozen floor of Section 6.6: immobile material distributed *within* the mobile polymer constrains it in a way that a boundary does not. Even so, the longest frozen brush is above bulk only by total energy (+0.021), not by the film's own energy (−0.008 [−0.025, +0.009]); the excess is the film–brush interaction term.

![Films over end-tethered brushes: mobile vs frozen energy Tg shifts](./thin-film-glass-transition/fig15.png)

> **Figure 15.** Films over end-tethered brushes (Phase 47). Energy Tg-bulk by (a) film PE and (b) film-internal Uf, for mobile (blue) and frozen (orange) brushes; grey line and band, no-brush film. (c) Brush-film overlap, and film beads on the crystal, at T=1.

![Brush configurations at T=1 for short and long grafted chains](./thin-film-glass-transition/fig16.png)

> **Figure 16.** Brush configurations at T=1 (Phase 47, seed 1): film (red), brush (magenta), anchors (yellow), crystal (blue). (a) Ng=20 forms a separate layer under the film. (b) Ng=100 is mixed through the whole film.

*What this leaves open.* Strengthening, bonding, lengthening or freezing the bound layer does not make it outweigh the free surface at 5σ. Every one of these ingredients changes how strong the layer is, not how much of the film it occupies. The remaining route is to change the share: make the film so thin that the bound layer is most of it.

## 7. Films Above Bulk

*Question.* If no ingredient makes the bound layer strong enough to outweigh the free surface, perhaps the film can be made thin enough for the bound layer to be most of it. Does a very thin film on a sticky crystal rise above bulk? If so, is that a property of the polymer, or just of the film's composition?

*Answer in brief.* Yes, it rises, but mainly by composition. Below about 4σ, on crystals more attractive than the polymer itself, the energy Tg exceeds bulk by +0.02 to +0.06, more on slower cooling. The bound layer is then half to two thirds of the film, about half of the rise is the polymer–substrate energy term itself, and by motion the polymer above the layer is at or below bulk. The layers do not simply add up, though. A free surface within a few bead layers weakens the bound layer, so the composition picture becomes quantitative only when adsorption is saturated or cooling is slow. And the bound layer has to be of the kind a rough surface makes: on smooth walls of the same adsorption energy, thin films stay below bulk. Films as thick as those in the experiments, 16–64σ, sit at bulk within 0.002 at both rates, because each interface's effect is confined to a few monolayers.

### 7.1 Films Below 4σ

On the standard crystal, films thinner than about 4σ dewet (Phases 26, 32). On a crystal stickier than the polymer they stay continuous, which made the test possible. Films of 2.7σ and 3.4σ on εps = 1.3 are above bulk by energy, by +0.039 [+0.029, +0.048] and +0.021 [+0.012, +0.031], with all five fit recipes positive (Phase 40 [3/7; all four failures in the same direction], Figure 17). These were the first films in the study to meet the above-bulk rule. Fresh films in a box four times larger confirmed it (+0.045 and +0.018). A crystal of εps = 2.0 gave the same as εps = 1.3, so the layer is saturated (Phase 41 [3/6, plus 1 by bound]).

A split by region shows what changed. The adsorbed layer itself sits +0.07 to +0.09 above bulk at every thickness, no more than in thicker films. What changes is its share of the film: one third at 5σ, one half at 3.4σ and two thirds at 2.7σ. By motion the contrast is starker. The bottom bead layer is frozen above the top of the temperature grid, at least +0.12 above bulk, while the rest of the film is at or below bulk (−0.007 and −0.016). The rise above bulk is a composition effect.

![Films below 4σ on εps=1.3: energy Tg-bulk against thickness](./thin-film-glass-transition/fig17.png)

> **Figure 17.** Films below 4σ on εps=1.3 (Phase 40). (a) Energy Tg-bulk against thickness (filled), with the 3.4σ film on εps=0.78 and a free 5σ film for comparison. (b) The same by polymer pair energy, which is not resolved above bulk. (c) Per-run energy Tg.

### 7.2 Energy Decomposition

Total potential energy counts half of every polymer–crystal contact, and a film that is mostly bound layer has many such contacts. Splitting the energy across five crystals and four thicknesses separates the two contributions (Phase 44, Figure 18). From 8σ to the thinnest continuous film, total-PE Tg rises by +0.044 on εps = 1.3 and +0.058 on εps = 2.0. The polymer-internal energy, with the interaction term removed, rises by +0.016 [+0.002, +0.030] and +0.029 [+0.009, +0.048]. About half of the rise is the interaction term; the other half is in the polymer's own energy, and only on crystals stickier than the polymer. On weaker crystals the thinnest films dewet before any rise appears.

![Energy Tg of films relative to matched bulk, against thickness and εps](./thin-film-glass-transition/fig18.png)

> **Figure 18.** Energy Tg of films relative to the matched bulk, against thickness and εps (Phases 43–44; 12 films per point, 95% Welch intervals). (a) Total PE per bead, including half the polymer-substrate energy. (b) Polymer-internal energy Uint. Missing points are films that dewet. Grey: free-standing films.

### 7.3 Cooling Rate

The adsorbed interface responds to cooling rate in the opposite direction to the free surface (Phase 43 [6/6], Figure 19). Per decade of slower cooling, the 2.7σ film on εps = 1.3 moves +0.023 [+0.009, +0.035] further above bulk and the 3.4σ film +0.020. The supported 5σ film barely moves, and the free 5σ film moves 0.008 further below (Section 4.5). At the slowest rate the 2.7σ film is +0.070 above bulk, and +0.034 even by the polymer's own energy (post hoc). This is not crystallisation, since there is no jump in energy and no epitaxial order. The bound layer keeps binding after the bulk has fallen out of equilibrium: its interaction energy deepens by 5%.

![Cooling-rate dependence of energy Tg for adsorbed and free films](./thin-film-glass-transition/fig19.png)

> **Figure 19.** Cooling-rate dependence of energy Tg (Phase 43; 12 films or melts per point). (a) Film minus bulk at the same rate. (b) Absolute values; bulk in black. Adsorbed and free interfaces move in opposite directions.

### 7.4 Layer Interaction

If the rise were purely a matter of composition, a thin film should be predictable from layers measured in a thicker one. Potential energy is additive, so this can be tested exactly. A synthetic film was built from the bound and surface layers of 5σ films at the same εps and rate, with a bulk interior, and fitted like the measured films (Section 3.4; Phase 48 [1/9], Figure 20).

The model fails, informatively. It over-predicts 3.4σ films by +0.022 to +0.037 on εps = 0.78–1.3, and 2.7σ films by +0.022 to +0.032 on εps = 1.0–1.3. It works on εps = 2.0 (−0.009 and −0.003). It also predicts almost no change with cooling rate, against the measured +0.024 per decade. Looking at the layers directly shows why. In thin films on εps ≤ 1.3, the bound layers themselves freeze lower than in a 5σ film, the first by 0.01–0.03 and the second by 0.03–0.07. A free surface within two or three bead layers weakens the bound layer. Slower cooling undoes this: in the 2.7σ film on εps = 1.3, the second layer goes from −0.049 at the fastest cooling to +0.019 at the slowest, and the model's error falls from +0.027 to −0.001.

This also explains the rate result of Section 7.3. Thin adsorbed films rise relative to bulk on slower cooling because their bound layer recovers the behaviour it has in a thicker film. The composition picture is right about *why* thin films can exceed bulk, but it is quantitative only where adsorption is saturated or cooling is slow.

![Layer-transfer model against measured energy Tg, and string length analysis](./thin-film-glass-transition/fig20.png)

> **Figure 20.** Phase 48. (a) Layer-transfer model against measured film-bulk energy Tg (filled; squares at other cooling rates), with the null model of a thickness-independent shift (open); grey band ±0.010. (b) Measured excess (colour) and model (crosses) against the bound share of the film. (c) Post hoc: ln(τα) against L*/T within height bands (second and third bead layers, and the top 1 bead/σ²), all εps and T; dashed line fitted to the second and third layers (Section 5.4).

### 7.5 Surface Roughness

Every result so far used one rough crystal, which holds the first bead layer in hollow sites. Phase 49 [4/7] asked whether a structureless wall of the same adsorption energy does the same (Figure 21). The 9–3 wall strengths were calibrated to the crystals' adsorption energy per area at T = 1 (εw = 2.0, 3.70 and 6.36 for εps = 0.78, 1.3 and 2.0), and matched them within 1% in production.

The above-bulk thin film needs the rough surface. On smooth walls, energy Tg falls with thinning at every strength. The 2.7σ films sit at −0.067 and −0.009, against +0.041 and +0.056 on the matching crystals; by the polymer's own energy they are −0.074 and −0.023. The bound layer is as large a share of these films as on the crystal, so share alone does not lift a film. The layer must be of the kind the crystal makes.

The substrate's reach does not need the rough surface. Two to three bead layers up, the polymer slows nearly as much with smooth-wall strength as with crystal strength: at T = 0.46 the third layer relaxes in 18, 80 and 245τ on the three walls, against 32, 119 and 416τ on the crystals. Its relaxation follows nearly the same string relation (mean residual −0.24). The strongest smooth wall even arrests its first layer above T = 0.52. That layer is partly ordered in-plane, though, with a bond-orientational order of 0.56–0.69 against 0.25–0.43 on the crystals (a check, not graded), so it is not a like-for-like amorphous bound layer, and its slowing does not appear as a rise in energy Tg (Figure 22).

Two of the three failed predictions expected the smooth walls to cloak the film above them and to keep a fast first layer; neither happened. The third failed narrowly: the smooth-wall points lay just outside the tolerance (mean absolute residual 0.52 against 0.5).

![Smooth walls against rough crystals of equal adsorption energy](./thin-film-glass-transition/fig21.png)

> **Figure 21.** Smooth walls against rough crystals of equal adsorption energy (Phase 49). (a) Energy Tg-bulk against thickness: smooth (filled, solid) and rough (open, dashed). The 2.7σ films on the weakest pair dewet. (b) τα at T=0.46 in the second and third bead layers and the top layer, against the matched crystal εps. (c) ln(τα) against L*/T for the second and third layers on smooth walls (colour) and rough crystals (grey), with the rough-crystal line.

![The bound layer of a 5σ glass seen from above, on rough and smooth substrates](./thin-film-glass-transition/fig22.png)

> **Figure 22.** The bound layer (the lowest 900 beads) of a 5σ glass seen from above, yellow where the in-plane bond order |ψ6| ≥ 0.5 and red elsewhere. (a) On the rough εps=2.0 crystal (blue) the beads sit in square hollows and the layer is disordered (mean |ψ6| 0.24; 5% yellow). (b) On the smooth wall of equal adsorption energy (εw=6.36) it forms hexagonal patches (mean 0.66; 74% yellow). Phases 44 and 49, seed 1, q=10⁻³.

### 7.6 Experimental Thickness

This section tests the composition picture where it matters for experiment, and finds the opposite of an above-bulk film. Until now the thickest film on the strong crystal was 8σ. The experiments that motivated the study report Tg above bulk in films of 18–80 nm, roughly 12–160σ under common mappings. Phase 50 [5/7] measured films in that range directly rather than extrapolating to it (Figure 23). Films 16, 32 and 64σ thick (glass thickness at T = 0.2; 15,300 to 61,200 beads; 12, 8 and 6 films) were cooled on the εps = 1.3 crystal at q = 10⁻³ and 10⁻⁴ with the thin-film protocol. Besides the whole-film Tg, each film was cut into monolayers of 900 beads counted from the crystal and from the free surface. Each layer's energy Tg was compared with the interior of the 64σ films, the beads more than 12 monolayers from both interfaces.

Thick films sit at bulk. At both rates every film from 16 to 64σ is within 0.002 of bulk, with 95% intervals inside ±0.009. By the polymer's own energy they are −0.001 to −0.004. The interior of the 64σ films matches bulk within 0.001 at both rates. The rise above bulk is confined to the thinnest films: on slow cooling it is +0.072 at 2.6σ (the 2.7σ film of earlier sections, measured in the glass), +0.009 at 5 and 8σ, +0.002 at 16σ and zero beyond (Figure 23a). Slower cooling does not move the 64σ film relative to bulk (+0.000 [−0.004, +0.006] per decade), whereas the 2.7σ film rises by +0.023 per decade.

The layer profiles show why. Next to the crystal, local Tg is raised by about +0.10 in the first monolayer, +0.06 in the second and +0.02 to +0.04 in the third. From the fourth monolayer on it is within 0.012 of the interior (Figure 23b). Next to the free surface, the third monolayer is lowered by 0.02–0.09 and the fourth to sixth by up to 0.03 (Figure 23c). The two outermost monolayers are omitted because their energy has no clean hinge. Beyond six monolayers, both sides are within 0.011 of the interior. This is the composition picture holding at the thicknesses of the experiments: two interfacial layers a few monolayers deep, and a bulk interior. Figure 24 shows what that means for the film: in a 2.7σ film the raised layers are a third of it, in a 64σ film a thin skin.

Two predictions failed, both on tolerance rather than trend. First, the bands 7–12 monolayers from the crystal sat at −0.011 in two of eight cases. That is just outside the ±0.010 allowed, and below the interior rather than above it, so it is not a long-range substrate effect. Second, the near-interface profile did not transfer between thicknesses within 0.010. On the crystal side, bands differ by 0.011–0.016 between thicknesses, within their 95% half-widths of 0.016–0.023. On the free side they differ by 0.024–0.042, so that side is too noisy to test.

Cooling rate acts on the two interfaces in opposite directions, as Phase 43 found for whole films, and in a thick film the two responses cancel. Per decade of slower cooling, the first three monolayers at the crystal rise by +0.033 [+0.015, +0.055] in the 64σ films (+0.006 at 32σ). Those at the free surface fall by 0.015 and 0.034. The film as a whole does not move.

For comparison with experiment, the film's shift from the interior was fitted as a + J/n over 8–64σ, with n the number of monolayers. The offset a is −0.001 at both rates. J is zero at the faster rate and +0.075 [+0.023, +0.110] at the slower. J is set mainly by the 8σ film, because n times the shift falls with thickness, so these are upper estimates. Taken with σ = 1 nm, they give at most +0.004 (about 3 K) at 18 nm and under 1 K at 80 nm; with σ = 1.5 nm, at most 5 K at 18 nm.

![Films at experimental thickness on the εps=1.3 crystal](./thin-film-glass-transition/fig23.png)

> **Figure 23.** Films at experimental thickness on the εps=1.3 crystal (Phase 50). (a) Whole-film energy Tg-bulk against glass thickness at two cooling rates. Thicknesses are glass values at T=0.2; the 2.6–8σ points are from Phases 43 and 44. The shaded band is 18–80 nm for σ=1 nm. (b) Energy Tg of monolayer bands (900 beads each) counted from the crystal, relative to the interior of the 64σ films. (c) The same from the free surface, with the two outermost monolayers omitted. Grey bands mark ±0.01; bars are 95% bootstrap intervals.

![Side slices of a thin above-bulk film and a thick experimental-scale film](./thin-film-glass-transition/fig24.png)

> **Figure 24.** Side slices (6σ thick) of glasses on the εps=1.3 crystal at q=10⁻⁴, both drawn to the same scale (bar: 10σ). The crystal is blue. (a) A 2.7σ film, above bulk; yellow marks the bound layer (lowest 900 beads). (b) A 64σ film at the experimental thickness (Phase 50, seed 1); yellow marks the three monolayers raised by the crystal, purple the six monolayers lowered by the free surface, and red the bulk interior.

*What this leaves open.* The only route to a film above bulk found here needs films a few σ thick and a rough surface. At the thicknesses of the experiments, the model's films sit at bulk. The next section asks what that means for those experiments.

## 8. Discussion

### 8.1 Working Picture

Taken together, the results support a simple working picture. **A film's Tg is set by how much of the film lies within a few σ of each interface, and by how strongly each interface shifts its neighbourhood.** The three kinds of interface studied here differ in both respects.

Figure 25 sketches the picture for four of the films studied, using the measured profiles. The free surface has the widest reach. By motion, it lowers the local Tg by about 0.07 at 1–2σ below the surface, falling to 0.01 at 4–5σ. The outermost 1σ never arrests on the simulated time scale. By energy the gradient spans about 3σ. The shift is the same on free and on thick supported films, so the surface does not "know" what lies beneath the film.

The rough adsorbing crystal has a strong but narrow effect. It raises the first bead layer by +0.05 by motion at εps = 0.78, and by more than +0.12 at εps ≥ 1.3. By energy the rise is +0.02 to +0.09. The second layer is raised much less, although the slowing of τα decays over 4–5σ near Tg.

The smooth wall is different in kind. Its interfacial layer is fast because beads can slide along it, and a weak smooth wall behaves like a second free surface.

Roughness matters for the second of these effects but not the first. On a smooth wall of the same adsorption energy, the substrate's reach is nearly unchanged, but the energy surplus of the bound layer is lost, and thin films never rise above bulk (Phase 49).

In films of 5σ and thicker, the free-surface deficit outweighs the substrate surplus. Every ingredient that *strengthens* the substrate layer without *enlarging its share* of the film leaves the film's Tg at or below bulk. Below about 4σ on crystals more attractive than the polymer, the bound layer becomes half to two thirds of the film. The film average then rises above bulk, while the polymer above the layer stays at or below bulk by motion.

Two qualifications matter. First, the picture is qualitative, not additive. A single hinge fitted to a layered film is pulled toward the region that freezes earliest (Phases 24–26, 31 and 40). More fundamentally, the layers are not fixed building blocks. Phase 48 showed that layers measured in 5σ films over-predict thinner films by 0.02–0.04 on εps ≤ 1.3. Once the free surface is within two or three bead layers, it weakens the bound layer itself, and the two interfaces interact. The share picture becomes quantitative only where the bound layer is saturated (εps = 2.0) or the cooling is slow enough for it to recover. That recovery is what makes thin adsorbed films rise relative to bulk on slower cooling (Phase 43).

Second, obstacles inside the film act differently from interfaces. A frozen brush threaded through the film (Phase 47) raised the film's own Tg by +0.018 to +0.035. A frozen flat layer under the film, holding a comparable or larger amount of immobile polymer, did not (Phase 23). Immobile material distributed *within* the mobile polymer constrains it in a way that a boundary does not. Apart from stronger adsorption and composition, it is the only ingredient that resolvably raised the polymer's own Tg, and it still did not reach bulk.

![Schematic of local Tg relative to bulk by height in four films](./thin-film-glass-transition/fig25.png)

> **Figure 25.** The working picture (schematic, built from measured profiles). Local Tg relative to bulk by height in four films: the free-surface gradient by motion (Phase 35), and the first and second bead layers at the crystal (Phases 35, 41). In thick films the substrate surplus is confined to one or two bead layers and is outweighed by the surface deficit. In a 2.7σ film on a sticky crystal the bound layer is most of the film, but it is weakened by the nearby surface (Phase 48), which a single colour per layer does not show.

### 8.2 Ingredients Compared

Table 3 lists every ingredient tested at 5–8σ with its effect on film Tg, and Figure 26 shows the same comparisons with their intervals. Only two ingredients resolvably raise the polymer's own Tg. Stronger adsorption brings 5σ films up to bulk but not beyond. A frozen brush stays short of bulk. Only thinning below 4σ on a sticky crystal takes the film above bulk, and it does so by changing the film's composition.

**Table 3.** Effect of each ingredient on film Tg at 5–8σ (energy unless stated).

| Ingredient | Effect on film Tg | Phases |
|---|---|---|
| Rough vs. smooth substrate | slow layer instead of fast; film Tg unchanged at matched Ead; no above-bulk thin film on smooth walls | 8, 49 |
| Adsorption strength 0.78→1.3–2.0 | +0.035, reaching bulk, not above | 17, 31 |
| Chain length N=1000 | −0.002 | 37–38 |
| Strong sites | +0.008±0.011 (thickness) | 20–21 |
| Permanent grafts | −0.003±0.013 (thickness) | 22 |
| Reversible bonds (after anneal + reheat) | within ±0.004 | 42 |
| Frozen layer added below | +0.005 to +0.0095 | 25, 28 |
| Annealing (after reheat) | ≤0.006 | 15, 39, 42 |
| Mobile brush, any length | <0.01; +0.014 from Ng=10 to 100 | 47 |
| Frozen brush | +0.02 to +0.035 in the film's own energy | 47 |
| Thinning to <4σ on εps≥1.3 | +0.02 to +0.06 above bulk, by composition | 40–44 |

![Effect of each intervention on film Tg, and fraction of annealed excess kept](./thin-film-glass-transition/fig26.png)

> **Figure 26.** (a) Effect of each intervention on film Tg at 5–8σ (95% intervals; circles energy Tg, squares thickness Tg). Brush rows are relative to the no-brush film, and the frozen-brush row uses Uf. (b) Fraction of the annealed excess kept after reheating to 0.80: first-layer beads (blue) and bonds or grafts (green).

### 8.3 Relation to Experiments

**Length scale.** The one route to a film above bulk found here needs films thinner than about 4σ. Mapping a Kremer–Grest bead onto a real polymer is not unique, but common mappings put σ at roughly 0.5–1.5 nm, so 4σ is a few nanometres. The experimental increases that motivated the study are seen in much thicker films. Fryer *et al.* report Tg above bulk in 18–80 nm films on high-energy substrates [5]. Phase 50 tested this directly rather than by extrapolation. Films 16–64σ thick, about 8–100 nm under these mappings, were cooled on the strong crystal at two rates. They sit at bulk within 0.002, the interior of the thickest matches bulk, and each interface's effect fades within four to six monolayers (Section 7.6). Scaled as an interfacial excess over thickness, the shift expected at 18–80 nm at the slower simulated rate is at most about +0.006 (5 K), and under 1 K at 80 nm for σ = 1 nm. At simulation rates, then, the model gives no measurable effect at the experimental thicknesses. It does not explain the experiments, which points to something else at work in them. Four candidates remain:

- *Rate.* Simulated cooling is about 10¹⁰ times faster than experiment. Phase 43 showed that the excess of a thin adsorbed film over bulk grows by about 0.02 per decade of slower cooling, and Phase 48 traced this to the bound layer recovering from the free surface's influence. In a thick film the two interfaces respond with opposite signs and cancel. Per decade, the first three monolayers at the crystal rise by 0.033 and those at the free surface fall by 0.015–0.034, and the 64σ film does not move (Phase 50). Rate could lift a thick film only if, over many decades, the crystal side's gain outgrew the free side's loss. Extrapolating ten decades is not justified, and one decade shows no sign of that.
- *Gradient range.* Experiments find interfacial perturbations reaching tens of nanometres [3, 17]. Here the substrate's reach by motion is 4–5σ (Phases 24, 35) and grows on cooling. By energy, in films up to 64σ, each interface's effect fades within four to six monolayers at both rates tested (Phase 50). If its length grows with the string length (Phase 48), it should be longer near the laboratory Tg, where strings are longer, than at simulation rates.
- *Observable.* The excess here is largest in energy, about half of it is the polymer–substrate energy itself, and it is absent from the polymer's own motion above the layer. Probes that weight the interfacial layer, or that respond to interaction energy, would see more of it than probes of the film's average density.
- *Chemistry.* The model lacks directional, saturating contacts such as hydrogen bonds, which form and break with temperature-dependent kinetics. Phase 42 found that reversible bonds alone do not move Tg, but only for bonds with temperature-independent rates.

Rate and gradient range would extend the substrate's influence across a film tens of nanometres thick; observable weighting would make a thin interfacial layer count for more; different chemistry could do either. Thickness alone is now excluded at simulation rates (Phase 50). Rate and gradient range at laboratory rates remain outside what simulations can test directly. The rate signature is testable, though. If an observed excess is carried by an adsorbed layer, it should grow, not shrink, when the film is cooled more slowly, whereas a free-surface deficit deepens.

**Annealing and desorption.** Annealing grows the bound layer here by 3–5%, and any reheat above the desorption temperature removes the growth. That temperature falls with heating rate, with an activation energy of about 5ε that matches single-bead residence (Phase 45). This is consistent with the picture of Napolitano and Wübbenhorst, in which deviations from bulk are metastable and their lifetime is set by adsorption kinetics [6]. It is also the simulation analogue of desorption observed directly by fast-scanning calorimetry [7]. Monnier *et al.* find a desorption temperature and enthalpy independent of the annealing temperature, which they interpret as a first-order transition. Here the desorption temperature depends strongly on heating rate, as expected for a kinetically controlled process. Which picture applies may depend on chain length and on the ratio of adsorption energy to kBT. Long-lived bonds keep the annealed growth (Phases 22 and 42), but in no case did kept growth move Tg.

**Tethered chains.** Experiments find large local increases next to tethered polystyrene: 45–50 K, largest at intermediate grafting densities and nearly independent of graft length [17, 18]. The film-average Tg varies non-monotonically with grafting density [19]. Phase 47 varied length at constant grafted mass, so it varied grafting density at the same time, which is not the experimental design. Mobile brushes changed the film's Tg by less than 0.01. Only frozen brushes raised the film's own Tg, by 0.02–0.035, or about 15–30 K on the rough conversion, a film-average rise below the local increases measured next to tethered chains. In this model, then, a sizeable rise from tethered chains requires them to be nearly immobile. Whether real grafted chains near a hard substrate are slow enough for this is an experimental question. A grafting-density scan at fixed length is the obvious follow-up.

### 8.4 Comparison with ZDS

Within ZDS's thickness range (h ≥ 5σ), their split between thermodynamic and dynamic Tg reproduces. Energy Tg falls with thinning at every εps, while the whole-film dynamic Tg crosses above the thick interior between εps = 1.0 and 1.3.

Their mechanism reproduces as well. Measured at matched height, string-like cooperative motion above the bound layer lengthens as the substrate becomes stickier. One relation between ln(τα) and L*/T holds for every substrate and temperature below the surface region (Phase 48), consistent with the link between interfacial mobility and string length reported by Hanakata *et al.* [14].

What does not reproduce is the cloaking. If the bound layer shielded the rest of the film, the polymer above the first bead layer would stop depending on the substrate once that layer had formed. Instead its relaxation time and its string length both keep growing with εps. The rough crystal used here is not the reason. On smooth walls of the same adsorption energy, the polymer above the first layer slows nearly as much with wall strength, on nearly the same string relation (Phase 49). Cloaking does not appear in this model on either kind of surface. The difference from ZDS must lie elsewhere, for example in their substrate model or in how the bound layer and the rest of the film were separated.

Below 5σ, outside the ZDS range, the energy Tg turns up on sticky crystals. Half of that rise is the polymer–substrate term in the energy itself (Phase 44), which is one reason to decompose an energy observable before comparing studies.

### 8.5 Limitations

The substrate is idealised: a frozen FCC(100) crystal with isotropic LJ attraction, compared once with smooth walls (Phase 49). It has no dynamics of its own, and its only chemical specificity is what the site, graft and bond variants add.

Most films are unentangled (N = 50). Checks at N = 200 and N = 1000 found no change, but the N = 1000 melts did not pass every equilibration criterion (Phase 37).

Simulated cooling is about 10¹⁰ times faster than experiment. Film shifts depend on rate, with opposite signs at the two interfaces, so no extrapolation to laboratory rates is attempted. Films at experimental thickness (Phase 50) were tested on one crystal (εps = 1.3) and at two rates.

The statistical resolution is about ±0.01 per comparison. Absolute shifts from bulk also depend on the fit recipe, by up to a factor of two for large shifts, although never in sign (Table 2). Thickness, energy, local probes and the α-relaxation give different absolute shifts, so only comparisons within one observable are quantitative.

217 predictions over 39 graded phases were made, with no correction for multiple comparisons (Section 3.10).

Finally, the 30×30σ² box hides dewetting at 4σ and below (Phase 32). The results for the thinnest films on weaker crystals are therefore limited by whether those films are stable.

## 9. Method Lessons

Several apparent effects in this study were artefacts or noise, and most of them were caught only because a later phase checked them in a different way. This section collects what those episodes taught, grouped by theme. Each lesson names the phase that taught it.

### 9.1 References and Samples

The first lesson came before any film result. The reference must be measured the same way as the sample. The isotropic bulk reference would have produced a false "thick films above bulk" result (Phase 3). It was the fixed-area reference, matched to how films are cooled, that put every free film below bulk.

Small samples misled the study three times: two early three-seed effects vanished when seeds were added (Phases 8 and 10); and a six-seed hint that a 5σ film sat above bulk vanished at 30 seeds (Phase 21). Differences of 0.01–0.02 need more than six seeds before they are trusted. The pre-registered tolerances need the same care. A ±0.010 band at n = 8 failed on an arm whose reference runs happened to run high (Phase 42), because the band was narrower than the paired standard error at that sample size. Phase 50 repeated the mistake: two of its predictions failed on a ±0.010 band set below the noise of a single monolayer band (0.016–0.023 at 6–12 films). A tolerance should be set from the expected interval, not from the effect one hopes to exclude.

Two lessons concern the simulations themselves. Long-chain equilibration should be validated against a long-chain reference. A short-chain melt's internal distances sag near n ≈ N because of the chain ends, and a stationarity limit must be wider than the noise of a single melt (Phase 37). A larger time step can leave Tg unchanged and still shift absolute energies and volumes, so data from different time steps must never be mixed (Phases 42–43).

### 9.2 Observables

The slab-thickness episode of Phases 10–12 is the central lesson of the study. A +0.15 local Tg replicated blind on new seeds, and was still not a glass transition. Replication cannot catch an artefact that is built into the observable. Only an independent observable can, and here the dynamics did. The same applies at the scale of a whole film. In thin films the thickness hinge is noisy and disagrees with energy about the shift from bulk (Phases 27–28). Tg should be measured with at least two observables.

A selection of "most mobile" particles must be made within a narrow height band. Selected across a whole region, it picks out the region's most mobile part, here the free surface, and string lengths measured that way describe the surface (Phase 48).

A probe must also measure the relaxation that actually freezes. A 1τ rattle probe saw an interface about 1σ wide; the α-relaxation, in the same runs, showed 4–5σ (Phase 24).

Energy, in turn, needs to be decomposed before it is interpreted. Total PE includes half of every polymer–substrate or film–brush pair. Whenever the interface changes between arms, that term can produce an "above bulk" result on its own. The thin films of Phase 44 and the frozen brush of Phase 47 both cross bulk on total PE but not on the polymer's own energy. A comparison with another study needs the same care, since that study may define its energy differently (Phase 44).

The quantity measured must be the one the hypothesis is about. Bonds kept after a reheat were not beads kept in the layer (Phase 42). A chain that stays anchored to the surface is not the same as a bead that stays in contact with it (Phase 39).

### 9.3 Layers and Fits

Defining layers in a film that contracts on cooling has several traps: fixed slabs gain and lose beads with temperature and produce staircases, so layers should be defined by counting beads (Phase 28); beads labelled once and followed through the fit range are an atypical selection that relaxes back and mimics a transition (Phase 33); and a layer fitted relative to a reference surface inherits that surface's drift, so the surface must be checked for stationarity first.

Sub-regions are noisy. Before fitting one, check that its curve has a slope step at all. Fit sub-regions on pooled curves, and replicate any post hoc sub-region result on fresh runs, as Phase 34 did for Phase 33.

A hinge fitted to a whole film is not the bead-weighted mean of its regions: it leans toward the region that freezes earliest (Phases 31 and 40). Near a discontinuity the raw curves should be inspected, since an anneal leaves a step that a hinge reads as a precise −0.026 (Phase 22). A heat-cool cycle used to erase history must reach well above Tg, at least 0.8 here. When a Tg moves the "wrong" way with a control variable, the first thing to check is whether the raw curves are ordered as expected (Phase 43).

### 9.4 Films and Grading

A thin film must be checked to be still a film. Dewetted films still give a "Tg" (Phase 26), and small boxes hide dewetting (Phase 32).

Several gradings failed on technicalities that a better registration would have avoided: how a censored value is graded, both below and above the grid, should be declared in advance (Phases 35, 36 and 41); so should what happens to a grade when a censored point removes one of its inputs, and the analysis script should print it (Phase 45); and a temperature grid's floor should lie well below the most extreme crossing expected (Phase 35). A comparison with the literature should first be matched to that study's range, and only then extended beyond it (Phase 44).

Numbers taken from the literature must be checked against the papers before results are compared with them. A graft-length trend for brush experiments, quoted from memory in the planning of Phase 47, did not survive checking and was withdrawn (Section 8.3).

Failures should be reported as failures. Several of them were among the most informative results of the study: the noise floor of the slab probe, the slow packing clock, and the rise under a frozen brush.

## 10. Conclusions

### 10.1 Main Findings

This study asked which ingredients, in a simple bead–spring model, raise the Tg of a supported polymer film above that of the matched bulk. For films of 5σ and thicker the answer is none of those tested. For thinner films on sticky substrates the answer is yes, but mainly by composition: the bound layer becomes most of the film. At the thicknesses where experiments report Tg above bulk, the model's films sit at bulk, so the model does not account for those experiments.

The baseline is the free surface. It lowers Tg through a mobile layer that reaches about 5σ by motion near Tg, and whose outermost 1σ never arrests. A free-standing 5σ film is 0.11 below bulk by energy.

A rough, adsorbing crystal creates a genuinely slow, bound layer. Its relaxation time is more than 18 times bulk. Its local Tg is raised by +0.02 to +0.07, depending on the probe, and by at least +0.12 by motion on crystals stickier than the polymer. The crystal recovers about two thirds of the free-surface depression. A smooth wall, by contrast, makes a fast layer, because beads slide along it.

At 5σ and thicker, no ingredient tested lifted the film above bulk by the polymer's own energy: adsorption strength over a ninefold range; chain length up to N = 1000; a few strongly binding sites; permanent and reversible single bonds; immobilised layers, whether converted from the film or added beneath it; annealing; and end-tethered brushes up to 100 beads long, mobile or frozen. Each strengthens or preserves the bound layer without enlarging its share of the film, and the free-surface deficit outweighs it.

Below about 4σ on crystals more attractive than the polymer, films do exceed bulk by energy, by +0.04 to +0.06 at 2.7σ with the baseline fit (+0.02 to +0.07 across fit recipes). The bound layer has become most of the film, about half the rise is the polymer–substrate energy term itself, and by motion the polymer above the layer is at or below bulk. The composition picture is only quantitative in a limit. Layers measured in thicker films over-predict thin films by 0.02–0.04 unless adsorption is saturated or cooling is slow, because a free surface within a few bead layers weakens the bound layer itself (Phase 48).

Mapped onto real polymers, this route needs films a few nanometres thick, an order of magnitude thinner than the 18–80 nm films in which experiments report Tg above bulk. Films of that thickness were measured directly rather than extrapolated (Phase 50). At 16–64σ on the εps = 1.3 crystal they sit at bulk within 0.002 at both cooling rates, and the interior of the thickest matches bulk. The crystal raises only the first three monolayers and the free surface lowers only the next few below it. Beyond six monolayers from either interface the film is bulk. The composition picture therefore holds at experimental thickness, and that is why it predicts no effect there: two thin interfacial skins over a bulk interior, at most a few kelvin at 18 nm on the rough conversion. On slower cooling the two skins move in opposite directions and cancel. At simulation rates, then, this model does not account for the experiments. What could close the gap is set out in Section 8.3: interfacial gradients that are longer-ranged at laboratory rates, probes that weight the interfacial layer, or chemistry the model lacks.

Three further results stand out. First, adsorbed and free interfaces respond to cooling rate with opposite signs. Slower cooling raises a thin adsorbed film's Tg relative to bulk and lowers a free film's, which suggests an experimental test of where an observed excess comes from. Second, annealed growth of the bound layer is lost on reheating through a single thermally activated desorption process. Its activation energy, about 5ε, matches that of single-bead residence. Only long-lived bonds keep the growth, and kept growth did not move Tg. Third, apart from stronger adsorption and composition, immobile chains threaded through the film are the only ingredient that raised the polymer's own Tg, by +0.02 to +0.035, and even they did not bring it to bulk.

Finally, within the thickness range of Zhang, Douglas and Starr, their split between thermodynamic and dynamic Tg reproduces. Their mechanism does too: measured at matched height, string-like cooperative motion above the bound layer lengthens as the substrate becomes stickier, and one relation between relaxation time and string length holds for every substrate and temperature (Phase 48). What does not reproduce is the cloaking. The substrate's influence keeps propagating through the bound layer rather than saturating, on smooth walls as well as on the rough crystal (Phase 49). The above-bulk thin film, by contrast, needs the rough surface: on smooth walls of the same adsorption energy, thin films stay below bulk.

### 10.2 Further Work

The ingredient that strongly interacting real pairs have and this model most clearly lacks is directional, saturating contacts with activated kinetics, as in hydrogen bonding. Phase 46 was a first version of this. It was skipped by agreement because Phase 42 showed that a bonded layer keeps its extra beads only at the densest coverage, so any revival should start in that regime.

Three questions arise directly from the last phases: Do thick films stay at bulk on the stickiest crystal? Phase 50 used εps = 1.3 only, and at εps = 2.0 adsorption is saturated and the bound layer is least weakened by the free surface. Does the frozen-brush rise need chain connectivity? Random frozen beads at matched density would test this. Does the composition effect continue on weaker crystals? Following it below εps = 1.3 needs a protocol that keeps sub-4σ films from dewetting.

Phase 49 showed that roughness is not the cause of the cloaking difference with ZDS; a substrate with dynamics of its own remains untested, as does a grafting-density scan of brushes at fixed graft length, which is the experimental design.

## References

[1] [J. L. Keddie, R. A. L. Jones and R. A. Cory, *Europhys. Lett.*, 1994, **27**, 59.](https://doi.org/10.1209/0295-5075/27/1/011)

[2] [J. A. Forrest, K. Dalnoki-Veress, J. R. Stevens and J. R. Dutcher, *Phys. Rev. Lett.*, 1996, **77**, 2002.](https://doi.org/10.1103/PhysRevLett.77.2002)

[3] [C. J. Ellison and J. M. Torkelson, *Nat. Mater.*, 2003, **2**, 695.](https://doi.org/10.1038/nmat980)

[4] [M. D. Ediger and J. A. Forrest, *Macromolecules*, 2014, **47**, 471.](https://doi.org/10.1021/ma4017696)

[5] [D. S. Fryer, R. D. Peters, E. J. Kim, J. E. Tomaszewski, J. J. de Pablo, P. F. Nealey, C. C. White and W.-L. Wu, *Macromolecules*, 2001, **34**, 5627.](https://doi.org/10.1021/ma001932q)

[6] [S. Napolitano and M. Wübbenhorst, *Nat. Commun.*, 2011, **2**, 260.](https://doi.org/10.1038/ncomms1259)

[7] [X. Monnier, S. Napolitano and D. Cangialosi, *Nat. Commun.*, 2020, **11**, 4354.](https://doi.org/10.1038/s41467-020-18216-y)

[8] [D. Long and P. Sotta, arXiv:cond-mat/0301100, 2003.](https://arxiv.org/abs/cond-mat/0301100)

[9] [J. A. Torres, P. F. Nealey and J. J. de Pablo, *Phys. Rev. Lett.*, 2000, **85**, 3221.](https://doi.org/10.1103/PhysRevLett.85.3221)

[10] [F. Varnik, J. Baschnagel and K. Binder, *Phys. Rev. E*, 2002, **65**, 021507.](https://doi.org/10.1103/PhysRevE.65.021507)

[11] [J. Baschnagel and F. Varnik, *J. Phys.: Condens. Matter*, 2005, **17**, R851.](https://doi.org/10.1088/0953-8984/17/32/R02)

[12] [J.-L. Barrat, J. Baschnagel and A. Lyulin, *Soft Matter*, 2010, **6**, 3430.](https://doi.org/10.1039/b927044b)

[13] [R. J. Lang and D. S. Simmons, *Macromolecules*, 2013, **46**, 9818.](https://doi.org/10.1021/ma401525q)

[14] [P. Z. Hanakata, J. F. Douglas and F. W. Starr, *Nat. Commun.*, 2014, **5**, 4163.](https://doi.org/10.1038/ncomms5163)

[15] [W. Zhang, J. F. Douglas and F. W. Starr, *J. Chem. Phys.*, 2017, **147**, 044901.](https://doi.org/10.1063/1.4994064)

[16] [W. Zhang, J. F. Douglas and F. W. Starr, *Proc. Natl. Acad. Sci. USA*, 2018, **115**, 5641.](https://doi.org/10.1073/pnas.1722024115)

[17] [X. Huang and C. B. Roth, *ACS Macro Lett.*, 2018, **7**, 269.](https://doi.org/10.1021/acsmacrolett.8b00019)

[18] [J. H. Merrill, R. Li and C. B. Roth, *ACS Macro Lett.*, 2023, **12**, 1.](https://doi.org/10.1021/acsmacrolett.2c00582)

[19] [H. Lee, V. Sethuraman, Y. Kim, W. Lee, D. Y. Ryu and V. Ganesan, *Macromolecules*, 2018, **51**, 4451.](https://doi.org/10.1021/acs.macromol.8b00290)

[20] [A. Stukowski, *Modelling Simul. Mater. Sci. Eng.*, 2010, **18**, 015012.](https://doi.org/10.1088/0965-0393/18/1/015012)

[21] [K. Kremer and G. S. Grest, *J. Chem. Phys.*, 1990, **92**, 5057.](https://doi.org/10.1063/1.458541)

[22] [R. Auhl, R. Everaers, G. S. Grest, K. Kremer and S. J. Plimpton, *J. Chem. Phys.*, 2003, **119**, 12718.](https://doi.org/10.1063/1.1628670)

[23] [H. E. Kissinger, *Anal. Chem.*, 1957, **29**, 1702.](https://doi.org/10.1021/ac60131a045)

[24] [K. Binder, J. Baschnagel, W. Kob and W. Paul, arXiv:cond-mat/0202337, 2002.](https://arxiv.org/abs/cond-mat/0202337)

[25] [Z. Fakhraai and J. A. Forrest, *Phys. Rev. Lett.*, 2005, **95**, 025701.](https://doi.org/10.1103/PhysRevLett.95.025701)
