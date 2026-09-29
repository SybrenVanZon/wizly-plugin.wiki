# Wizly Wiki

<p align="center">
  <img src="https://raw.githubusercontent.com/SybrenVanZon/wizly-plugin/main/images/wizly-text.png" alt="Wizly" width="320">
</p>

Wizly post-processes Magic xpa Web Client output so teams can standardize generated HTML with shared rules, templates, project settings, and Angular styling workflows.

## Start Here

- [Getting Started](Getting-Started)
- [Convert to SCSS](Convert-to-SCSS)
- [Themes](Themes)
- [Runtime Settings](Runtime-Settings)
- [Theme Color Utilities](Theme-Color-Utilities)
- [Magic Colors](Magic-Colors)
- [Angular](Angular)

## 0.6.0 Focus

- `Wizly: Import Magic Color File (SCSS)` — see [Magic Colors](Magic-Colors)
- `Wizly: Check Angular Setup (Report)` now also checks your `@magic-xpa/*` dependencies and is split into chapters — see [Check Angular Setup](Check-Angular-Setup)

## 0.5.0 Focus

- `Wizly: Convert Angular Project to SCSS`
- `Wizly: Generate Angular Material Theme (SCSS)`
- `Wizly: Generate Theme Bundle (Blank SCSS)`
- `Wizly: Generate Theme Color Utilities (SCSS)`
- `Wizly: Setup Runtime Settings (Angular)`
- `Wizly: Sync Runtime Themes (Angular)`
- `Wizly: Check Angular Setup (Report)`

## Recommended Order

1. Convert the Angular project to SCSS.
2. Generate an Angular Material theme or a blank theme bundle.
3. Generate theme color utilities if you want reusable global classes. Import your Magic color file if you want to keep using Magic color numbers.
4. Set up runtime settings.
5. Sync runtime themes after adding or renaming theme bundles.
6. Run `Wizly: Check Angular Setup (Report)` to validate the whole flow.

## Supporting Pages

- [Commands](Commands)
- [Check Angular Setup](Check-Angular-Setup)
- [Theme Selector and Mode Toggle](Theme-Selector-and-Mode-Toggle)
- [SCSS Structure](SCSS-Structure)
- [CSS Requirements](CSS-Requirements)

## Repository

- Source code: [wizly-plugin](https://github.com/SybrenVanZon/wizly-plugin)
- Issues: [GitHub Issues](https://github.com/SybrenVanZon/wizly-plugin/issues)
