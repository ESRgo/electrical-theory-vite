# React Native Libraries for Visualising Electrical Theory Parameters (as of December 2026)

Method note: version numbers, publish dates, peer dependencies and weekly downloads were pulled directly from the npm registry API (`registry.npmjs.org/<pkg>` and `api.npmjs.org/downloads/point/last-week/<pkg>`) on 2026-12-03 (download window 2026-11-26 to 2026-12-02). Bundle sizes come from the bundlephobia API. Registry links are given as sources for those figures.

Platform context (applies to every recommendation below):
- Expo SDK 55 dropped the Legacy Architecture. SDK 54 was the last release to support it, and `newArchEnabled` was removed from app.json. — [Expo SDK 55 changelog](https://expo.dev/changelog/sdk-55); [Expo New Architecture guide](https://docs.expo.dev/guides/new-architecture)
- From React Native 0.82 onward, the New Architecture is always on and cannot be disabled. SDK 55 ships React Native 0.83. — [Expo New Architecture guide](https://docs.expo.dev/guides/new-architecture); [Expo SDK 55 changelog](https://expo.dev/changelog/sdk-55)
- Reanimated v4 supports only the New Architecture. — [Upgrading to SDK 55](https://expo.dev/blog/upgrading-to-sdk-55)
- Current releases: `expo` 58.1.1 (published 2026-12-02) and `expo-router` 58.0.34 (2026-12-02, about 12.0M downloads a week). — [npm: expo](https://registry.npmjs.org/expo); [npm: expo-router](https://registry.npmjs.org/expo-router)
- `react-native-reanimated` 4.8.0 (2026-11-19, about 14.6M downloads a week). `react-native-worklets` 0.14.1 (2026-12-01) declares a peer range of `react-native` 0.87–0.89. — [npm: react-native-reanimated](https://registry.npmjs.org/react-native-reanimated); [npm: react-native-worklets](https://registry.npmjs.org/react-native-worklets)
- Because the legacy architecture is gone in SDK 55+, a library that is unmaintained and has native code is a real risk. Pure-JS libraries, and libraries built only on react-native-svg, Skia or a WebView, avoid most of that risk.

## Charts and graphs for waveforms, phasor diagrams and power triangles (victory-native vs gifted-charts vs svg-charts vs wagmi-charts vs custom Skia)

### Takeaway
For real-time animated sine waves, the best choices are victory-native (v44, the "XL" rewrite built on Skia, D3 and Reanimated) or custom drawing with Skia and Reanimated. Phasor diagrams and power triangles are not standard chart types in any library, so draw them yourself with Skia (or react-native-svg). Use react-native-gifted-charts for simple static or lightly animated SVG charts. Avoid react-native-svg-charts: it is abandoned. wagmi-charts is built for finance and is a poor fit.

### Cited Findings
**victory-native (Victory Native XL)**
- Latest version 44.0.0, published 2026-12-01, about 697k downloads a week. Peer deps: `react >=19.0`, `react-native >=0.79`, `react-native-skia >=2.15.5 <3.0.0`, `react-native-worklets >=0.7.0`, `react-native-reanimated >=4.1.7 <5.0.0`, `react-native-gesture-handler >=2.0.0 <4.0.0`. — [npm registry: victory-native](https://registry.npmjs.org/victory-native)
- The README lists React 19+, React Native 0.79+ with the New Architecture, Skia 2.x, Reanimated 4.x and Worklets 0.7+. The repo has about 1.2k stars, and Nearform says it is "actively working on this project". — [GitHub: FormidableLabs/victory-native-xl](https://github.com/FormidableLabs/victory-native-xl)
- Uses D3 for the math, Skia for rendering and Reanimated for animation. It targets 100+ FPS animation, even on low-end devices. — [Victory Native XL docs search](https://docsearch.algolia.com/mcp/docs/repo/formidablelabs/victory-native-xl); [Getting started](https://commerce.nearform.com/open-source/victory-native/getting-started)
- The `useAnimatedPath` hook takes a Skia `SkPath` and returns a Reanimated derived value that animates when the path's points change. This is the mechanism for animating a waveform as its data updates. — [Animated paths docs](https://commerce.nearform.com/open-source/victory-native/docs/animated-paths)
- The maintainers demoed an Apple Stocks-style chart with more than 1,000 data points and exposed gesture state as Reanimated shared values. — [Victory Native turns 40](https://commerce.nearform.com/blog/2023/victory-native-turns-40)
- Limitation: a maintainer said windowing and brushing are not built in yet, though they are on the roadmap. — [victory-native-xl issue #251](https://www.github.com/FormidableLabs/victory-native-xl/issues/251)

**react-native-gifted-charts**
- Latest version 1.4.83, published 2026-11-17, about 355k downloads a week. Peer deps: `react-native-svg`, plus `expo-linear-gradient` or `react-native-linear-gradient`. — [npm registry: react-native-gifted-charts](https://registry.npmjs.org/react-native-gifted-charts)
- Supports Expo (`npx expo install react-native-gifted-charts react-native-svg`). The gradient package is needed only on React Native below 0.87. A web counterpart, `react-gifted-charts`, lets the same chart code run in React DOM. — [GitHub: react-native-gifted-charts](https://github.com/abhinandan-kushwaha/react-native-gifted-charts)
- Chart types: bar (including horizontal and stacked), line and area, pie and donut, population pyramid, radar, bubble and scatter, candlestick, and combined bar plus line. Animations use React Native's built-in `Animated` API, not Reanimated. The README does not mention the New Architecture. The repo has about 1.4k stars. — [GitHub: react-native-gifted-charts](https://github.com/abhinandan-kushwaha/react-native-gifted-charts)

**react-native-svg-charts (abandoned)**
- Latest version 5.4.0 was published 2020-04-14, and the package metadata was last modified 2022-05-14. It still gets about 112k downloads a week, almost certainly from legacy installs. — [npm registry: react-native-svg-charts](https://registry.npmjs.org/react-native-svg-charts)

**react-native-wagmi-charts**
- Latest version 3.0.1, published 2026-09-04, about 64k downloads a week. Peer deps: `react-native-reanimated`, `react-native-gesture-handler`, `react-native-svg`. — [npm registry: react-native-wagmi-charts](https://registry.npmjs.org/react-native-wagmi-charts)

**react-native-graph (Margelo)**
- A Skia-powered, high-performance line graph with an `animated` prop that animates between data changes. — [react-native-graph docs](https://docsearch.algolia.com/mcp/docs/repo/margelo/react-native-graph)
- Version 1.4.0, published 2026-08-24, with a peer dependency on `react-native-reanimated`. — [npm registry: react-native-graph](https://registry.npmjs.org/react-native-graph)

**Skia itself (custom drawing)**
- `@shopify/react-native-skia` latest is 2.14.0, and there are about 2.5M downloads a week. Peer deps: `react >=19`, `react-native >=0.78`, `react-native-worklets >=0.7.0`, `react-native-reanimated >=4.0.0`. — [npm registry: @shopify/react-native-skia](https://registry.npmjs.org/@shopify/react-native-skia)
- A new unscoped package, `react-native-skia`, is at 3.14.0 (published 2026-12-03, about 300k downloads a week). It depends on `canvaskit-wasm` and has an unpacked size of about 12 MB. — [npm registry: react-native-skia](https://registry.npmjs.org/react-native-skia)
- An ITNEXT post says "Version 3 is published as react-native-skia, while @shopify/react-native-skia stops at 2.14," and that the drawing API is unchanged, so apps mostly need to rename imports. — [ITNEXT: The Great Graphite Migration](https://itnext.io/the-great-graphite-migration-derek-joins-fat-fighters-and-a-leaderboard-for-your-dependency-tree-f05dd1889faa)
  - This conflicts with Expo's latest SDK docs, which still list `@shopify/react-native-skia` with recommended version 2.14.0. Those docs list support for Android, iOS, tvOS, Web (CanvasKit loading required) and Expo Go. — [Expo docs: Skia](https://docs.expo.dev/versions/latest/sdk/skia.md)
  - victory-native 44's peer range `react-native-skia >=2.15.5 <3.0.0` names the unscoped package, at a version above the last scoped release. That supports the rename claim. — [npm registry: victory-native](https://registry.npmjs.org/victory-native)

### Inferences
- **Animated sine waves, RMS vs peak, phase shift:** draw the paths in Skia (for example, build an `SkPath` from `Vrms·√2·sin(ωt+φ)` sampled across the width) and drive phase or time from a Reanimated shared value via `useFrameCallback` or `useDerivedValue`. All the math then runs on the UI thread with no React re-render on each frame. victory-native fits when you want axes, ticks and gesture tooltips without writing them yourself. Because it sits on the same Skia and Reanimated stack, mixing the two is cheap.
- **Phasor diagrams** (rotating arrows) and **power triangles** (P, Q and S as a right triangle) are plain geometry. Skia `Path`/`Line` plus Reanimated rotation, or react-native-svg `<Line>`/`<Polygon>`, is simpler than bending a chart library to the job.
- gifted-charts uses the JS-driven `Animated` API and re-renders SVG, so it is probably less suited to 60 FPS continuous waveform animation. It is fine for static comparison charts, such as a bar chart of the impedance of R, L and C against frequency. This is an inference: no benchmark was found.
- Version alignment matters: victory-native 44 expects the unscoped `react-native-skia`, while Expo SDK docs recommend `@shopify/react-native-skia` 2.14.0. Check which Skia package your Expo SDK's `npx expo install` resolves before adding victory-native.

### Gaps
- No 2025–2026 benchmark directly comparing these libraries on real-time streaming waveforms was found.
- No primary announcement from Shopify or the maintainer of the Skia package rename was found. The evidence is npm data plus one blog post.
- Web support for victory-native XL was not confirmed. It depends on Skia web through CanvasKit.

## Drawing circuit schematics and diagrams (resistors, series/parallel networks, wye/delta)

### Takeaway
No maintained React Native schematic or circuit-symbol component library turned up. Build a small in-house symbol set (resistor, capacitor, inductor, source, wire and node) as react-native-svg components, or as Skia paths if they need to animate (current flow, highlighting).

### Cited Findings
- `react-native-svg` 15.16.2 was published 2026-11-30 and gets about 13.7M downloads a week. It is the de facto SVG layer that gifted-charts, wagmi-charts and the MathJax-SVG renderers depend on. — [npm registry: react-native-svg](https://registry.npmjs.org/react-native-svg); [npm registry: react-native-gifted-charts](https://registry.npmjs.org/react-native-gifted-charts)
- Expo lists Skia support for Android, iOS, tvOS, Web and Expo Go. — [Expo docs: Skia](https://docs.expo.dev/versions/latest/sdk/skia.md)

### Inferences
- react-native-svg is the most portable option. The same `<Path d=...>` strings work in React DOM and Vite, which helps if code is shared with a web build. Standard IEC/ANSI symbol path data can be authored once as SVG and reused.
- Use Skia when diagrams need animation, such as moving "electron" dots along wires, or fading values on a wye/delta transformation.
- Model the network as data (nodes and edges with a component type and value), compute equivalent impedance with complex.js, and render from that model. This keeps the UI renderer-agnostic.

### Gaps
- No React Native library for circuit or schematic symbols was found, and no dedicated search confirmed that none exists. Web-only options such as circuit-diagram JS libraries were not evaluated for React Native.

## Rendering math equations and formulas

### Takeaway
Most of the classic React Native math packages (react-native-math-view, react-native-mathjax-svg, react-native-mathjax) have not been published since 2020–2021. Treat them as abandoned and risky on the New Architecture. The safest Expo-compatible routes in 2026 are:
1. KaTeX in an Expo DOM component (`'use dom'`), or react-native-katex (WebView). These are fully Expo and New Architecture compatible, with no custom native code.
2. Software Mansion's react-native-enriched-markdown, which renders LaTeX natively without a WebView, using the RaTeX engine.

### Cited Findings
- `react-native-math-view` 3.9.5 was last published 2021-08-28 (about 10.7k downloads a week). — [npm registry: react-native-math-view](https://registry.npmjs.org/react-native-math-view)
- `react-native-mathjax-svg` 0.9.9 was last published 2021-06-30. — [npm registry: react-native-mathjax-svg](https://registry.npmjs.org/react-native-mathjax-svg)
- `react-native-mathjax` 2.1.2 was last published 2020-10-30 (about 760 downloads a week). — [npm registry: react-native-mathjax](https://registry.npmjs.org/react-native-mathjax)
- `react-native-katex` 1.3.0 was published 2025-01-31 (about 1.7k downloads a week). It depends on `react-native-webview` and has peer deps `react >=16` and `react-native`. — [npm registry: react-native-katex](https://registry.npmjs.org/react-native-katex)
- A forum report says react-native-katex and similar libraries throw a `requireNativeComponent` error on web builds. — [Expo forums thread](https://forums.expo.io/t/how-can-you-create-math-equations-similar-to-latex-with-expo/40574)
- `react-native-mathjax-text-svg` 1.0.14 was last published 2023-11-30. It converts TeX to SVG, needs react-native-svg, and only accepts inline math. — [npm registry](https://registry.npmjs.org/react-native-mathjax-text-svg); [GitHub](https://github.com/oguzhankurumm/react-native-mathjax-text-svg)
- `react-native-webview` 14.0.1 (about 8.3M downloads a week) is actively maintained. — [npm registry: react-native-webview](https://registry.npmjs.org/react-native-webview)
- `katex` 0.19.1 gets about 45.7M downloads a week. — [npm registry: katex](https://registry.npmjs.org/katex)
- **Expo DOM components:** the `'use dom'` directive renders React DOM components inside native apps. SDK 56+ uses `@expo/dom-webview` by default, with no extra install. SDK 55 and earlier default to react-native-webview. — [Expo docs: DOM components](https://docs.expo.dev/guides/dom-components/); [The magic of Expo DOM components](https://expo.dev/blog/the-magic-of-expo-dom-components)
- **react-native-enriched-markdown** (Software Mansion) is a multiplatform Markdown renderer for iOS, Android, macOS and Web. It supports block and inline math "powered by RaTeX", a native KaTeX-compatible engine, and has about 1.4k stars. — [GitHub: software-mansion/react-native-enriched-markdown](https://github.com/software-mansion/react-native-enriched-markdown)
  - Search snippets of the README say it requires the New Architecture (Fabric) on native, and that the web renderer uses the optional `katex` peer dependency. I could not fetch the LATEX_MATH.md file directly (404), so these details are unverified. — [enriched-markdown LATEX_MATH.md (as indexed)](https://raw.githubusercontent.com/software-mansion/react-native-enriched-markdown/main/docs/LATEX_MATH.md)
  - npm shows latest 1.2.0, with nightly builds through 1.3.0-nightly-20261202, and peer deps `katex >=0.16.0`, `react` and `react-native`. — [npm registry: react-native-enriched-markdown](https://registry.npmjs.org/react-native-enriched-markdown)
- Trade-off: WebView-per-equation renderers cannot mix inline math mid-sentence with native text. SVG renderers can sit inline as Views, but may paint slower and miss some KaTeX features. — [react-native-latex-equation SKILL.md](https://unpkg.com/react-native-latex-equation@0.2.1/SKILL.md)

### Inferences
- For an Expo SDK 55+ app, the best default is an Expo DOM component that wraps `katex.renderToString` (with KaTeX CSS bundled), one component per formula block. It works on iOS, Android and web from the same file, has no native module risk, and the same component works unchanged in a Vite/React DOM build. The trade-off is WebView start-up cost, so batch several formulas into one DOM component per screen rather than one WebView per equation.
- If many formulas must sit inline with prose (textbook-style explanations), evaluate react-native-enriched-markdown. It needs a development build, not Expo Go, because it ships native code. This is an inference from it having native iOS and Android renderers.
- An alternative with zero dependencies for simple formulas (V = I·R, P = V·I·cos φ): use native `<Text>` with Unicode (Ω, φ, √, ², subscripts) and avoid a math renderer altogether.

### Gaps
- No explicit statement on whether react-native-katex works with Expo DOM or `@expo/dom-webview`. It uses react-native-webview directly, which works in Expo.
- No working example found that pairs KaTeX with `'use dom'`. The approach follows from how DOM components work but was not verified against a sample.
- Whether react-native-enriched-markdown runs in Expo Go was not confirmed.

## Animated gauges and meters (voltmeter/ammeter dials) and live value displays

### Takeaway
The existing gauge libraries are mostly stale (2020–2023). The recommended approach is a custom analog meter built with Skia (arc, ticks, needle) and Reanimated (`withSpring` or `withTiming` on the needle angle). For numeric readouts, use Reanimated-driven text, or Skia `Text` bound to a derived value.

### Cited Findings
- `@wz-mobile/rn-gauge` is a Skia-based gauge with a custom needle and smooth animation. Version 1.1.0 was last published 2023-03-30, and its peer dependency is `@shopify/react-native-skia`. — [GitHub: winzana/rn-gauge](https://github.com/winzana/rn-gauge); [npm registry](https://registry.npmjs.org/@wz-mobile/rn-gauge)
- `react-native-liquid-gauge` peer-depends on Skia, Reanimated and d3, and is a liquid-fill gauge rather than a needle dial. A tutorial walks through building it. — [react-native-liquid-gauge](https://github.imc.re/dimaportenko/react-native-liquid-gauge); [DEV: Liquid gauge with React Native Skia](https://dev.to/dimaportenko/liquid-gauge-react-native-skia-icn)
- `react-native-speedometer` 1.0.5 was last published 2020-09-04. — [npm registry](https://registry.npmjs.org/react-native-speedometer)
- `react-native-circular-progress-indicator` 4.4.2 was last published 2022-12-06 (about 24k downloads a week). — [npm registry](https://registry.npmjs.org/react-native-circular-progress-indicator)
- `react-native-svg-circular-progress` 1.0.4 dates from 2018. — [npm registry](https://registry.npmjs.org/react-native-svg-circular-progress)
- `react-native-speedometer-gauge` relies on the ART library rather than Skia. — [npm: react-native-speedometer-gauge](https://www.npmjs.com/package/react-native-speedometer-gauge)
- `react-native-radial-slider` (Simform) is pure JS on top of react-native-svg and includes a speedometer variant. — [GitHub: SimformSolutionsPvtLtd/react-native-radial-slider](https://github.com/SimformSolutionsPvtLtd/react-native-radial-slider)

### Inferences
- The deprecated React Native ART module is not usable in modern React Native, so react-native-speedometer-gauge should be avoided.
- rn-gauge's wildcard peer on `@shopify/react-native-skia` may still work, but it has been unmaintained for more than 3 years. Use it as a reference rather than a dependency.
- A custom Skia meter is roughly 100–150 lines and matches the waveform stack (Skia and Reanimated), so the app needs only one rendering stack. A spring on the needle gives realistic damping, like a moving-coil meter.

### Gaps
- No actively maintained (2025–2026) dial or gauge library for React Native was found.

## Unit formatting with SI prefixes and complex-number math (impedance in polar and rectangular form)

### Takeaway
Use complex.js (about 2.7 KB gzip) for impedance arithmetic, plus a small hand-written SI-prefix formatter. Only pull in mathjs (about 200 KB gzip as a full bundle) if you need unit parsing and conversion or expression evaluation, and then use its tree-shakable factory imports.

### Cited Findings
- `complex.js` 2.4.3, published 2025-11-14, about 4.6M downloads a week, zero dependencies. Bundlephobia: 9.5 KB minified, 2.7 KB gzip. — [npm registry: complex.js](https://registry.npmjs.org/complex.js); [bundlephobia: complex.js](https://bundlephobia.com/api/size?package=complex.js)
- `mathjs` 15.3.0, published 2026-11-23, about 4.8M downloads a week. Its dependencies include complex.js, decimal.js, fraction.js, typed-function and others. Bundlephobia: 732.6 KB minified, 199.6 KB gzip for the full bundle. — [npm registry: mathjs](https://registry.npmjs.org/mathjs); [bundlephobia: mathjs](https://bundlephobia.com/api/size?package=mathjs)

### Inferences
- complex.js provides `abs()` (magnitude) and `arg()` (angle in radians) for polar form, which with `re`/`im` covers Z = R + jX ↔ |Z|∠θ. A wrapper can convert angles to degrees and use "j" rather than "i".
- An SI-prefix formatter (p, n, µ, m, k, M, G) is about 20 lines: compute `floor(log10(|x|)/3)`, clamp, scale, and append the prefix and unit symbol. A library dependency is not needed. Use the micro sign "µ" and the ohm "Ω".
- mathjs has a `unit()` system and an expression parser. Its size matters less in React Native (no network download) than on the web, but Metro does not tree-shake as aggressively as Vite. Prefer `mathjs/number`, or `create(...)` with only the functions you need. The tree-shaking behaviour under Metro is an inference I did not verify.
- Hermes handles these pure-JS libraries with no native code, so they are New Architecture safe and shareable with a Vite web build.

### Gaps
- No maintained SI-prefix formatting library with notable usage was researched. Hand-rolling is recommended above, but that is an engineering judgement, not a sourced finding.
- No measured Hermes bytecode size for mathjs in a React Native release build was found.

## Can Vite and React Native share code (React Native Web, Expo Router web)?

### Takeaway
Yes. Expo Router itself builds for web (with Metro, not Vite) via react-native-web, so a single Expo codebase can cover iOS, Android and web. If a separate Vite web app must stay, share code through a monorepo workspace package. Pure logic (complex math, SI formatting, waveform generators, types) shares trivially. UI can be shared using `vite-plugin-react-native-web` or a manual `react-native` → `react-native-web` alias, though that route has known pitfalls.

### Cited Findings
- `react-native-web` 0.21.4 was published 2026-10-08, with peer deps `react`/`react-dom` ^18 or ^19 and about 11.3M downloads a week. `expo` 58 lists `react-native-web`, `react-dom` and `@expo/dom-webview` as peers. — [npm registry: react-native-web](https://registry.npmjs.org/react-native-web); [npm registry: expo](https://registry.npmjs.org/expo)
- `vite-plugin-react-native-web` aliases `react-native` to `react-native-web`, strips Flow types, and makes esbuild treat `.js` as JSX. Its README links an Expo plus Vite example. — [vite-plugin-react-native-web README](https://cdn.jsdelivr.net/npm/vite-plugin-react-native-web@3.2.0/README.md)
- Pitfalls when using Vite with React Native Web: you must alias react-native, resolve `.web.js` before `.js`, and define global variables that React Native and Expo expect. The author notes these problems are unlikely when using Expo's own web tooling. — [DEV: React Native Web with Vite](https://dev.to/dannyhw/react-native-web-with-vite-1jg5); [DEV: Using react-native-web with Vite](https://dev.to/xiongemi/using-react-native-web-with-vite-4in8)
- In a monorepo, duplicate React versions in one app cause runtime errors. — [Expo docs: monorepos](https://docs.expo.dev/guides/monorepos/)
- Experience reports say non-UI code (hooks, schemas, stores, types) shares easily, while UI is often written per platform. — [Reflecting on code sharing between React and React Native](https://matthewwolfe.github.io/blog/code-sharing-react-and-react-native)
- Expo published a case study consolidating a React Native plus Next.js stack into one Expo app. — [Expo blog: Going Universal](https://expo.dev/blog/from-a-brownfield-react-native-and-next-js-stack-to-one-expo-app)
- Skia on web needs CanvasKit (WASM) loaded first. The unscoped `react-native-skia` 3.x depends on `canvaskit-wasm`. — [Expo docs: Skia](https://docs.expo.dev/versions/latest/sdk/skia.md); [npm registry: react-native-skia](https://registry.npmjs.org/react-native-skia)
- gifted-charts has a React DOM twin (`react-gifted-charts`) that uses the same chart code. — [GitHub: react-native-gifted-charts](https://github.com/abhinandan-kushwaha/react-native-gifted-charts)

### Inferences
- The project folder is named "electrical-theory-vite", but at research time it contained only `reports/` and `research_notes/`, with no package.json (checked locally). So there is no existing Vite code to protect yet.
- Recommended structure:
  - `packages/core`: pure TypeScript for complex impedance, phasors, SI formatting and waveform sampling. This shares with any target.
  - The Expo Router app for native and web.
  - Optionally, a Vite app that consumes `core` plus react-native-svg or KaTeX components.
- Rendering choices by portability:
  - KaTeX in an Expo DOM component is already web-native.
  - react-native-svg works on web through react-native-web.
  - Skia works on web but adds the CanvasKit WASM payload (several MB), which matters on web but not native.
- If the web target matters a lot, react-native-svg-based schematics plus Skia only for heavy animations is a reasonable balance.

### Gaps
- No 2026-dated official Vite plus Expo integration guide was found. The Vite plugins found are community-maintained, and their current versions and maintenance were not verified.
- The CanvasKit WASM size for Skia on web was not measured from a primary source.
