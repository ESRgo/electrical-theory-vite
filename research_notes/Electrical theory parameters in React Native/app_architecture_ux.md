# App Architecture and UX Patterns for a React Native Electrical Theory Calculator (DC, AC, Three-Phase)

## Which electrical calculator and reference apps exist, what do they offer, and what do users praise or complain about?

### Takeaway
The market leaders are broad "toolbox" apps (Electrical Calculations by Ettore Gallina, Electrodoc formerly ElectroDroid, Electrical Engineering Pack) that bundle many single-purpose calculators with reference tables and pinouts. A freemium model (ads plus a PRO unlock) is the norm. Users praise breadth, quick reference and responsive support. Complaints cluster around too-limited scope or components (EveryCircuit), cost for students, and mode confusion (AC versus DC).

### Cited Findings
- **Electrical Calculations (Egal Net di Ettore Gallina):** It offers "over 200" calculations, tables, formulas and pinouts, produces printable PDF reports, and follows the IEC, CEI, NEC and CEC standards. It runs on iPhone, iPad and Mac, in English plus 51 other languages — [App Store](https://apps.apple.com/us/app/id993232048)
- Its categories:
  - cable sizing with protective-device coordination, voltage drop, maximum cable length, conduit sizing
  - voltage, current and power (active, reactive, apparent), power factor and its correction
  - short-circuit current, earthing systems, RCD coordination
  - motors (current, slip, torque, star-delta)
  - electronics (resistor and SMD codes, voltage dividers, LED resistors)
  - conversions (AWG, SWG, delta-star)
  - reference tables (tripping curves, TT/TN/IT, IP/NEMA ratings, SI prefixes)
  - pinouts

  — [App Store](https://apps.apple.com/us/app/id993232048)
- **Electrical Calculations pricing and rating:** The app is free with ads. PRO costs $3.99 for 3 months, $7.49 a year or $44.99 for life. It is rated 4.6 out of 5 from about 128 ratings. Regional listings show different version numbers and prices — [App Store](https://apps.apple.com/us/app/id993232048); [App Store CA](https://apps.apple.com/ca/app/id993232048?l=en-ca)
- **Electrical Calculations reviews:**
  - "I use this app almost daily for conductor and breaker/fuse sizing" (a US electrical engineer, who also praised responsive tech support).
  - "Plug n play! Easy to use! Just remember to set to AC or DC." This shows that a global AC/DC mode is a known stumbling point.
  - "Good app, useful for quick reference."

  — [App Store](https://apps.apple.com/us/app/id993232048)
- **ElectroDroid, renamed Electrodoc** (package `it.android.demi.elettronica`): It covers resistors, capacitors, inductors, diodes, transistors, op-amps and logic gates. It has a 3–6 band resistor colour-code decoder with inverse lookup, voltage divider and voltage drop calculators, and pinouts. The free version has ads, and Pro removes ads and adds calculators and pinouts — [AppBrain](https://www.appbrain.com/app/electrodoc-electronics-tools/it.android.demi.elettronica); [AppFollow](https://apps.appfollow.io/android/electrodoc-electronics-in-your-hand/it.android.demi.elettronica?country=az); [Hackaday](https://hackaday.com/tag/electrodroid)
- **Electrodoc user feedback:** Reviews are short and positive ("Very handy", "Very good app"), but one says "The basic version is just that: basic" — [android-stats](https://android-stats.com/d/it.android.demi.elettronica); [AppBrain](https://www.appbrain.com/app/it.android.demi.elettronica)
- **Electrical Engineering Pack (iOS):** It is a paid app (about $4.99) with "62 Calculators & 16 Converters". Reviewers asked for a resistor colour-band converter and for a way to copy formulas and results into reports, and the developer promised the latter — [App Store](https://apps.apple.com/us/app/id505423236)
- **EveryCircuit (simulator, not a calculator):**
  - Praised for its educational value and real-time visualisation.
  - Complaints: the component library is too small (users ask for motors, relays and phototransistors), parallel batteries are flagged as a short circuit, the web version is buggy, premium is too expensive for students, and the shared circuit library fills with spam. Much of this comes from an AI-generated review aggregator and is anecdotal.

  — [App Store](https://apps.apple.com/app/id797157761); [Marlvel review analysis](https://marlvel.ai/apps/everycircuit/reviews)
- **Southwire:**
  - Its mobile offering is a set of single-purpose apps, not one toolbox: Voltage Drop Calc, SIMpull 600V Calculator, Building Wire Selector, Conversion Calculator and Partial Reel Calculator.
  - Voltage Drop Calc sizes wire to a voltage-drop limit, limited by NEC ampacity, or calculates the drop for a given conductor run.
  - The web Re3 calculator accepts AWG and kcmil only.

  — [Southwire apps](https://www.southwire.com/apps); [App Store](https://apps.apple.com/us/app/southwire-voltage-drop-calc/id440338420); [Southwire web calc](https://www.southwire.com/calculator-vdrop)
- **Other Ohm's-law apps:**
  - Ohms Law Calc. advertises "Formula & Multiple Units" and adds voltage drop.
  - Ohmly bundles Ohm's law, resistor and SMD codes, voltage drop, wire gauge, impedance and a 555 timer.

  — [Ohms Law Calc.](https://apps.apple.com/us/app/ohms-law-calc/id491898006); [Ohmly](https://apps.apple.com/app/id6447774551)

### Inferences
- Breadth plus offline reference is what wins. Every leading app combines calculators with static reference content (tables, pinouts, formulas), which argues for a "Reference" tab next to the DC, AC and three-phase tabs.
- Explicit context (AC versus DC, single-phase versus three-phase, the standard in use) needs to be visible on each screen. Gallina's reviewer warning suggests a hidden global mode causes errors.
- Export and share (PDF, copying the formula and result) is a repeated request and a differentiator.
- None of the leaders is a "solve any parameter from any known set" engine. They are many fixed-direction forms, which leaves a gap for a declarative, multi-directional solver.

### Gaps
- Google Play review text and ratings for Electrodoc could not be retrieved, because the Play page rendered no content to the fetcher. Download counts and ratings are therefore unverified.
- No App Store or Play listing named "Southwire Toolbox" was found, only separate Southwire apps.
- No verified large-scale review sentiment analysis exists. The EveryCircuit complaint themes come partly from an AI aggregator.

## UX patterns for multi-parameter solvers (any two known values, locking, live recalculation, unit pickers, formula display, invalid input)

### Takeaway
The established pattern is the Ohm's-law or "PIE" wheel: four quantities (V, I, R, P) and 12 formula rearrangements, where any two known values determine the other two. Good web calculators enforce exactly two inputs with clear messages, accept SI-prefix suffixes such as "4k7" and "20mA", and show which formula they used. No source documents an industry colour convention for the quadrants.

### Cited Findings
- The wheel puts V (or E), I, R and P in four segments and shows all 12 rearrangements. You pick the unknown in the centre and use the formula for your two known values — [engineerfix](https://engineerfix.com/the-ohms-law-and-pir-wheel/); [Mike Holt PDF](https://www.mikeholt.com/files/PDF/22_Theory_29.3.pdf); [Inch Calculator](https://inchcalculator.com/ohms-law-calculator)
- Wheel formulas assume a power factor of 1, which matters for AC — [Inch Calculator](https://inchcalculator.com/ohms-law-calculator)
- **Exactly-two enforcement:** One calculator tells the user when more or fewer than two values are given, "rather than guessing which you meant". Others ask the user to pick which two values are known — [W3Schools tool](https://www.w3schools.com/tools/tool_ohms_law.php); [Pearson](https://www.pearson.com/channels/calculators/ohms-law-calculator)
- **Formula display:** The W3Schools tool shows which formula was used next to the results — [W3Schools](https://www.w3schools.com/tools/tool_ohms_law.php)
- **SI-suffix input:** Jameco accepts "20mA", "4k7" and "3V3" style entries. Pearson uses unit dropdowns and converts everything to base units internally — [Jameco](https://www.jameco.com/Jameco/conversion-calculators/ohms-law-calculator.html); [Pearson](https://www.pearson.com/channels/calculators/ohms-law-calculator)
- **Sign validation:** Voltage and current may be negative to show direction, but resistance and power may not. Pearson also adds a resistor power-rating check and suggests a cross-check: solve the third value and compare it with a measured one — [Pearson](https://www.pearson.com/channels/calculators/ohms-law-calculator)
- **Reset between solves:** Mouser tells users to reset the calculator after each use to solve a different combination. This is a weaker UX, because state does not track which values the user typed — [Mouser](https://eu.mouser.com/technical-resources/conversion-calculators/ohms-law-calculator)

### Inferences
These are recommended patterns, synthesised rather than sourced:
- **Track where each value came from.** Mark every field as user-entered or derived. The most recent two user-entered fields act as "locked" knowns, derived fields are visibly styled (italic or muted, with a "calculated" badge), and editing a derived field promotes it to known and demotes the oldest known (an LRU of knowns). This avoids Mouser's "reset" problem.
- **Recalculate live, with debounce.** Recompute on each change once the system is fully determined. If it is underdetermined, show "Enter one more value" and highlight candidate fields. If it is over-determined, offer a consistency check (show the residual) instead of silently overwriting values.
- **Combine a free-text parser with a prefix chip.** Accept "4k7", "2.2µ" and "1e-3", and show a tappable SI-prefix chip (p n µ m – k M G) per field. Normalise to SI base units internally.
- **Show the formula and substituted values.** Display "I = V / R = 12 V / 4.7 kΩ = 2.553 mA". This directly answers the Electrical Engineering Pack request to copy formulas into reports.
- **Make context explicit for AC and three-phase.** Show power-factor (cos φ) and line-versus-phase selectors inline on each screen rather than as a global setting.

### Gaps
- No published UX research or case study on multi-directional engineering solver interfaces was found. These recommendations are synthesised from calculator implementations.
- No documented colour convention for V, I, R and P was found in wheel references. Any palette is a design choice and needs a text or label backup, not colour alone.

## Architecture: declarative model vs hard-coded screens, constraint solving, state management, Expo Router navigation, offline-first, testing with Jest

### Takeaway
Use a pure TypeScript calculation engine, kept separate from React Native. It holds a declarative registry of parameters (id, symbol, SI unit, domain constraints) and relations, where each relation lists solvable rearrangements. A small fixed-point "equation graph" propagator derives unknowns. Screens are generated from topic definitions. Use Zustand, optionally persisted to MMKV, for inputs and settings, Expo Router `(tabs)` for DC, AC, three-phase and reference, and Jest for the engine. No existing open-source React or React Native electrical toolkit was found to build on.

### Cited Findings
- **Expo Router tabs:**
  - A `(tabs)` directory tells Expo Router to use the `Tabs` layout. `app/(tabs)/_layout.tsx` renders `<Tabs>` with a `<Tabs.Screen name="index" …>` per file.
  - `screenOptions` applies to every tab and per-screen `options` to one. Options include `tabBarIcon`, `tabBarBadge` and `tabBarHideOnKeyboard`.
  - `href: null` hides a route from the tab bar.
  - From SDK 56, JavaScript tabs are bundled with Expo Router, and a separate "native tabs" option uses the platform tab bar.

  — [Expo docs: Tabs](https://docs.expo.dev/router/advanced/tabs/)
- **Zustand with MMKV:**
  - Zustand's `persist` middleware takes a `StateStorage` adapter that maps to MMKV's synchronous get, set and delete, so no promise wrapper is needed.
  - react-native-mmkv v4 is built on Nitro Modules, needs React Native 0.76 or later, and does not work in Expo Go, so it needs a development build or `expo prebuild`.
  - The speed claims (roughly 25–30x faster than AsyncStorage) come from author benchmarks and are unverified.

  — [DEV: zustand-mmkv](https://dev.to/mehdifaraji/zustand-mmkv-storage-blazing-fast-persistence-for-zustand-in-react-native-3ef1); [React Native Relay (UK)](https://reactnativerelay.com/uk/article/mmkv-react-native-2026-shvydke-skhovyshche-shyfruvannia-zustand); [zustand discussion #2411, persist with Expo Go](https://www.github.com/pmndrs/zustand/discussions/2411)
- **State management in 2026:** Guides in the React Native community recommend Zustand for client state, Jotai as an atom-based alternative, and TanStack Query only for server state. A calculator app has no server state — [React Native Relay](https://reactnativerelay.com/article/modern-state-management-react-native-zustand-tanstack-query); [DEV 2026 comparison](https://dev.to/famitha_ma_b9c13ab1d324e/zustand-vs-redux-vs-jotai-react-native-state-management-in-2026-2703)
- **Open-source prior art is thin:**
  - "Electrical Calculator" is a stateless, client-side SvelteKit static site.
  - gluschenko/electrical-kit is MIT-licensed but dates from 2014–2015.
  - PowerLab is a TypeScript client-side engineering workbench focused on clean-energy systems.
  - No React Native project with DC, AC and three-phase coverage was found.

  — [electrical-calculator.vercel.app](https://electrical-calculator.vercel.app/); [electrical-kit](https://awesome.ecosyste.ms/projects/github.com%2Fgluschenko%2Felectrical-kit); [PowerLab](https://sourceforge.net/p/powerlab/)
- **Three-phase relations:** Balanced three-phase systems use S = 3·V_ph·I_ph (equivalently √3·V_L·I_L) — [DEV: why √3](https://dev.to/01888927bd0e8aa92caca/three-phase-power-why-that-sqrt3-keeps-showing-up-4gn); [Omni](https://omnicalculator.com/physics/three-phase)

### Inferences
This is the proposed architecture, synthesised rather than sourced.

- **Engine package** (`src/engine`, pure TypeScript with no React Native imports, so the same code runs in this Vite web project and in Expo):
  - `Param`: `{ id: 'V', symbol: 'V', name: 'Voltage', unit: 'V', quantity: 'voltage', min?: 0, complex?: boolean, a11yUnit: 'volts' }`
  - `Relation`: `{ id: 'ohm', vars: ['V','I','R'], solve: { V: ({I,R}) => I*R, I: ({V,R}) => V/R, R: ({V,I}) => V/I }, latex: 'V = I R', guards }`
  - Topics such as `DC_OHM`, `AC_SINGLE` and `THREE_PHASE` are lists of params and relations, plus UI hints (field order and grouping).
  - The solver repeatedly finds a relation with exactly one unknown and solves it (fixed-point propagation). It records a derivation trace for the "formula used" view, returns `underdetermined` with the missing set, and detects over-determination conflicts by comparing values within a tolerance.
  - V, I, R and P are coupled by two independent relations (V=IR and P=VI), so any two known values determine the rest. Propagation alone cannot solve cases that need two relations at once, such as P and R → I = √(P/R). Add these as explicit composite rearrangements (the 12 wheel formulas) or use a small Newton fallback.
  - Complex AC (impedance Z = R + jX, phasors) needs a minimal complex-number type in the engine, or mathjs complex. Keep the three-phase star and delta (Y and Δ) line and phase conversions as separate relations.
- **Generated UI:** `<SolverScreen topic={AC_SINGLE}/>` renders fields from the registry. Hard-coded screens are only for reference content and visualisations such as the phasor diagram and the power triangle.
- **State:** Use one Zustand store per topic: `{ values: Record<id, number>, source: Record<id,'user'|'derived'>, order: id[] }`. Derived values are computed with a selector or `useMemo` that calls the engine, and are never stored. Persist only user inputs, settings (theme, notation, significant figures, US or IEC symbols) and favourites. AsyncStorage is enough if you want to stay in Expo Go. MMKV needs a dev build, which can be awkward on Termux, where EAS cloud builds are the realistic path. That Termux point is an inference.
- **Navigation:** `app/(tabs)/_layout.tsx` holds four tabs: `dc`, `ac`, `three-phase` and `reference`. Each tab is a nested Stack (list → calculator detail), and settings is a modal route.
- **Offline-first:** The app needs no network at all. Bundle the formulas and reference tables as JSON or TypeScript modules.
- **Testing:**
  - Jest table-driven tests per relation that check each rearrangement round-trips (solve V from I,R, then I from V,R).
  - Property tests with random positive inputs to check consistency within a relative tolerance.
  - Known textbook values, for example 400 V line, 10 A and cos φ 0.8 give P ≈ 5.54 kW.
  - Error cases: R=0, negative R or P, and underdetermined input.
  - `jest-expo` for component tests.

### Gaps
- Official Zustand and react-native-mmkv docs were not fetched. The version and Expo Go details come from third-party 2026 blogs.
- The Expo Router "native tabs" API status (stable or unstable) in the latest SDK was not confirmed.
- No benchmark or case study was found comparing a declarative engine with hard-coded screens in calculator apps.

## Accessibility and readability: large numerals, dark mode, colour-coding for V/I/R/P, screen-reader labels for units

### Takeaway
React Native provides `accessibilityLabel`, `accessibilityValue.text` and Android's `accessibilityLiveRegion`, which are enough to speak "2.55 milliamps" instead of "2.55 mA" and to announce recalculated results politely. No standard colour convention for V, I, R and P exists, so colour must be supplementary.

### Cited Findings
- **`accessibilityLabel`:** It overrides the spoken text. The default is the concatenated child `Text` — [React Native docs](https://reactnative.dev/docs/accessibility)
- **`accessibilityHint`:** It is always read by TalkBack on Android, but on iOS only if hints are enabled — [React Native docs](https://reactnative.dev/docs/accessibility)
- **`accessibilityLiveRegion`:** On Android, `polite` announces changes when speech is idle and `assertive` interrupts. It is the documented way to announce dynamically updated content — [React Native docs](https://reactnative.dev/docs/accessibility)
- **`accessibilityValue`:** `{ text }` overrides the numeric min, max and now values, which makes it usable for speaking a value with its unit (for example `'42 percent'`) — [React Native docs](https://reactnative.dev/docs/accessibility)
- **Colour:** Wheel and PIE-chart references describe the structure but give no colour scheme — [engineerfix](https://engineerfix.com/the-ohms-law-and-pir-wheel/); [Mike Holt PDF](https://www.mikeholt.com/files/PDF/22_Theory_29.3.pdf)

### Inferences
- **Speakable units:** Generate labels from the registry, combining the value, the prefix word and the unit word (for example "4.7 kilo-ohms" or "two point five five milliamps"). Never let TalkBack read "Ω" or "µ" raw.
- **Announcing results:** Put the results panel in `accessibilityLiveRegion="polite"`, debounced so that each keystroke does not trigger an announcement.
- **Text sizing:** Use large tabular numerals (`fontVariant: ['tabular-nums']`) for results, respect system font scaling, and cap the multiplier only where layout would break.
- **Dark mode:** Use `useColorScheme()` with an Expo `app.json` `userInterfaceStyle: "automatic"`.
- **Colour coding:** Assign a consistent hue per quantity, keep the symbol letter and label always visible, check WCAG contrast in both themes, and keep the palette colour-blind safe. These are design choices, not industry standards.

### Gaps
- iOS live announcements (`AccessibilityInfo.announceForAccessibility`) and the font-scaling props were not covered on the fetched page.
- No electrical-industry or textbook standard for V, I, R and P colours was found. Wire colour codes (NEC and IEC conductor colours) are a different matter and should not be confused with this.

## Precision and correctness: floating-point handling, significant figures, engineering notation

### Takeaway
Calculate in IEEE-754 doubles in SI base units and round only for display. Format with significant figures in engineering notation (exponents in multiples of 3, mapped to SI prefixes). mathjs `format({notation:'engineering', precision})` does this. A small custom formatter is lighter for React Native.

### Cited Findings
- **The cause:** JavaScript uses IEEE-754 binary floating point, so 0.1 + 0.2 ≠ 0.3. The common advice is to keep calculations exact and round only for display — [Academind](https://academind.com/articles/floating-point-precision-and-arithmetic); [flaviocopes](https://flaviocopes.com/javascript-decimal-arithmetics/)
- **`toPrecision` and `toFixed`:** `toPrecision` sets total significant digits and `toFixed` sets decimal places. Both return strings — [DEV: rounding](https://dev.to/jpinho/exponential-elegance-rounding-numbers-in-js-1gdo); [tutorialspoint](https://www.tutorialspoint.com/how-to-deal-with-floating-point-number-precision-in-javascript)
- **Rounding ties:** An open Mozilla bug reports that `toPrecision` tie-rounding differs from "round half away from zero" and differs between engines. This matters if output must match textbook rounding — [Bugzilla 186563](https://bugzilla.mozilla.org/show_bug.cgi?id=186563)
- **mathjs `format`:**
  - It supports `notation: 'engineering'`, which always uses an exponent that is a multiple of 3. `precision` is the number of significant digits (0–16 for numbers), for example `format(12400,{notation:'engineering'})` → `'12.400e+3'`.
  - mathjs units pick a best-fitting SI prefix in `unit.format`.
  - Past releases fixed engineering-notation bugs, so pin a recent version.

  — [mathjs format docs](https://mathjs.org/docs/reference/functions/format.html); [mathjs units docs](https://mathjs.org/docs/datatypes/units.html)
- **Decimal arithmetic libraries:** big.js is suggested where exact decimal arithmetic is needed — [flaviocopes](https://flaviocopes.com/javascript-decimal-arithmetics/)

### Inferences
- Exact decimals are unnecessary for physics formulas involving √3, π and √. Doubles give about 15–16 significant digits, far more than measurement precision. Use doubles, compare with relative tolerance (for example `|a-b| <= 1e-9·max(|a|,|b|)`) in tests and conflict detection, and never use `===`.
- **Display pipeline:** Take the SI value, compute exponent3 = floor(log10(|x|)/3)·3, clamp it to the supported prefixes (p to G or T), take the mantissa, round to N significant figures (default 3–4, user-configurable), and render "2.55 mA". Handle the rollover case where 999.6 rounds to "1.00 k" by re-normalising after rounding.
- Store the full-precision value and expose a "copy full precision" action.
- Guard edge cases with explicit error states instead of displaying "Infinity" or "NaN":
  - division by zero (R=0)
  - √ of negatives
  - cos φ outside the range 0–1
  - power factor of 0 when solving apparent power
- Show significant figures according to input precision as an optional setting, because users often enter 2–3 significant figures.

### Gaps
- No source compared mathjs bundle size and React Native (Hermes) performance with a custom formatter. Check mathjs tree-shaking (for example `mathjs/number` or a factory functions import) before adopting it.
- No authoritative guidance specific to engineering calculators was found on whether to propagate significant figures from the inputs.
