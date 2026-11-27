<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img width="100%" src="./assets/banner-dark.svg" alt="Qadaa (قضاء) — Arabic-First, Offline-First Prayer Recovery App" />
</picture>

<p align="center">
  <b>Turn an overwhelming missed-prayer backlog into one calm, measurable daily step — an Arabic-first, 100% offline-first React Native &amp; Expo showcase featuring guided recovery estimation, streaks &amp; consistency heatmaps, native iOS/Android widgets, and 865 passing tests (99%+ coverage).</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/EXPO_SDK-57-10B981?style=for-the-badge&logo=expo&logoColor=white&labelColor=0D1117" alt="Expo SDK 57" />&nbsp;
  <img src="https://img.shields.io/badge/REACT_NATIVE-0.86_%2B_REACT_19-38BDF8?style=for-the-badge&logo=react&logoColor=white&labelColor=0D1117" alt="React Native 0.86" />&nbsp;
  <img src="https://img.shields.io/badge/TYPESCRIPT-6.0_STRICT-3178C6?style=for-the-badge&logo=typescript&logoColor=white&labelColor=0D1117" alt="TypeScript Strict" />&nbsp;
  <img src="https://img.shields.io/badge/TESTS-865_PASSING_(99%25_COV)-10B981?style=for-the-badge&logo=jest&logoColor=white&labelColor=0D1117" alt="865 Tests Passing" />&nbsp;
  <img src="https://img.shields.io/badge/PRIVACY-100%25_ON--DEVICE-F59E0B?style=for-the-badge&labelColor=0D1117" alt="100% On-Device Privacy" />
</p>

</div>

---

## 1. Visual Showcase — Arabic RTL Dashboard, Setup Wizard, Stats & English Light Theme

<table width="100%">
  <thead>
    <tr>
      <th width="25%" align="center">Arabic RTL Dashboard</th>
      <th width="25%" align="center">Guided Setup Wizard</th>
      <th width="25%" align="center">Streaks, Ranks &amp; Forecast</th>
      <th width="25%" align="center">English LTR &amp; Light Theme</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><img src="assets/screenshots/dashboard-ar-dark.png" alt="Qadaa Arabic RTL Dashboard Dark Theme" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/wizard-ar.png" alt="Qadaa Guided Setup Wizard" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/stats-ar-dark.png" alt="Qadaa Stats Ranks and Completion Estimate" width="100%" /></td>
      <td align="center"><img src="assets/screenshots/dashboard-en-light.png" alt="Qadaa English Light Theme Dashboard" width="100%" /></td>
    </tr>
  </tbody>
</table>

---

## 2. Reviewer's Guide (5-Minute Tour)

Run every architecture, translation parity, formatting, ESLint, strict TypeScript, and Jest coverage gate in a single command:

```bash
npm run verify:all
```

| Concern                                | Key Implementation Files                                                          | Verification / Coverage                                          |
| :------------------------------------- | :-------------------------------------------------------------------------------- | :--------------------------------------------------------------- |
| **Pure Domain Rules & Calculations**   | `src/domain/` (estimation math, streaks, grace days, ranks, badges)               | `143` Jest suites / `865` tests (`99.39%` stmts, `99.66%` lines) |
| **Enforced Layer Boundaries**          | `eslint.config.js`, `scripts/verify-architecture.sh`, `src/appBootstrap.ts`       | `npm run test:architecture` (zero cross-layer leakage)           |
| **Zustand 5 Persistence & Migrations** | `src/stores/usePrayerStore.ts`, `useGamificationStore.ts`, `persistMigrations.ts` | Store migration & `partialize` hydration unit suites             |
| **Arabic-First RTL & i18n Parity**     | `src/data/i18n/`, `scripts/verify-translations.sh`, Tajawal typography            | `npm run test:translations` (100% AR/EN key parity)              |
| **Schema-Validated Offline Backups**   | `src/data/` (QR code, clipboard & JSON file export/import, Zod `<= 250 KB` cap)   | Schema validation & size-cap security specs                      |
| **Native iOS & Android Widgets**       | `modules/widget-bridge/`, `targets/qadaa-widget/` (WidgetKit), `plugins/`         | Native bridge + graceful fallback when running in Expo Go        |

