# 不動産収益シミュレーター Pro

Offline iOS-first Flutter app for real estate yield simulation in JPY.

## Product Positioning
- No account
- No network dependency
- No ads
- One-time paid download target on App Store (no subscription, no in-app purchase)

## Core Features
- Scenario input form (property/loan/income/cost/advanced)
- Result metrics:
  - Gross Yield
  - Net Yield
  - Monthly CF / Annual CF
  - Monthly Loan Payment / Total Repayment
  - 10-year cumulative CF
  - DSCR
  - Investment grade (A/B/C)
  - Simple IRR estimate (when sale inputs are provided)
- Sensitivity table (vacancy +5%, interest +1%)
- Local save/load up to 20 scenarios
- Settings:
  - Language (Japanese default, Chinese, English)
  - Furigana display toggle (default ON)
  - Currency format (¥ / JPY)
  - Decimal digits

## Important Disclaimer
This app provides simulation reference values only.
It does not provide investment advice and does not guarantee returns.

See full text:
- `docs/app_store/disclaimer.md`

## Privacy
No personal data is collected.
All data stays on device local storage.

See:
- `docs/app_store/privacy.md`

## Tech Structure
- `lib/domain/*`: pure Dart calculation logic (testable, no Flutter dependency)
- `lib/data/*`: local storage repository (`shared_preferences`)
- `lib/presentation/*`: pages, widgets, app state
- `lib/l10n/*`: ARB localization resources

## Run
```bash
flutter pub get
flutter run
```

Run iOS (if environment is ready):
```bash
flutter run -d ios
```

## Quality Commands
```bash
flutter analyze
flutter test
```

## App Store Preparation
- Privacy statement: `docs/app_store/privacy.md`
- Disclaimer (JA/ZH/EN): `docs/app_store/disclaimer.md`
- Screenshot checklist: `docs/app_store/screenshots.md`
- Icon placeholder note: `assets/icons/README.md`

## Icon Status
Current launcher icons are placeholders. Replace before release.
