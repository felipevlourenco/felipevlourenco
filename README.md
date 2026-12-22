<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img src="assets/hero-light.svg" width="100%" alt="Felipe Villela Lourenço, senior frontend engineer in Haarlem. Builds React, Next.js and React Native apps, component libraries and editor tools.">
</picture>

I'm a frontend engineer in Haarlem, originally from Brazil. I've built web and mobile products at Studocu, Worldline, Countr POS and Samsung partner SiDi, and in my own time I build the tools I want to use: design systems, VS Code extensions, and mobile and Mac apps.

[LinkedIn](https://www.linkedin.com/in/felipe-villela-lourenco) &nbsp;&nbsp; [Meatlas](https://apps.apple.com/us/app/meatlas/id6838325387) &nbsp;&nbsp; [Jiggle](https://felipevlourenco.github.io/jiggle/) &nbsp;&nbsp; [Tintora on npm](https://www.npmjs.com/package/tintora)

## 🚀 Shipped

### <img src="assets/meatlas/icon.png" width="28" height="28" align="top" alt=""> Meatlas &nbsp;<sup>v1.3.0</sup>

Know your cut of meat, wherever you shop. Meatlas puts beef, pork and chicken on interactive cut maps for Brazil, the Netherlands, the US, France, the UK and Spain, with local names, cooking guides with timers, recipes, and the equivalent cut in another country, so you can find picanha in Amsterdam. Works offline, in four languages, with no accounts, ads or tracking. An iPhone app built with React Native and Expo.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/meatlas/screens-dark.png">
  <img src="assets/meatlas/screens-light.png" width="100%" alt="Meatlas screens: the beef cut map, the Ribeye page, a cooking guide with a running timer, and search for cheap slow stew">
</picture>

<a href="https://apps.apple.com/us/app/meatlas/id6838325387"><img src="assets/meatlas/app-store-badge.png" height="44" alt="Download Meatlas on the App Store"></a>

### [Jiggle](https://github.com/felipevlourenco/jiggle) &nbsp;<sup>v1.0.1</sup>

Rearrange your iPhone or iPad home screen from your Mac. Jiggle shows a live preview of the phone's home screen, sorts it alphabetically, by App Store category or by icon colour, with optional automatic folders, and backs everything up before it touches the phone. You can also drag icons by hand or search for any app. Version 1.0 rebuilt the interface with Liquid Glass on macOS 26. Electron, React and TypeScript.

<a href="https://github.com/felipevlourenco/jiggle">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/jiggle-color-dark.gif">
    <img src="assets/jiggle-color-light.gif" width="100%" alt="Jiggle sorting an iPhone home screen by category, then by colour: each colour gets its own page, with a before and after preview">
  </picture>
</a>

[Website](https://felipevlourenco.github.io/jiggle/) &nbsp;&nbsp; [Download](https://github.com/felipevlourenco/jiggle/releases/latest)

### <img src="assets/tokko/icon.png" width="28" height="28" align="top" alt=""> [Tokko](https://github.com/felipevlourenco/tokko) &nbsp;<sup>v0.3.0</sup>

See how much of your AI coding agents' rate limits is left, right from the macOS menu bar. Tokko shows the lowest `% left` across Claude Code, Codex, Cursor, Copilot, Gemini CLI and Grok, with one card per agent, each window's remaining quota and when it resets. Signed and notarized, with automatic updates. Swift and SwiftUI.

<a href="https://github.com/felipevlourenco/tokko">
  <img src="assets/tokko/popover.png" width="320" alt="Tokko popover with one card per agent: Claude Code, Codex, Grok, Gemini CLI, Copilot and Cursor, each with its remaining quota and reset time">
</a>

[Website](https://felipevlourenco.github.io/tokko/) &nbsp;&nbsp; [Download](https://github.com/felipevlourenco/tokko/releases/latest) &nbsp;&nbsp; `brew install --cask felipevlourenco/tokko/tokko`

### <img src="assets/granary/icon.png" width="28" height="28" align="top" alt=""> [Granary](https://github.com/felipevlourenco/granary) &nbsp;<sup>v0.8.0</sup>

Offline personal finance for the Mac. Granary tracks income, expenses, accounts and investments in EUR, BRL and USD, compares budgets with what you actually spent, and keeps receipts and invoices as PDFs next to the transactions. Data stays on your Mac, in separate local profiles with backup and restore. Signed and notarized for Apple Silicon, in English and Brazilian Portuguese. Electron, Next.js, TypeScript and PGlite.

<a href="https://felipevlourenco.github.io/granary/">
  <img src="assets/granary/dashboard.webp" width="100%" alt="Granary dashboard with demo spending totals, category breakdowns and account balances">
</a>

[Website](https://felipevlourenco.github.io/granary/) &nbsp;&nbsp; [Download](https://felipevlourenco.github.io/granary/#download)

## 📦 Component libraries

<table>
<tr>
<td width="50%" valign="top">

### [Tintora](https://github.com/felipevlourenco/tintora)

A lightweight, glassy, dark-first React component library. Accessible by default, typed, with a small API.

<a href="https://felipevlourenco.github.io/tintora/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/felipevlourenco/tintora/main/docs/assets/hero-dark.png">
    <img src="https://raw.githubusercontent.com/felipevlourenco/tintora/main/docs/assets/hero-light.png" width="100%" alt="Tintora components: tabs, a text field, buttons and a card">
  </picture>
</a>

`pnpm add tintora` &nbsp; [Storybook](https://felipevlourenco.github.io/tintora/) &nbsp; [![npm downloads](https://img.shields.io/npm/dm/tintora?style=flat-square&color=2e3340)](https://www.npmjs.com/package/tintora)

</td>
<td width="50%" valign="top">

### [Dark Glass](https://github.com/felipevlourenco/dark-glass)

40+ components for dense dashboards: frosted glass panels, pill controls and charts, in two themes from one set of tokens.

<a href="https://felipevlourenco.github.io/dark-glass/?path=/story/showcase-dashboard--overview">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/felipevlourenco/dark-glass/main/visual/__screenshots__/showcase-dashboard--overview-ember.png">
    <img src="https://raw.githubusercontent.com/felipevlourenco/dark-glass/main/visual/__screenshots__/showcase-dashboard--overview-ink.png" width="100%" alt="A Dark Glass dashboard with glass cards, charts and pill controls">
  </picture>
</a>

`pnpm add dark-glass` &nbsp; [Storybook](https://felipevlourenco.github.io/dark-glass/) &nbsp; [![npm downloads](https://img.shields.io/npm/dm/dark-glass?style=flat-square&color=2e3340)](https://www.npmjs.com/package/dark-glass)

</td>
</tr>
</table>

## 🧩 VS Code extensions

Four small extensions for frontend work, all about seeing what's behind a name without leaving the file.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/felipevlourenco/icon-peek">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/iconpeek-dark.svg">
    <img src="assets/iconpeek-light.svg" width="100%" alt="IconPeek: hovering SearchIcon shows the rendered icon">
  </picture>
</a>

**[IconPeek](https://github.com/felipevlourenco/icon-peek)** shows the rendered icon when you hover an icon component, SVG import or icon-font tag.

</td>
<td width="50%" valign="top">
<a href="https://github.com/felipevlourenco/rule-peek">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/rulepeek-dark.svg">
    <img src="assets/rulepeek-light.svg" width="100%" alt="RulePeek: hovering a class name shows its CSS rule">
  </picture>
</a>

**[RulePeek](https://github.com/felipevlourenco/rule-peek)** shows the CSS rules behind a class name in HTML, JSX, Vue or Svelte, with file and line.

</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://github.com/felipevlourenco/varscout">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/varscout-dark.svg">
    <img src="assets/varscout-light.svg" width="100%" alt="VarScout: autocomplete for CSS custom properties with colour swatches">
  </picture>
</a>

**[VarScout](https://github.com/felipevlourenco/varscout)** autocompletes your design tokens, with values, swatches, hovers and go-to-definition.

</td>
<td width="50%" valign="top">
<a href="https://github.com/felipevlourenco/stylelift">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stylelift-dark.svg">
    <img src="assets/stylelift-light.svg" width="100%" alt="StyleLift: a quick fix menu with Extract to StyleSheet">
  </picture>
</a>

**[StyleLift](https://github.com/felipevlourenco/stylelift)** moves React Native inline styles into `StyleSheet.create` with one quick fix.

</td>
</tr>
</table>

## 🧰 Toolbox

**Web**

<p>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" height="28">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React" height="28">
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" height="28">
  <img src="https://img.shields.io/badge/Vue-35495E?style=flat-square&logo=vuedotjs&logoColor=4FC08D" alt="Vue" height="28">
  <img src="https://img.shields.io/badge/Nuxt-020420?style=flat-square&logo=nuxt&logoColor=00DC82" alt="Nuxt" height="28">
  <img src="https://img.shields.io/badge/Angular-DD0031?style=flat-square&logo=angular&logoColor=white" alt="Angular" height="28">
  <img src="https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white" alt="CSS" height="28">
  <img src="https://img.shields.io/badge/Tailwind%20CSS-0F172A?style=flat-square&logo=tailwindcss&logoColor=06B6D4" alt="Tailwind CSS" height="28">
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" height="28">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" height="28">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" height="28">
  <img src="https://img.shields.io/badge/Fastify-000000?style=flat-square&logo=fastify&logoColor=white" alt="Fastify" height="28">
</p>

**Mobile & desktop**

<p>
  <img src="https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React Native" height="28">
  <img src="https://img.shields.io/badge/Expo-1C2024?style=flat-square&logo=expo&logoColor=white" alt="Expo" height="28">
  <img src="https://img.shields.io/badge/Electron-47848F?style=flat-square&logo=electron&logoColor=white" alt="Electron" height="28">
</p>

**Design systems & testing**

<p>
  <img src="https://img.shields.io/badge/Storybook-FF4785?style=flat-square&logo=storybook&logoColor=white" alt="Storybook" height="28">
  <img src="https://img.shields.io/badge/Testing%20Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white" alt="Testing Library" height="28">
  <img src="https://img.shields.io/badge/Vitest-1B1B1F?style=flat-square&logo=vitest&logoColor=00FF74" alt="Vitest" height="28">
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square" alt="Playwright" height="28">
  <img src="https://img.shields.io/badge/Design%20tokens-2E3340?style=flat-square" alt="Design tokens" height="28">
</p>

**Tooling**

<p>
  <img src="https://img.shields.io/badge/pnpm-F69220?style=flat-square&logo=pnpm&logoColor=white" alt="pnpm" height="28">
  <img src="https://img.shields.io/badge/Turborepo-FF1E56?style=flat-square&logo=turborepo&logoColor=white" alt="Turborepo" height="28">
  <img src="https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="GitHub Actions" height="28">
  <img src="https://img.shields.io/badge/semantic--release-494949?style=flat-square&logo=semanticrelease&logoColor=white" alt="semantic-release" height="28">
  <img src="https://img.shields.io/badge/VS%20Code%20API-007ACC?style=flat-square" alt="VS Code API" height="28">
  <img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white" alt="Vercel" height="28">
  <img src="https://img.shields.io/badge/Claude%20Code-D97757?style=flat-square&logo=claude&logoColor=white" alt="Claude Code" height="28">
  <img src="https://img.shields.io/badge/Cursor-000000?style=flat-square&logo=cursor&logoColor=white" alt="Cursor" height="28">
</p>

## 📡 Telemetry

<table>
<tr>
<td width="55%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=felipevlourenco&amp;show_icons=true&amp;count_private=true&amp;include_all_commits=true&amp;border_radius=14&amp;bg_color=15171d&amp;title_color=ef7a4f&amp;text_color=e6e8ee&amp;icon_color=ef7a4f&amp;ring_color=ef7a4f&amp;border_color=2e3340">
  <img src="https://github-stats-extended.vercel.app/api?username=felipevlourenco&amp;show_icons=true&amp;count_private=true&amp;include_all_commits=true&amp;border_radius=14&amp;bg_color=ffffff&amp;title_color=c2410c&amp;text_color=1b1e26&amp;icon_color=c2410c&amp;ring_color=c2410c&amp;border_color=dfe2e8" width="100%" alt="GitHub stats: stars, commits, pull requests and contributions">
</picture>

</td>
<td width="45%" valign="top">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs?username=felipevlourenco&amp;layout=compact&amp;langs_count=6&amp;border_radius=14&amp;bg_color=15171d&amp;title_color=ef7a4f&amp;text_color=e6e8ee&amp;border_color=2e3340">
  <img src="https://github-stats-extended.vercel.app/api/top-langs?username=felipevlourenco&amp;layout=compact&amp;langs_count=6&amp;border_radius=14&amp;bg_color=ffffff&amp;title_color=c2410c&amp;text_color=1b1e26&amp;border_color=dfe2e8" width="100%" alt="Most used languages across my repositories">
</picture>

</td>
</tr>
</table>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=felipevlourenco&amp;border_radius=14&amp;background=15171d&amp;border=2e3340&amp;stroke=2e3340&amp;ring=ef7a4f&amp;fire=ef7a4f&amp;currStreakNum=e6e8ee&amp;sideNums=e6e8ee&amp;currStreakLabel=ef7a4f&amp;sideLabels=8a90a0&amp;dates=8a90a0">
  <img src="https://streak-stats.demolab.com/?user=felipevlourenco&amp;border_radius=14&amp;background=ffffff&amp;border=dfe2e8&amp;stroke=dfe2e8&amp;ring=c2410c&amp;fire=c2410c&amp;currStreakNum=1b1e26&amp;sideNums=1b1e26&amp;currStreakLabel=c2410c&amp;sideLabels=5c6273&amp;dates=5c6273" width="70%" alt="Contribution streak: total contributions, current streak and longest streak">
</picture>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/felipevlourenco/felipevlourenco/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/felipevlourenco/felipevlourenco/output/snake-light.svg" width="100%" alt="My GitHub contribution graph, eaten by a snake">
</picture>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=felipevlourenco&style=flat-square&color=ef7a4f&label=Profile+views" alt="Profile views">
</p>
