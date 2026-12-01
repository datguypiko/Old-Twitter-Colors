<p align="center">
<img  width="28" align="middle" alt="twitter-badge-32px" src="https://github.com/user-attachments/assets/ba1d5a8f-e36b-492a-8ad1-d0658e6de1b5" />  
<img  width="24" align="middle" alt="tampermonkey-dark" src="https://github.com/user-attachments/assets/4a24514a-9edd-4aa5-b9e5-3d18a91087f5" />
<img  width="32" align="middle" src="https://github.com/user-attachments/assets/ab2b3af4-fb91-4aa7-840d-4a46323fe31a" />
<img  width="32" align="middle" alt="scriptcat" src="https://github.com/user-attachments/assets/60627a56-d76f-46e6-ac41-cfd0c1a29729" />
<div align="center">Twitter / X - Get back old twitter colors - script for Tampermonkey, Violentmonkey and others.</div>
</p>

### Preview

<img width="1554" height="1248" alt="Screenshot 2026-12-01 204602" src="https://github.com/user-attachments/assets/0625a724-0801-4df1-ba4d-97a52511846d" />

### Code [01/12/2026]
```js
// ==UserScript==
// @name         X / Twitter Background Color Changer (Full Override)
// @namespace    http://tampermonkey.net/
// @version      3.0
// @description  Restore the classic Dim palette when X is in dark mode.
// @match        https://x.com/*
// @match        https://twitter.com/*
// @grant        none
// @run-at       document-start
// @noframes
// ==/UserScript==

(function () {
    "use strict";

    // Classic Dim (#15202B), as HSL channels for X's older color variables.
    const backgroundHsl = "210 34.375% 12.549%";
    const dark = [
        'html[data-theme="dark"]',
        'html:not([data-theme="light"]):is(.dark-theme, [style*="color-scheme: dark"], :has(> body:is(.LightsOut, [data-theme="dark"])))',
    ].join(", ");
    const darkPage = `:is(${dark})`;
    const video = ':where([data-testid="videoPlayer"], [data-testid="videoPlayer"] *)';
    const opacitySteps = ["00", "01", "02", "03", "04", "05", "06", "07", "08", "09", "10",
        "15", "20", "30", "40", "50", "60", "70", "80", "85", "90", "95", "100"];
    const alphaColors = opacitySteps.map(step =>
        `--x-bg-alpha-${step}: color-mix(in srgb, var(--dim-bg) ${Number(step)}%, transparent) !important;`
    ).join("\n");

    const style = document.createElement("style");
    style.textContent = `
        ${darkPage} {
            --dim-bg: hsl(${backgroundHsl});
            --dim-raised: #28323d;
            --dim-hover: #1e2732;
            --dim-border: #38444d;
            --dim-text: #f7f9f9;
            --dim-muted: #8b98a5;
        }

        /* Current X theme variables and older Chat variables. */
        ${darkPage}, ${darkPage} :is(body, [data-theme="dark"], .dark-theme) {
            --x-bg-primary: var(--dim-bg) !important;
            --x-bg-secondary: var(--dim-raised) !important;
            --x-bg-sheets: var(--dim-raised) !important;
            --x-bg-modal: var(--dim-raised) !important;
            --x-bg-tertiary: color-mix(in srgb, white 15%, var(--dim-bg)) !important;
            --x-btn-tertiary-opaque: color-mix(in srgb, white 10%, var(--dim-bg)) !important;
            --x-btn-tertiary-opaque-hover: color-mix(in srgb, white 15%, var(--dim-bg)) !important;
            --x-btn-tertiary-opaque-pressed: color-mix(in srgb, white 20%, var(--dim-bg)) !important;
            --x-neutral-900: var(--dim-raised) !important;
            --x-neutral-1000: var(--dim-bg) !important;
            --x-fg-primary: var(--dim-text) !important;
            --x-fg-secondary: var(--dim-muted) !important;
            --x-border-normal: var(--dim-border) !important;
            --x-border-divider: var(--dim-border) !important;
            --x-border-elevated: var(--dim-border) !important;
            --background: ${backgroundHsl} !important;
            --color-background: ${backgroundHsl} !important;
            --color-gray-0: ${backgroundHsl} !important;
            --border: 206 16% 26% !important;
            ${alphaColors}
        }

        /* Older timeline, search, menus, and dividers. */
        ${darkPage}, ${darkPage} body,
        ${darkPage} :is(.r-kemksi, [style*="background-color: rgb(0, 0, 0)"],
                        [style*="background-color: black;"], [style$="background-color: black"]):not(${video}) {
            background-color: var(--dim-bg) !important;
        }

        ${darkPage} .r-5zmot {
            background-color: hsl(${backgroundHsl} / 85%) !important;
        }

        ${darkPage} :is(.r-cl2sl0, [style*="background-color: rgb(20, 20, 20)"]):not(${video}) {
            background-color: var(--dim-raised) !important;
        }

        ${darkPage} :is(.r-g2wdr4, .r-cuuowz) {
            background-color: var(--dim-hover) !important;
        }

        ${darkPage} :is(.r-1kqtdi0, .r-1roi411, .r-2sztyj, .r-1igl3o0, .r-vpktly,
                        [style*="border-color: rgb(47, 51, 54)"]) {
            border-color: var(--dim-border) !important;
        }

        ${darkPage} :is(.r-gu4em3, .r-1bnu78o) {
            background-color: var(--dim-border) !important;
        }

        ${darkPage} :is(.r-1bwzh9t, [style^="color: rgb(113, 118, 123)"],
                        [style*="; color: rgb(113, 118, 123)"]) {
            color: var(--dim-muted) !important;
        }
    `;

    function install() {
        (document.head ?? document.documentElement).append(style);
    }

    if (document.documentElement) {
        install();
    } else {
        document.addEventListener("DOMContentLoaded", install, { once: true });
    }
})();

```
