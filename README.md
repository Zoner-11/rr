<p align="center">
  <img src="assets/banner.svg" alt="Bone Boost website" width="100%">
</p>

<p align="center">
  <a href="https://zoner-11.github.io/rr/"><img src="https://img.shields.io/badge/Open%20the%20website-ffffff?style=for-the-badge&logo=googlechrome&logoColor=black" alt="Open the website"></a>
  &nbsp;
  <a href="https://github.com/Zoner-11/robrun_booster"><img src="https://img.shields.io/badge/App%20repo-robrun__booster-18181b?style=for-the-badge&logo=github&logoColor=white" alt="App repository"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML%20%C2%B7%20CSS%20%C2%B7%20JS-single%20file-18181b?style=flat-square" alt="Single file">
  <img src="https://img.shields.io/badge/no%20frameworks-0%20dependencies-18181b?style=flat-square" alt="No dependencies">
  <img src="https://img.shields.io/badge/lang-RU%20%C2%B7%20EN%20%C2%B7%20UK-18181b?style=flat-square" alt="Languages">
  <img src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-18181b?style=flat-square&logo=github" alt="GitHub Pages">
</p>

<p align="center">
  <b>The landing page of <a href="https://github.com/Zoner-11/robrun_booster">Bone Boost</a>, a tweaker for ROB RUN.</b><br>
  One HTML file with a live, clickable copy of the app's menu.
</p>

<br>

<table>
  <tr>
    <td width="72%" valign="top"><img src="assets/site-desktop.png" alt="Website on desktop"></td>
    <td width="28%" valign="top"><img src="assets/site-mobile.png" alt="Website on a phone"></td>
  </tr>
  <tr>
    <td align="center"><sub><b>Desktop</b></sub></td>
    <td align="center"><sub><b>Phone</b></sub></td>
  </tr>
</table>

## What's inside

<table>
  <tr>
    <td width="33%" valign="top"><b>🖥️ Live app demo</b><br><sub>All 13 tabs of the real menu: switches, presets, theme toggle. On phones the menu turns into a swipeable tab bar.</sub></td>
    <td width="33%" valign="top"><b>🌍 Three languages</b><br><sub>Russian, English and Ukrainian. Picks the browser language and remembers your choice.</sub></td>
    <td width="33%" valign="top"><b>🌗 Light &amp; dark app</b><br><sub>The demo window switches theme just like the real app.</sub></td>
  </tr>
  <tr>
    <td valign="top"><b>⚡ Zero dependencies</b><br><sub>No build step, no frameworks. Only Google Fonts are loaded from outside.</sub></td>
    <td valign="top"><b>🔗 Link previews</b><br><sub>Open Graph image, so links look good in Discord, Telegram and X.</sub></td>
    <td valign="top"><b>♿ Accessible</b><br><sub>Switches report their state to screen readers, animations respect "reduce motion".</sub></td>
  </tr>
</table>

## Files

| File | What it is |
|:--|:--|
| `index.html` | The whole website: markup, styles, script and all translations |
| `favicon.svg` | Tab icon |
| `og-image.png` | Picture shown when the link is shared |
| `assets/` | Images for this README |

## Run it locally

No setup needed. Download `index.html` and open it in a browser. Or:

```bash
git clone https://github.com/Zoner-11/rr.git
cd rr
python -m http.server 8000
# then open http://localhost:8000
```

## Edit the texts

All texts live in one object at the bottom of `index.html`:

```js
const L = { "en": { ... }, "ru": { ... }, "uk": { ... } };
```

Every element with `data-i="key"` gets its text from there. To change a line, change it in all three languages.

## Deploy

The site is served by **GitHub Pages** from the `main` branch. Push to `main` and the update is live in about a minute at **[zoner-11.github.io/rr](https://zoner-11.github.io/rr/)**.

<br>

<p align="center">
  <a href="https://github.com/Zoner-11/robrun_booster/releases/latest/download/bone-boost.exe"><img src="https://img.shields.io/badge/Download%20Bone%20Boost-ffffff?style=for-the-badge&logo=windows&logoColor=black" alt="Download Bone Boost"></a>
</p>

<p align="center">
  <sub>Made by <b>Zoner Production</b> · Not affiliated with ROB RUN or its developers.</sub>
</p>
