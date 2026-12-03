# Build one solver engine, render every formula

The best way to show all DC, AC and three-phase parameters in a React Native app is to keep the physics out of the screens. Put every quantity and formula in a **pure TypeScript registry**: each parameter carries its symbol, SI unit and limits, and each relation lists all the ways it can be rearranged. A small **fixed-point solver** then fills in unknowns from whatever the user has entered and records the formulas it used. The UI is generated from that registry and drawn with four tools: **Expo Router tabs** (DC, AC, three-phase, reference); **Skia plus Reanimated** for live waveforms, phasors, power triangles and meters; **react-native-svg** for circuit schematics; and **KaTeX inside an Expo DOM component** for typeset formulas. The catalogue is larger than most people expect. It has about 15 solver groups, from the 12-formula Ohm's-law "power wheel" to three-phase power, power-factor correction, voltage drop under NEC or IEC rules, motors and transformers. Two subtleties cause most errors: some inverses lose sign (cos φ cannot tell lead from lag), and many formulas hold only under conditions such as sinusoidal waves, balanced loads or no mutual inductance. This approach also fills a market gap. The leading apps, such as Electrical Calculations with "over 200" calculations ([App Store](https://apps.apple.com/us/app/id993232048)), are many forms that each solve in one fixed direction, and no open-source React Native electrical toolkit covering DC, AC and three-phase was found. The platform is now settled: Expo SDK 55 removed the Legacy Architecture and React Native 0.82+ always uses the New Architecture ([Expo](https://docs.expo.dev/guides/new-architecture)). Unmaintained native libraries are therefore the main technical risk, and the stack recommended here avoids them.

## About 15 solver groups cover DC, AC and three-phase theory

Every core quantity is a coherent SI unit with a defined base-unit form: coulomb, volt, ohm, siemens, farad, henry, weber, tesla, watt, joule and hertz. NIST notes that the hertz "is used only for periodic phenomena". Var and VA do not appear in NIST's SI chapter at all ([NIST SP 811](https://www.nist.gov/pml/special-publication-811/nist-guide-si-chapter-4-two-classes-si-units-and-si-prefixes)), so the app has to treat reactive and apparent power as trade units. Symbols should follow IEC 80000-6:2022: single italic letters ([Wikipedia: ISO/IEC 80000](https://en.wikipedia.org/wiki/ISO/IEC_80000)). Store alternates as well, such as U for voltage (IEC) and E for EMF (US trade).

