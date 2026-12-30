# Dependency refresh verification

Recorded 2026-12-30. Updated tree: `006074014e0e2797dd9fa7b705f0b99a699fdcd4`. Main: `a11165d908372d11f6d96b0c11ef32156876e394`. The commit that adds this record changes only this directory.

Each tree was exported with `git archive` into an empty directory and installed from its own lockfiles. Test data is synthetic and all page traffic stayed on loopback.

## Files

- [results.txt](results.txt): install, checksum, build, check, test, proxy and pixel output, plus every version change.
- [browser.json](browser.json): the recorded browser walkthrough of main and the updated tree at both widths.
- [desktop-1440x900.jpg](desktop-1440x900.jpg) and [phone-390x844.jpg](phone-390x844.jpg): main above, updated below.

## Dependencies

`composer install` and `bun install --frozen-lockfile` both exit 0. The SHA-256 sums of both manifests and both lockfiles are the same before and after.

`composer.json` is unchanged because its constraints already allow the current releases. `composer.lock`, `bun.lock` and `package.json` changed.

Deferred versions:

| Package                | Kept   | Available | Reason                                                                                                                                |
| ---------------------- | ------ | --------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| playwright             | 1.65.2 | 1.66.1    | From 1.66, `run-server` exits when stdin closes. pest-plugin-browser 5.3.0 starts it with a closed pipe, so every browser test fails. |
| vite-plus and its core | 0.3.3  | 1.12.0    | Breaking release. launch-ui 0.0.33 accepts only 0.2 and 0.3, so both must move together.                                              |
| @nckrtl/launch-ui      | 0.0.33 | 0.1.1     | Breaking release, needed for vite-plus 1.                                                                                             |

`composer audit` reports nothing. `bun audit` reports 15 findings, down from 58, all in the vite-plus 0.3.3 toolchain. One is critical and concerns a development server exposed to a network.

## Failures found on the way

- With Playwright 1.66.1, all browser tests failed at startup. They pass with 1.65.2.
- `it centers the wider hero` failed at 390x844. Chromium 159 reports the computed `flex-start` as `flow-start` for main's build too. The button boxes are identical on both trees (20, 474.67, 350 x 46). The assertion accepts both names, and all 148 HomepageTest cases pass.
- `tsc --noEmit` failed on main in generated Wayfinder files. It passes on the updated tree.

## Browser comparison

Chromium 159.0.8154.6, headless, for both trees.

| Check                                                   | 1440x900               | 390x844                       |
| ------------------------------------------------------- | ---------------------- | ----------------------------- |
| `/` status, server-rendered planets, hydrated           | 200, 8, yes            | 200, 8, yes                   |
| Horizontal overflow before and after the walkthrough    | none                   | none                          |
| Capability cards: total, clipped, empty                 | 6, 0, 0                | 6, 0, 0                       |
| Hero and capability scenes move                         | yes                    | yes                           |
| Theme: light, then dark                                 | works, stored          | works, stored                 |
| Navigation to story, build, install                     | header links           | menu opens, navigates, closes |
| Copy prompt fills the clipboard                         | yes                    | yes                           |
| `/docs/quickstart` fixture, `/docs/old` link            | 200, 301 to quickstart | 200, 301 to quickstart        |
| `/get-started.md`                                       | 200 `text/markdown`    | 200 `text/markdown`           |
| Console errors, page errors, failed or 4xx/5xx requests | 0                      | 0                             |
| Pixels that differ from main, full page                 | 83                     | 83                            |

Main gives the same results at both widths. The 83 pixels are the Lucide `tablet-smartphone` icon, which upstream redrew with a narrower phone. Main compared with itself differs by 0 pixels. The comparison uses reduced motion, a fixed random seed for the shuffled logo strip and a masked port number.

The desktop hero screenshots were taken while the entrance fade was still running, on both trees. In `browser.json`, one desktop reading of the hero buttons differs by 1px because the entrance was still settling. The settled boxes are identical. `copyPrompt.label` is false on both trees because the script looked for the exact text "Copied"; InstallTest covers that label and passes.

React's development hydration warnings are covered by `bun run test:hydration`, which passes.

## Limits

These browser test files were not run: CapabilityPlanets, CoreFunnel, DoctorDrawing, InstallConstellations, InventoryDrawing and NamespaceDrawing. Only Chromium was used. The live documentation service was not contacted.