---

## 3. Product Philosophy & User Journey

> **Product principle:** Motivate steady spiritual consistency without turning worship into pressure — **no account, no backend, no cloud profile.**

1. **Onboarding (`app/onboarding.tsx`)** — Four calm, focused slides framing the recovery mindset.
2. **Guided Setup Wizard (`app/wizard.tsx`)** — Validated 4-step estimator calculating missed prayer backlog from age, puberty age, missed periods, and sustainable daily pace.
3. **Daily Dashboard (`app/(tabs)/dashboard.tsx`)** — Individual prayer logging, batch `+5 / +10 / custom` popover, one-tap full-day completion, undo, daily Hadith/Dua, and a **28-day consistency heatmap**.
4. **Momentum & Forecast (`app/(tabs)/stats.tsx`)** — Live recovery percentage, estimated completion date, streaks with monthly grace-day protection, levels, ranks, and unlockable badges.
5. **Settings & Sovereign Backups (`app/(tabs)/settings.tsx`)** — Instant Arabic/English RTL/LTR switching, dark/light themes, local reminder scheduling, and user-controlled QR / clipboard / file backups.

---

## 4. Clean Architecture & Data Flow

```mermaid
flowchart LR
    UI["Presentation Layer<br/>Features · Components · Themes<br/>MVVM ViewModel Hooks"] --> Stores["State Layer<br/>Zustand 5 Persisted Stores<br/>&amp; Schema Migrations"]
    Boot["Composition Root<br/>(src/appBootstrap.ts)"] --> Services["Platform Orchestration<br/>Notifications · Day Rollover<br/>Native Widget Sync"]
    Stores --> Domain["Domain Layer<br/>Pure TypeScript Business Rules<br/>&amp; Recovery Math"]
    Services --> Data["Data Adapters<br/>AsyncStorage · i18next<br/>Zod Backup Validator"]
    Services --> Bridge["Local Expo Module<br/>modules/widget-bridge<br/>(iOS WidgetKit &amp; Android)"]
    Data --> Domain
```

### Enforced Architectural Invariants

- **Domain purity:** `src/domain/**` never imports React Native, Zustand stores, data adapters, presentation, or platform services.
- **Unidirectional MVVM:** `Store / Domain -> ViewModel Hook -> Presentational Component`; presentation never imports `src/data` or `src/services` directly.
- **Calendar-accurate local dates:** Daily streaks and rollover logic use timezone-safe local `YYYY-MM-DD` helpers rather than UTC timestamps.

---

## 5. Privacy & Security Posture

- **100% Offline & Account-Free:** Zero analytics SDKs, zero remote servers, zero telemetry. All prayer history stays locally on the user's device.
- **Hardened Backup Import:** User-exported backups (QR, clipboard, or JSON file) are strictly capped at **250 KB** and validated against versioned Zod schemas before mutating state.
- **Zero Committed Secrets:** Signing credentials, keystores, and environment files are excluded from version control.

---

## 6. Getting Started

### Prerequisites

- **Node.js** `>= 20` & **npm** `>= 10`
- **Xcode** (iOS Simulator) or **Android Studio** (Android Emulator)

### Install & Run

```bash
git clone https://github.com/muhammedelnady/qadaa.git
cd qadaa
npm install --legacy-peer-deps
npm start
```

Press `i` for iOS Simulator or `a` for Android Emulator (`npm run ios` / `npm run android` builds the full native development client including Home Screen widgets).

### Quality & Verification Commands

| Command                     | Purpose                                                                                  |
| :-------------------------- | :--------------------------------------------------------------------------------------- |
| `npm run verify:all`        | Full release gate: architecture, i18n parity, Prettier, ESLint, `tsc`, and Jest coverage |
| `npm run test:ci`           | Run all **143 suites / 865 tests** with enforced coverage thresholds                     |
| `npm run test:architecture` | Verify strict layer import boundaries                                                    |
| `npm run test:translations` | Verify 100% Arabic / English translation key parity                                      |

---

## 7. Documentation & Governance

- [Contributing Guide](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)
- **License:** Portfolio Showcase — All rights reserved · Copyright (c) Mohamed Elnady.
