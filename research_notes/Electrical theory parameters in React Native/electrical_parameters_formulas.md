# Electrical Theory Parameters and Governing Formulas (catalogue for a calculator/reference app)

Source-verification legend used throughout:
- Items cited with a URL were confirmed against that page during this session (Dec 2026).
- Items marked **[std, unverified this session]** are standard textbook relations that I did not fetch a page for; they are given a canonical reference URL for the developer to check, but the URL was NOT fetched. The report writer should treat them as well-established but uncited-in-session.

## DC fundamentals: quantities, SI units, Ohm's law / power wheel

### Takeaway
All core electrical quantities are SI coherent derived units (C, V, Ω, S, F, H, Wb, T, W, J, Hz) with defined base-unit expressions (NIST SP 811). The V-I-R-P "power wheel" is just Ohm's law (V = IR) combined with P = VI, giving 12 rearrangements; any two of {V, I, R, P} determine the other two.

### Cited Findings
- NIST SP 811 Table 3 SI derived units: charge — coulomb C = s·A; potential difference / EMF — volt V = m²·kg·s⁻³·A⁻¹; resistance — ohm Ω = m²·kg·s⁻³·A⁻²; conductance — siemens S = m⁻²·kg⁻¹·s³·A²; capacitance — farad F = m⁻²·kg⁻¹·s⁴·A²; inductance — henry H = m²·kg·s⁻²·A⁻²; magnetic flux — weber Wb = m²·kg·s⁻²·A⁻¹; flux density — tesla T = kg·s⁻²·A⁻¹; power — watt W = m²·kg·s⁻³; energy — joule J = m²·kg·s⁻²; frequency — hertz Hz = s⁻¹ — [NIST SP 811 ch.4](https://www.nist.gov/pml/special-publication-811/nist-guide-si-chapter-4-two-classes-si-units-and-si-prefixes)
- NIST: hertz "is used only for periodic phenomena"; "Electric potential difference is also called 'voltage' in the United States" — [NIST SP 811 ch.4](https://www.nist.gov/pml/special-publication-811/nist-guide-si-chapter-4-two-classes-si-units-and-si-prefixes)
- NIST SP 811 ch.4 does not mention var or VA — [NIST SP 811 ch.4](https://www.nist.gov/pml/special-publication-811/nist-guide-si-chapter-4-two-classes-si-units-and-si-prefixes)
- Resistance from geometry: R = ρL/A (ρ = RA/L); conductivity σ = 1/ρ; ρ in Ω·m, σ in S/m — [Wikipedia: Electrical resistivity and conductivity](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity)
- Temperature dependence (linear approx., limited range): ρ(T) = ρ₀[1 + α(T − T₀)] — [Wikipedia: Electrical resistivity and conductivity](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity)
- Reference data at 20 °C: copper ρ = 1.68×10⁻⁸ Ω·m, α = 4.04×10⁻³ K⁻¹ (annealed copper 1.72×10⁻⁸ Ω·m, α = 3.93×10⁻³ K⁻¹); aluminium ρ = 2.82×10⁻⁸ Ω·m, α = 3.90×10⁻³ K⁻¹ — [Wikipedia: Electrical resistivity and conductivity](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity)
- DC voltage drop V = I×R, and by Kirchhoff the drops around a DC loop sum to the supply voltage — [Wikipedia: Voltage drop](https://en.wikipedia.org/wiki/Voltage_drop)
- Symbol conventions: IEC 80000-6:2022 "Quantities and units — Part 6: Electromagnetism" is the current standard for EM quantity names/symbols; its 2008 predecessor superseded ISO 31-5 and (per Wikipedia) IEC 60027-1 — the page's mapping is internally inconsistent. Quantity symbols are single Latin/Greek letters set in italic — [Wikipedia: ISO/IEC 80000](https://en.wikipedia.org/wiki/ISO/IEC_80000)

Catalogue (DC) — symbol / unit / defining formulas:

| Parameter | Symbol (alt.) | SI unit (symbol) | Formulas |
|---|---|---|---|
| Voltage / potential difference / EMF | V, U (IEC), E (EMF, US trade) | volt (V) | V = IR = P/I = √(PR) = W/Q |
| Current | I (i instantaneous) | ampere (A) — base unit | I = V/R = P/V = √(P/R) = Q/t |
| Resistance | R | ohm (Ω) | R = V/I = V²/P = P/I² = ρL/A |
| Conductance | G | siemens (S); old "mho" ℧ | G = 1/R = I/V |
| Power | P | watt (W) | P = VI = I²R = V²/R = W/t |
| Energy / work | W, E | joule (J); trade: kWh = 3.6 MJ [std, unverified] | W = Pt = VIt = VQ |
| Charge | Q, q | coulomb (C); trade: A·h = 3600 C [std, unverified] | Q = It = CV |
| Resistivity | ρ | Ω·m | ρ = RA/L |
| Conductivity | σ (γ, κ in some IEC texts [unverified]) | S/m | σ = 1/ρ |
| Temp. coefficient | α | K⁻¹ | ρ(T) = ρ₀[1 + α(T − T₀)] |
| Capacitance | C | farad (F) | C = Q/V [std, unverified] |
| Inductance | L | henry (H) | V = L·di/dt [std, unverified] |

Power wheel — all 12 rearrangements (derived algebraically from V = IR and P = VI):
- V = IR, V = P/I, V = √(PR)
- I = V/R, I = P/V, I = √(P/R)
- R = V/I, R = V²/P, R = P/I²
- P = VI, P = I²R, P = V²/R

### Inferences
- Data model: store each quantity with `{id, name, symbol, altSymbols[], siUnit, unitSymbol, baseUnitExpr, formulas[]}` where each formula is `{solvesFor, expression, requires[]}`. The power wheel is the 12 entries above; for pairs {V,I,R,P} there are C(4,2)=6 input pairs, each yielding the other 2 values.
- Use U as an alt symbol for voltage to accommodate IEC users; E for source EMF in US trade literature.

### Gaps
- I did not fetch IEC 60027-1 or IEC 80000-6 text directly (paywalled); exact preferred symbols (e.g., U vs V, γ/κ for conductivity) are from general knowledge and should be verified.
- kWh and A·h conversions, C = Q/V, V = L di/dt not fetched this session.

## Series/parallel networks, dividers, Kirchhoff, Thévenin/Norton

### Takeaway
Network reduction rules are standard: resistors and inductors add in series and add reciprocally in parallel; capacitors are the reverse. Thévenin and Norton equivalents interconvert via R_N = R_Th and I_N = V_Th/R_Th.

### Cited Findings
- Thévenin: V_Th = open-circuit voltage across terminals (often via voltage divider); R_Th = resistance seen into terminals with voltage sources shorted and current sources opened; alternatively R_Th = V_Th / I_sc. Method requires independent sources only (else use a test source) — [Wikipedia: Thévenin's theorem](https://en.wikipedia.org/wiki/Th%C3%A9venin%27s_theorem)
- Norton: R_N = R_Th, I_N = V_Th / R_Th — [Wikipedia: Thévenin's theorem](https://en.wikipedia.org/wiki/Th%C3%A9venin%27s_theorem)
- Example from page: V_Th = (R2+R3)/((R2+R3)+R4) × V1 = 7.5 V, R_Th = 2 kΩ → I_N = 3.75 mA — [Wikipedia: Thévenin's theorem](https://en.wikipedia.org/wiki/Th%C3%A9venin%27s_theorem)
- Kirchhoff (voltage law): drops around a DC loop sum to the supply — [Wikipedia: Voltage drop](https://en.wikipedia.org/wiki/Voltage_drop)

Standard relations [std, unverified this session — reference: https://en.wikipedia.org/wiki/Series_and_parallel_circuits , https://en.wikipedia.org/wiki/Kirchhoff%27s_circuit_laws , https://en.wikipedia.org/wiki/Voltage_divider , https://en.wikipedia.org/wiki/Current_divider , https://en.wikipedia.org/wiki/Maximum_power_transfer_theorem]:
- Series: R_T = ΣR_i; L_T = ΣL_i (no mutual coupling); 1/C_T = Σ1/C_i. Same current; voltages add.
- Parallel: 1/R_T = Σ1/R_i (two: R1R2/(R1+R2)); G_T = ΣG_i; 1/L_T = Σ1/L_i; C_T = ΣC_i. Same voltage; currents add.
- Voltage divider: V_x = V_in · R_x / R_T (AC: Z_x/Z_T).
- Current divider: I_x = I_T · R_T∥ / R_x = I_T · G_x / G_T; two branches: I_1 = I_T · R2/(R1+R2).
- KCL: Σ I into a node = 0. KVL: Σ V around a closed loop = 0.
- Maximum power transfer: R_L = R_Th (AC: Z_L = Z_Th*), P_max = V_Th² / (4R_Th).

### Inferences
- These are "network" calculators taking arrays of values (variable-length input), unlike scalar formula entries; the data model needs a list-type input.
- Series L addition assumes no mutual inductance; flag that in UI.

### Gaps
- Series/parallel, divider, KCL/KVL and maximum-power-transfer formulas were not fetched from a page this session (Thévenin page lists max power transfer only as "See also").

## AC quantities: waveform values, reactance, impedance, admittance, resonance, Q, bandwidth, time constants

### Takeaway
For sinusoids: V_rms = V_pk/√2 ≈ 0.7071 V_pk, V_avg (rectified) = 2V_pk/π ≈ 0.637 V_pk, form factor ≈ 1.11, crest factor √2. Impedance Z = R + jX, admittance Y = 1/Z = G + jB (siemens). Series RLC resonance f₀ = 1/(2π√(LC)); Q = f₀/BW.

### Cited Findings
- V_rms = V_pk × 0.7071 = V_pk/√2, ONLY for sinusoids; inverse V_pk = √2·V_rms — [Electronics Tutorials: RMS voltage](https://www.electronics-tutorials.ws/blog/rms-voltage.html)
- Form factor = RMS / average rectified value (ARV). Sine: RMS a/√2, ARV 2a/π (≈0.637a), FF = π/(2√2) ≈ 1.11. Square: FF = 1. Triangle: RMS a/√3, ARV a/2, FF = 2/√3 ≈ 1.15 — [Wikipedia: Form factor (electronics)](https://en.wikipedia.org/wiki/Form_factor_(electronics))
- Crest factor = peak / RMS, minimum 1. Sine √2 ≈ 1.414 (3.01 dB); square 1 (0 dB); triangle √3 ≈ 1.732 (4.77 dB). PAPR = CF² — [Wikipedia: Crest factor](https://en.wikipedia.org/wiki/Crest_factor)
- ω = 2πf; ω₀ = 1/√(LC); f₀ = ω₀/2π; damped ω_d = ω₀√(1−ζ²) — [Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)
- Attenuation α = R/(2L) (series), 1/(2RC) (parallel); damping ζ = α/ω₀ = (R/2)√(C/L) series, (1/2R)√(L/C) parallel — [Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)
- Bandwidth Δω = ω₂ − ω₁ (half-power points); Q = ω₀/Δω = f₀/BW; series Q = (1/R)√(L/C) = ω₀L/R = 1/(ω₀RC); parallel Q = R√(C/L) — [Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)
- Series RLC: Z(s) = R + Ls + 1/(Cs); |Z| = √(R² + (ωL − 1/(ωC))²) — [Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)
- Y = 1/Z = G + jB; G = R/(R²+X²); B = −X/(R²+X²); |Y| = √(G²+B²) = 1/√(R²+X²); ∠Y = arctan(−X/R); unit siemens (old: mho ℧); capacitive susceptance positive, inductive negative; j used for imaginary unit (j² = −1) — [Wikipedia: Admittance](https://en.wikipedia.org/wiki/Admittance)
- AC drop = I × Z, where Z is the vector sum of R, X_C, X_L — [Wikipedia: Voltage drop](https://en.wikipedia.org/wiki/Voltage_drop)
- ELI the ICE man: voltage leads current in inductor; current leads voltage in capacitor — [Wikipedia: Power factor](https://en.wikipedia.org/wiki/Power_factor)

Standard relations [std, unverified this session — refs: https://en.wikipedia.org/wiki/Electrical_reactance , https://en.wikipedia.org/wiki/RC_time_constant , https://en.wikipedia.org/wiki/Electrical_impedance]:
- Period T = 1/f (s); f = 1/T (Hz); ω = 2πf (rad/s).
- V_pp = 2V_pk; V_rms = V_pp/(2√2) ≈ 0.3536 V_pp.
- X_L = ωL = 2πfL (Ω); X_C = 1/(ωC) = 1/(2πfC) (Ω); net X = X_L − X_C.
- Impedance rectangular Z = R + jX; polar |Z|∠θ with |Z| = √(R²+X²), θ = arctan(X/R); conversion R = |Z|cosθ, X = |Z|sinθ.
- Susceptances B_C = ωC, B_L = −1/(ωL) (signs per Admittance page convention).
- Time constants: τ = RC; τ = L/R (s). Charging v(t) = V(1 − e^(−t/τ)); ~63.2% at 1τ, ~99.3% at 5τ ("fully charged" by convention).
- Instantaneous sine: v(t) = V_pk sin(ωt + φ).

### Inferences
- Waveform conversion factors (0.7071, 0.637, 1.11, 1.414) must be tagged "sinusoid only" in the app; supporting square/triangle via a waveform selector is cheap using the FF/CF table above.
- Impedance/admittance should be modelled as complex numbers with both rectangular and polar views; use j (EE convention) in UI.
- Parallel-RLC Q (R√(C/L)) is the reciprocal form of series Q; the app must distinguish topology.

### Gaps
- Reactance, time-constant, and peak-to-peak formulas not fetched this session.
- Electronics Tutorials page's peak-to-peak/average formulas were in an image, not extractable.

## AC power: P, Q, S, power factor, power triangle, PF correction

### Takeaway
S = P + jQ, |S| = √(P² + Q²), PF = P/|S| = cos φ (sinusoidal). Units: W, var, VA. Capacitor kvar for correction: Q_c = P(tan φ₁ − tan φ₂).

### Cited Findings
- P (W), Q (var, "volt-ampere reactive"), S complex power (VA), |S| apparent power (VA), φ phase angle — [Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power)
- S = V·I* (RMS phasors) = |S|∠φ = |I|²Z = |V|²/Z*; S = P + jQ; |S| = √(P²+Q²) — [Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power)
- P = |S|cos φ = |I|²R; Q = |S|sin φ = |I|²X; resistive: P = V²/R; reactive: Q = V²/X; X positive inductive, negative capacitive — [Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power)
- φ = arg(V) − arg(I); lagging current → quadrant I; leading → quadrant IV. Example: 700 W at φ = 45.6° → PF 0.700, |S| = 1000 VA — [Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power)
- PF in [−1, 1]; negative means power flowing back to source. Displacement PF = cos φ₁; distortion PF = I₁/I_rms = 1/√(1+THDᵢ²); true PF = cos φ₁ / √(1+THDᵢ²) — [Wikipedia: Power factor](https://en.wikipedia.org/wiki/Power_factor)
- Lagging PF = inductive load consuming reactive power; leading = capacitive supplying it — [Wikipedia: Power factor](https://en.wikipedia.org/wiki/Power_factor)
- Correction methods: capacitors (fixed/automatic stepped banks), synchronous condensers, SVCs, STATCOMs; active PFC for nonlinear loads — [Wikipedia: Power factor](https://en.wikipedia.org/wiki/Power_factor)
- Q_c = P(tan φ₁ − tan φ₂), with Q = P·tan φ; worked example 350 kW, 0.72→0.95 PF: tan φ₁ 0.963, tan φ₂ 0.329, Q_c ≈ 222 kvar — [DEV Community: capacitor sizing for PFC](https://dev.to/evgeniikonkin/the-engineering-math-behind-capacitor-sizing-for-power-factor-correction-deriving-the-kvar-formula-35hg) (secondary source); kvar-per-kW tables in [Electrical Installation Guide](https://www.electrical-installation.org/enwiki/How_to_determine_the_optimum_level_of_compensation%3F)

Capacitance from kvar [std, unverified this session]: single-phase C = Q_c / (2πf V²) (V across the capacitor). Three-phase: per-phase Q_c/3 with V = V_phase across each capacitor (wye: V_L/√3; delta: V_L), so C_Δ = Q_c/(3·2πf·V_L²), C_Y = Q_c/(2πf·V_L²).

### Inferences
- Power triangle input sets: any two of {P, Q, |S|, PF/φ} (with sign/lead-lag for Q) solve the rest. Adding V gives I = |S|/V (1φ).
- The app should store PF sign and a lead/lag flag separately since cos φ loses that information.
- "var" lower-case is the formal unit symbol per IEC usage (Wikipedia uses "var"); "VAR"/"VAr" are common trade alternates — the IEC rule itself was not verified.

### Gaps
- No primary source found for C = Q/(2πfV²) (search returned none); Eaton PFC guide likely has it but was not retrieved.
- Did not verify IEC 60027-7 / IEC 80000-6 wording on var.

## Three-phase systems

### Takeaway
Wye: V_L = √3·V_ph, I_L = I_ph. Delta: V_L = V_ph, I_L = √3·I_ph. Both give S = 3·V_ph·I_ph* → P = √3·V_L·I_L·cos φ. Balanced loads have zero neutral current.

### Cited Findings
- Line-to-line voltage is √3 × line-to-neutral (symmetric 4-wire star); systems written X/Y = L-N/L-L, e.g. 230/400 V; North America 208Y/120 V; Europe nominal 230 V ±10% L-N — [Wikipedia: Three-phase electric power](https://en.wikipedia.org/wiki/Three-phase_electric_power)
- Star: line current = phase current; delta: I_a = I_ab − I_ca = √3·I_ab∠−30° — [Wikipedia: Three-phase electric power](https://en.wikipedia.org/wiki/Three-phase_electric_power)
- For equal power, delta impedance must be 3× star impedance (Z_Δ = 3Z_Y) — [Wikipedia: Three-phase electric power](https://en.wikipedia.org/wiki/Three-phase_electric_power)
- Total complex power S₃φ = 3·V_phase·I*_phase — [Wikipedia: Three-phase electric power](https://en.wikipedia.org/wiki/Three-phase_electric_power)
- Balanced: I₁+I₂+I₃ = I_N = 0. Unbalanced: losses higher; analysed via symmetrical components; neutral carries imbalance; triplen harmonics from nonlinear loads add in neutral and can exceed phase current — [Wikipedia: Three-phase electric power](https://en.wikipedia.org/wiki/Three-phase_electric_power)
- Three-phase voltage drop uses a 1.732 (√3) multiplier in place of 2 — [IAEI: Voltage drop formulas](https://iaeimagazine.org/electrical-fundamentals/voltage-drop-formulas/)

Derived (algebraic from the above): P = √3·V_L·I_L·cos φ; Q = √3·V_L·I_L·sin φ; |S| = √3·V_L·I_L; I_L = P/(√3·V_L·PF). Unbalanced: P_total = P_a + P_b + P_c (per-phase sum) [std, unverified].

### Inferences
- The app needs a `connection: 'wye'|'delta'` and `balanced: boolean` input; √3 formulas are valid only when balanced. Unbalanced mode should compute per-phase and sum (phasor neutral current I_N = I_a + I_b + I_c).
- US vs IEC: US commonly quotes "208Y/120 V", IEC "230/400 V" — order differs (US L-L first with Y marker).

### Gaps
- Symmetrical-components formulas were not extracted.

## Practical / trade parameters (voltage drop, conductor sizing, efficiency, motors, transformers; NEC vs IEC)

### Takeaway
NEC practice uses circular mils and VD = 2·K·L·I/CM (1φ) or √3·K·L·I/CM (3φ), K = 12.9 Ω (Cu) / 21.2 Ω (Al); 3%/5% are non-mandatory informational notes. IEC 60364-5-52 Annex G (informative) gives 3% lighting / 5% other for public LV supply (6%/8% private). Motors: n_s = 120f/p, s = (n_s − n_r)/n_s; transformers a = N_p/N_s = V_p/V_s = I_s/I_p.

### Cited Findings
- NEC VD (1φ) = 2·K·L·I/CM; 3φ uses 1.732 instead of 2; K from NEC Ch. 9 Table 8 at 75 °C: 12.9 (Cu), 21.2 (Al) = DC resistance of a 1000-cmil conductor 1000 ft long; %VD = VD/system voltage (e.g., 24 V/480 V = 5%) — [IAEI: Voltage drop formulas](https://iaeimagazine.org/electrical-fundamentals/voltage-drop-formulas/); [IAEI: Voltage drop calculations](https://iaeimagazine.org/electrical-fundamentals/voltage-drop-calculations/)
- NEC voltage drop appears as informational notes (e.g., 210.19(A), 215.2(A)(1)); per 90.5(C) informational notes are not mandatory; 3%/5% (combined feeder+branch) are recommendations; NEC does not generally treat VD as a safety issue — [Mike Holt: Voltage drop calculations](https://www.mikeholt.com/technical-voltage-drop-calculations-part-one.php); [EC&M](https://www.ecmweb.com/code-basics/dont-let-voltage-drop-get-your-system-down). Note: section numbers may have been renumbered in NEC 2023/2026; not verified.
- IEC 60364-5-52 Table G.52.1: public LV supply 3% lighting / 5% other; private LV supply 6% / 8%; steady-state only (not motor starting) — [Electrical Installation Guide: Maximum voltage drop](https://www.electrical-installation.org/enwiki/Maximum_voltage_drop); Annex G is informative; current consolidated edition IEC 60364-5-52:2009+AMD1:2024 — [IEC webstore](https://webstore.iec.ch/en/publication/103734). Conflicting figure: HD 60364-52 cited as 4% — [Trilux](https://trilux.com/en/lighting-practice/lighting-equipment/luminaires/mounting-and-electrical-connection/diameters-of-through-wiring-accessories/line-voltage-drop)
- Induction motor: n_s = 120f/p (rpm); ω_s = 4πf/p; slip s = (n_s − n_r)/n_s; 4-pole → 1500 rpm @50 Hz, 1800 rpm @60 Hz; NEMA Design B slip ≈ 0.5–5%; large motors <1% — [Wikipedia: Induction motor](https://en.wikipedia.org/wiki/Induction_motor)
- Rotor copper loss P_r = s·P_gap; P_em = (1−s)P_gap; torque T = P_em/ω_r = P_r/(s·ω_s); imperial P(hp) = T(lb·ft)·n/5252; 746 W per hp; Kloss approx. T ≈ 2T_max/(s/s_max + s_max/s) — [Wikipedia: Induction motor](https://en.wikipedia.org/wiki/Induction_motor)
- NEMA and IEC frame sizes standardized; NEMA MG-1 defines breakdown/locked-rotor/pull-up torque — [Wikipedia: Induction motor](https://en.wikipedia.org/wiki/Induction_motor)
- Ideal transformer: a = N_P/N_S = V_P/V_S = I_S/I_P (a<1 step-up, a>1 step-down); V_P·I_P = V_S·I_S; Z'_L = a²Z_L; E_rms ≈ 4.44·f·N·A·B_peak = 4.44·f·N·Φ_max — [Wikipedia: Transformer](https://en.wikipedia.org/wiki/Transformer)

Standard relations [std, unverified this session — refs: https://en.wikipedia.org/wiki/Electrical_efficiency , https://en.wikipedia.org/wiki/Torque , https://en.wikipedia.org/wiki/Circular_mil]:
- Efficiency η = P_out/P_in (×100 %); losses = P_in − P_out.
- Motor input: 1φ P_in = V·I·PF; 3φ P_in = √3·V_L·I_L·PF; P_out = η·P_in; hp = P_out(W)/746 (IEC rates in kW).
- SI torque T = P/ω = 9550·P(kW)/n(rpm) N·m; imperial T(lb·ft) = 5252·hp/rpm.
- Circular mil: 1 cmil = area of 0.001 in dia circle = π/4 × 10⁻⁶ in² ≈ 5.067×10⁻⁴ mm²; 1 kcmil (MCM) = 1000 cmil. NEC uses AWG/kcmil; IEC uses mm².
- Metric voltage drop: VD = 2·L·I·ρ/A (1φ), √3·L·I·ρ/A (3φ), or AC with impedance: VD = k·I·L·(R cos φ + X sin φ) with k = 2 or √3.
- Conductor sizing inputs: load current (continuous load ×125% in NEC), ampacity tables (NEC 310.16 / IEC 60364-5-52 Annex B), temperature/grouping correction factors, insulation rating, max VD%, length, material, installation method.

### Inferences
- The app should carry a `standard: 'NEC'|'IEC'` setting switching units (AWG/kcmil vs mm², ft vs m, hp vs kW), symbols (V vs U), voltage-drop formula (K·cmil vs ρ/mm²), and default VD limits.
- Turns-ratio convention differs between sources (some define N_s/N_p); store direction explicitly.

### Gaps
- Exact current NEC 2026 section numbers and informational note wording not verified.
- Efficiency, torque constants (9550, 5252 confirmed only for hp form), circular mil conversion, 125% continuous rule not fetched.
- IEC 60034 motor torque classes not researched.

## Inputs vs derived values and minimum solving sets

### Takeaway
Most calculators reduce to small solvable systems: any 2 of {V, I, R, P}; any 2 of {P, Q, S, φ}; resonance needs L and C; reactance needs f plus L or C; impedance needs R and X (or |Z| and θ). Model formulas as a dependency graph and solve by repeated substitution until no unknowns can be resolved.

### Cited Findings
- Power relations P = |S|cos φ, Q = |S|sin φ, |S| = √(P²+Q²) — any two determine the rest — [Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power)
- Thévenin: two of {V_Th, I_sc/I_N, R_Th} determine the third — [Wikipedia: Thévenin's theorem](https://en.wikipedia.org/wiki/Th%C3%A9venin%27s_theorem)
- Q = f₀/BW, f₀ = 1/(2π√LC), series Q = ω₀L/R — [Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)
- Transformer: given a and one side's V or I, the other follows — [Wikipedia: Transformer](https://en.wikipedia.org/wiki/Transformer)

Minimum-set table (derived from cited and standard formulas above):

| Group | Typical inputs | Minimum known set | Derived |
|---|---|---|---|
| Ohm/power | V, I, R, P | any 2 | other 2 (+ G = 1/R) |
| Energy/charge | P or V,I; t | P and t (or I and t) | W, Q |
| Resistivity | ρ (material), L, A, T | ρ₀, α, L, A | R, R(T), G |
| Waveform | one of V_pk, V_pp, V_rms, V_avg + waveform type | 1 value + shape | the rest, FF, CF |
| Frequency | f, T, ω | any 1 | others |
| Reactance | f, L, C | f + L (X_L) / f + C (X_C) | X, B |
| Impedance | R, X or |Z|, θ | 2 | Z polar/rect, Y, G, B, PF |
| Resonance | L, C, R | L, C (f₀); + R for Q, BW, ζ | f₀, ω₀, Q, BW, α, ζ |
| Time constant | R, C or R, L | 2 | τ, 5τ, v(t) |
| 1φ power | V, I, PF, P, Q, S | V, I, PF (or any 2 of P/Q/S/PF + V) | rest |
| 3φ power | V_L, I_L, PF, connection | V_L, I_L, PF, connection | V_ph, I_ph, P, Q, S |
| PF correction | P, PF₁, PF₂, f, V, connection | P, PF₁, PF₂ (kvar); + f, V for µF | Q_c, C |
| Voltage drop | I, L, material/K or ρ, size, V, phases (PF, X for AC) | all except output | VD, VD%, V_load; or reverse: min size |
| Motor | P_out, η, PF, V, phases, f, poles, n_r | per formula | I, P_in, n_s, s, T |
| Transformer | N_p, N_s, V_p, V_s, I_p, I_s, Z_L | a + 1 side value | other side, Z' |

### Inferences
- Implement a generic solver: each formula registered as `{output, inputs[], fn}` plus inverse forms; iterate until fixed point; flag over-determined inputs that disagree beyond a tolerance.
- Mark parameters as `kind: 'input'|'derived'|'either'` per calculator, since most are "either".
- Some inverses are multi-valued or lose sign (cos φ → lead/lag; √ for I from P,R); store sign flags.

### Gaps
- No single authoritative source enumerates "minimum known sets"; the table is derived from the formulas, not cited directly.