**DC.** The basis is the power wheel. Two independent relations, V = IR and P = VI, give **12 rearrangements**, so any two of {V, I, R, P} fix the other two. The wheel assumes a power factor of 1, so it is wrong for reactive AC loads ([Inch Calculator](https://inchcalculator.com/ohms-law-calculator)). Around the wheel sit:

- conductance (G = 1/R)
- energy and charge (W = Pt, Q = It)
- resistance from geometry, R = ρL/A, and its temperature dependence ρ(T) = ρ₀[1 + α(T − T₀)]. At 20 °C, copper is 1.68×10⁻⁸ Ω·m (α = 4.04×10⁻³ K⁻¹) and aluminium is 2.82×10⁻⁸ Ω·m ([Wikipedia: Resistivity](https://en.wikipedia.org/wiki/Electrical_resistivity_and_conductivity)).

**Networks.** Thévenin and Norton equivalents convert with R_N = R_Th and I_N = V_Th/R_Th ([Wikipedia: Thévenin](https://en.wikipedia.org/wiki/Th%C3%A9venin%27s_theorem)). The series and parallel rules, dividers, KCL/KVL and maximum power transfer (R_L = R_Th, P_max = V_Th²/4R_Th) are standard textbook results, but no source page was fetched for them in this research ([reference](https://en.wikipedia.org/wiki/Series_and_parallel_circuits)). They differ from the scalar formulas because they take a list of values of any length. Series inductances add only when there is no mutual coupling, and the UI should say so.

**AC.** Waveform conversions must carry a "sinusoid only" tag. V_rms = V_pk/√2 ≈ 0.7071 V_pk holds only for sine waves ([Electronics Tutorials](https://www.electronics-tutorials.ws/blog/rms-voltage.html)). With a waveform selector, square and triangle waves are cheap to add:

| Waveform | Form factor (RMS / average) | Crest factor (peak / RMS) |
|---|---|---|
| Sine | ≈ 1.11 | √2 |
| Square | 1 | 1 |
| Triangle | 2/√3 ≈ 1.15 | √3 |

([Wikipedia: Form factor](https://en.wikipedia.org/wiki/Form_factor_(electronics)); [Wikipedia: Crest factor](https://en.wikipedia.org/wiki/Crest_factor)). The rest of the AC group:

- **Impedance and admittance.** Z = R + jX and Y = 1/Z = G + jB, with G = R/(R²+X²) and B = −X/(R²+X²) ([Wikipedia: Admittance](https://en.wikipedia.org/wiki/Admittance)).
- **Resonance and damping.** f₀ = 1/(2π√LC), Q = f₀/BW, and damping ζ = (R/2)√(C/L) for a series circuit. The parallel forms differ: Q = R√(C/L) ([Wikipedia: RLC circuit](https://en.wikipedia.org/wiki/RLC_circuit)).

**AC power.** S = VI* = P + jQ, |S| = √(P²+Q²), and PF = cos φ for sine waves. Power factor ranges from −1 to 1. With harmonics present, true PF = cos φ₁ / √(1 + THDᵢ²) ([Wikipedia: AC power](https://en.wikipedia.org/wiki/AC_power); [Wikipedia: Power factor](https://en.wikipedia.org/wiki/Power_factor)). Capacitor sizing for correction is **Q_c = P(tan φ₁ − tan φ₂)**. Raising 350 kW from PF 0.72 to 0.95 needs about 222 kvar ([DEV Community](https://dev.to/evgeniikonkin/the-engineering-math-behind-capacitor-sizing-for-power-factor-correction-deriving-the-kvar-formula-35hg)).

**Three-phase.**

- Wye: V_L = √3·V_ph and I_L = I_ph. Delta: I_L = √3·I_ph.
- Total power is S = 3·V_ph·I_ph*, so P = √3·V_L·I_L·cos φ.
- For equal power, Z_Δ = 3Z_Y.
- Neutral current is zero only under balanced load. Triplen harmonics can push neutral current above phase current ([Wikipedia: Three-phase](https://en.wikipedia.org/wiki/Three-phase_electric_power)).

So the app needs explicit `connection` and `balanced` inputs, and it has to sum phase by phase when the load is unbalanced.

**Trade calculators.** These depend on which standard is in use.

- **NEC voltage drop** is VD = 2·K·L·I/CM, with √3 in place of 2 for three-phase. K = 12.9 for copper and 21.2 for aluminium ([IAEI](https://iaeimagazine.org/electrical-fundamentals/voltage-drop-formulas/)). The NEC's 3%/5% limits are non-mandatory informational notes ([Mike Holt](https://www.mikeholt.com/technical-voltage-drop-calculations-part-one.php)).
- **IEC 60364-5-52 Annex G** gives 3% for lighting and 5% for other loads on a public LV supply, and 6%/8% on a private one ([Electrical Installation Guide](https://www.electrical-installation.org/enwiki/Maximum_voltage_drop)).
- **Motors.** n_s = 120f/p, slip s = (n_s − n_r)/n_s, and NEMA Design B slip is about 0.5–5% ([Wikipedia: Induction motor](https://en.wikipedia.org/wiki/Induction_motor)).
- **Transformers.** a = N_p/N_s = V_p/V_s = I_s/I_p, Z' = a²Z, and E ≈ 4.44·f·N·Φ_max ([Wikipedia: Transformer](https://en.wikipedia.org/wiki/Transformer)).

A single `standard: 'NEC' | 'IEC'` setting should switch units (AWG/kcmil or mm², hp or kW), symbols, voltage-drop formulas and default limits together. Sources disagree on which way the transformer turns ratio is defined, so store the direction explicitly.

| Group | Minimum inputs | Derived |
|---|---|---|
| Ohm/power | any 2 of V, I, R, P | other 2, G |
| Waveform | 1 value + wave shape | V_pk, V_pp, V_rms, V_avg, FF, CF |
| Reactance | f + L or C | X_L, X_C, B |
| Impedance | R, X (or \|Z\|, θ) | polar/rectangular form, Y, G, B, PF |
| Resonance | L, C (+ R) | f₀, ω₀, Q, BW, ζ |
| 1φ power | any 2 of P, Q, S, PF + V | rest, I |
| 3φ power | V_L, I_L, PF, connection | V_ph, I_ph, P, Q, S |
| PF correction | P, PF₁, PF₂ (+ f, V) | Q_c (kvar), C (µF) |
| Voltage drop | I, length, material, size, V, phases | VD, VD%, or minimum conductor size |

This table was derived from the formulas above. No source lists minimum input sets directly.

## A declarative equation graph beats hand-coded forms

The engine should know nothing about React Native. A `Param` holds id, symbol, unit, quantity type, limits and a spoken unit name for screen readers. A `Relation` lists its variables, one `solve` function per rearrangement, a LaTeX string and guard conditions. A topic such as `AC_SINGLE` is a list of params and relations plus layout hints. The solver works in a loop: find a relation with exactly one unknown, solve it, log the step, and repeat until nothing changes. It returns **underdetermined** with the missing set, or flags an **over-determined conflict** when the user's values disagree beyond a relative tolerance.

Pure propagation has one known weakness. Some problems need two relations solved at once, such as I = √(P/R) from P and R. Register those as explicit composite rearrangements (the 12 wheel formulas) or add a small Newton fallback. Multi-valued inverses need stored sign flags: cos φ loses lead/lag, and √ loses sign. Users already hit this. One reviewer of the market-leading app warns, "Just remember to set to AC or DC" ([App Store](https://apps.apple.com/us/app/id993232048)). That argues for showing AC/DC, phase count and the PF lead/lag flag on every screen, not hiding them in global settings.

The data flow follows from this design. A per-topic **Zustand** store holds `{values, source: 'user'|'derived', order}`. Derived values are recomputed through a selector and never stored. Persistence covers only inputs, settings and favourites. Zustand's `persist` middleware fits MMKV's synchronous API directly. However, react-native-mmkv v4 is built on Nitro Modules and **does not run in Expo Go** ([DEV](https://dev.to/mehdifaraji/zustand-mmkv-storage-blazing-fast-persistence-for-zustand-in-react-native-3ef1)). AsyncStorage is the simpler choice if you want to stay in Expo Go, which matters when the main build path is EAS cloud builds from a phone. Navigation is `app/(tabs)/_layout.tsx` ([Expo Router tabs](https://docs.expo.dev/router/advanced/tabs/)) with four tabs, DC, AC, three-phase and reference. Each tab holds a list → calculator Stack, and settings opens as a modal. The app needs no network, and every formula and table ships in the bundle. Every leading app pairs its calculators with offline reference tables, pinouts and formulas, so a dedicated reference tab is expected.

Numbers follow one rule: **calculate in IEEE-754 doubles in SI base units and round only for display**. The known 0.1 + 0.2 ≠ 0.3 problem ([Academind](https://academind.com/articles/floating-point-precision-and-arithmetic)) does not matter for formulas full of √3 and π, because measurement precision is far coarser than a double. Exact-decimal libraries are not needed. Compare values with relative tolerance, never `===`. Use engineering notation (exponents in multiples of 3, mapped to p through G). mathjs supports it through `format({notation:'engineering'})` ([mathjs](https://mathjs.org/docs/reference/functions/format.html)), but a 20-line formatter is enough and lighter. It must re-normalise after rounding so that 999.6 becomes "1.00 k". Engine rounding of `toPrecision` ties varies between engines ([Bugzilla 186563](https://bugzilla.mozilla.org/show_bug.cgi?id=186563)), so do not depend on it if output must match textbook rounding. Division by zero, square roots of negatives and PF outside its range should show explicit error states, not "NaN".

Testing is straightforward because the engine is pure functions. Use Jest table-driven tests that round-trip each rearrangement. Add property tests with random positive inputs and checks against textbook values: for example, 400 V line, 10 A and PF 0.8 should give P ≈ 5.54 kW. Use `jest-expo` for components.

## Skia and Reanimated draw the diagrams; KaTeX typesets the formulas

**Waveforms.** Sample `Vrms·√2·sin(ωt+φ)` into a Skia `SkPath` and drive phase or time from a Reanimated shared value. Each frame is then computed on the UI thread without a React re-render. If you want ready-made axes, ticks and gesture tooltips, **victory-native 44** (Victory Native XL) is built on the same stack: D3 for the math, Skia for drawing, Reanimated for animation. It targets 100+ FPS animation, and its `useAnimatedPath` animates a path as the data changes ([victory-native docs](https://commerce.nearform.com/open-source/victory-native/docs/animated-paths); [npm](https://registry.npmjs.org/victory-native)). It has no built-in windowing or brushing yet ([issue #251](https://www.github.com/FormidableLabs/victory-native-xl/issues/251)).

**Phasors and power triangles.** These are plain geometry and no chart library supports them. Draw them with Skia paths and animate the rotation with Reanimated.

**Simpler charts.** react-native-gifted-charts (1.4.83, about 355k downloads a week) suits static charts such as impedance against frequency. It animates with the JS-driven `Animated` API and has a React DOM twin ([GitHub](https://github.com/abhinandan-kushwaha/react-native-gifted-charts)).

**Packages to avoid.** react-native-svg-charts has not been published since April 2020 ([npm](https://registry.npmjs.org/react-native-svg-charts)). wagmi-charts is built for financial charts.

**Version check.** victory-native 44 peer-depends on the unscoped `react-native-skia` package at 2.15.5 or later but below 3.0.0. The Expo docs still recommend `@shopify/react-native-skia` 2.14.0 ([Expo Skia](https://docs.expo.dev/versions/latest/sdk/skia.md)). One blog says the package was renamed at version 3 ([ITNEXT](https://itnext.io/the-great-graphite-migration-derek-joins-fat-fighters-and-a-leaderboard-for-your-dependency-tree-f05dd1889faa)), but no primary announcement was found. Check what `npx expo install` resolves before adding victory-native.

**Meters and schematics.** No actively maintained gauge library or circuit-symbol library was found. The gauge packages are stale: react-native-speedometer dates from 2020 and @wz-mobile/rn-gauge from 2023 ([npm](https://registry.npmjs.org/@wz-mobile/rn-gauge)). Build an analog voltmeter yourself from a Skia arc, ticks and a needle animated with `withSpring`. The spring gives damping like a real moving-coil meter, and the meter uses the same stack as the waveforms. For schematics, write a small in-house set of IEC/ANSI symbols (resistor, capacitor, inductor, source, wire, node) as **react-native-svg** components. react-native-svg 15.16 gets about 13.7M downloads a week ([npm](https://registry.npmjs.org/react-native-svg)), and the same `<Path d>` strings work on the web. Represent the circuit as nodes and edges, calculate the equivalent impedance with complex.js, and draw from that data. Switch to Skia only where something has to move, such as current-flow dots or a wye/delta transformation.

**Formulas.** Most React Native math packages are effectively abandoned. react-native-math-view was last published in 2021, react-native-mathjax-svg in 2021 and react-native-mathjax in 2020 ([npm](https://registry.npmjs.org/react-native-math-view)), which is risky now that only the New Architecture is supported. The safe default is an **Expo DOM component** (`'use dom'`) that wraps `katex.renderToString`. It needs no custom native code, it runs on iOS, Android and web, and SDK 56+ ships its WebView by default ([Expo DOM components](https://docs.expo.dev/guides/dom-components/)). Each DOM component starts a WebView, so put a screen's formulas in one DOM component rather than one per equation. No published example of KaTeX inside `'use dom'` was found, so this approach is inferred, not verified against a sample. For textbook-style prose with inline math, Software Mansion's **react-native-enriched-markdown** renders LaTeX natively through the RaTeX engine ([GitHub](https://github.com/software-mansion/react-native-enriched-markdown)). It ships native code and probably needs a development build. For short formulas such as V = I·R, plain `<Text>` with Unicode (Ω, φ, √, subscripts) needs no dependency at all.

**Complex numbers.** **complex.js** is 2.7 KB gzipped with zero dependencies ([bundlephobia](https://bundlephobia.com/api/size?package=complex.js)). Its `abs()`/`arg()` give the polar form of Z = R + jX; a thin wrapper converts to degrees and prints "j". Full mathjs is about 200 KB gzipped ([bundlephobia](https://bundlephobia.com/api/size?package=mathjs)), so use it only if you need unit parsing or expression evaluation.

## Input and accessibility details matter as much as the formulas

Web calculators have settled several useful patterns:

- **Exactly two inputs.** One calculator tells the user when more or fewer than two values are given, "rather than guessing which you meant" ([W3Schools](https://www.w3schools.com/tools/tool_ohms_law.php)).
- **SI shorthand.** Jameco accepts entries like "4k7", "20mA" and "3V3" ([Jameco](https://www.jameco.com/Jameco/conversion-calculators/ohms-law-calculator.html)).
- **Sign rules.** Voltage and current may be negative to show direction, but resistance and power may not ([Pearson](https://www.pearson.com/channels/calculators/ohms-law-calculator)).
- **What to avoid.** Mouser tells users to reset after every solve ([Mouser](https://eu.mouser.com/technical-resources/conversion-calculators/ohms-law-calculator)).

The registry design improves on all of these. Each field tracks whether the user typed it or the solver derived it. The two most recent user-entered values act as locked knowns. Editing a derived field promotes it to known and demotes the oldest known. The result shows the formula with the numbers substituted ("I = V / R = 12 V / 4.7 kΩ = 2.553 mA"), and the user can copy it. This answers a direct request from reviewers of Electrical Engineering Pack to copy formulas and results into reports ([App Store](https://apps.apple.com/us/app/id505423236)).

For accessibility, React Native's `accessibilityLabel`, `accessibilityValue.text` and Android's `accessibilityLiveRegion="polite"` ([React Native docs](https://reactnative.dev/docs/accessibility)) are enough for two things. First, they make screen readers say "2.55 milliamps", generated from the registry's spoken unit names, instead of reading "mA" or "Ω" as raw symbols. Second, they announce recalculated results; debounce these so they do not fire on every keystroke. No industry colour convention for V, I, R and P exists, so a colour per quantity is a design choice. Always show the symbol and label next to the colour, use a colour-blind-safe palette, and check contrast in both light and dark mode.

## Conclusion

The difficult part of this app is not drawing. Skia, react-native-svg and KaTeX in a DOM component cover every visual it needs. The difficult part is **encoding conditions**: each formula holds only under assumptions such as sine waves, balanced loads, no coupling, a given lead/lag direction or a given standard. An app that stores those assumptions as data next to each relation can show, check and explain them. Fixed-direction calculator forms leave them implicit, and the established players have not solved this. That makes the declarative solver both the cleanest architecture and the product's distinguishing feature.

Two practical points follow. The project folder is named for Vite but contains no code yet, so nothing has to be preserved. Even so, writing the engine as dependency-free TypeScript in a shared `packages/core` keeps a Vite web build possible. Expo Router can also build for web itself through react-native-web ([npm](https://registry.npmjs.org/react-native-web)), so a separate Vite app is optional. Finally, the stated limits of this research matter for correctness. Several standard textbook relations were not checked against a source page in this research: series/parallel rules, reactance, time constants, kWh conversion and C = Q_c/(2πfV²). The same is true of exact IEC symbols and current NEC section numbers. Check all of these, and the Skia package naming, before release.
