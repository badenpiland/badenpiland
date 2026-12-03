<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/hero-light.svg">
    <img alt="Baden Piland — Building tools, themes & packages for Omarchy" src="assets/hero-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://omarchy.org"><img alt="Omarchy" src="https://img.shields.io/badge/Omarchy-omarchy.org-9ece6a?style=flat-square&labelColor=1a1b26&logo=omarchy&logoColor=9ece6a"></a>
  <a href="https://badenpiland.com"><img alt="Website" src="https://img.shields.io/badge/web-badenpiland.com-7aa2f7?style=flat-square&labelColor=1a1b26"></a>
  <a href="https://x.com/badenpiland"><img alt="X" src="https://img.shields.io/badge/X-@badenpiland-c0caf5?style=flat-square&labelColor=1a1b26&logo=x&logoColor=c0caf5"></a>
  <a href="https://www.linkedin.com/in/badenpiland"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-badenpiland-bb9af7?style=flat-square&labelColor=1a1b26&logo=linkedin&logoColor=bb9af7"></a>
</p>

---

## Built for [Omarchy](https://omarchy.org)

### Flagship — [`omareader`](https://github.com/badenpiland/omareader)

<table>
  <tr>
    <td width="52%" valign="top">
      <p>
        <a href="https://github.com/badenpiland/omareader/releases"><img alt="Release" src="https://img.shields.io/github/v/release/badenpiland/omareader?style=flat-square&label=release&color=9ece6a&labelColor=1a1b26"></a>
        <a href="https://github.com/badenpiland/omareader/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/badenpiland/omareader?style=flat-square&color=e0af68&labelColor=1a1b26"></a>
        <a href="https://github.com/badenpiland/omareader/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/github/license/badenpiland/omareader?style=flat-square&color=7aa2f7&labelColor=1a1b26"></a>
      </p>
      <p><strong>Omarchy themes for the web.</strong> A Chromium extension + native host that repaints every web page to match your active Omarchy desktop theme — and recolors live the moment you run <code>omarchy theme set</code>.</p>
      <ul>
        <li><strong>Live theme sync</strong> across Chromium, Chrome, Brave, Brave Origin &amp; Edge</li>
        <li><strong>True palette matching</strong> so links, buttons &amp; surfaces match your desktop</li>
        <li><strong>Bundled Dark Reader engine</strong> + site fixes with per-site toggles &amp; shortcuts</li>
      </ul>
      <pre lang="bash">curl -fsSL https://raw.githubusercontent.com/badenpiland/omareader/main/install.sh | bash</pre>
    </td>
    <td width="48%" valign="middle" align="center">
      <a href="https://github.com/badenpiland/omareader">
        <img src="https://raw.githubusercontent.com/badenpiland/omareader/main/docs/switch.gif" alt="Omareader switching Omarchy themes live in the browser" width="100%">
      </a>
      <br>
      <sub>Live theme switching via <code>omarchy theme set</code></sub>
    </td>
  </tr>
</table>

### More Omarchy Tools &amp; Themes

<table>
  <tr>
    <td width="50%" valign="top">
      <p align="center">
        <a href="https://github.com/badenpiland/proton-apps-updater">
          <picture>
            <source media="(prefers-color-scheme: dark)" srcset="assets/proton-preview-dark.svg">
            <source media="(prefers-color-scheme: light)" srcset="assets/proton-preview-light.svg">
            <img alt="proton-apps-updater terminal checklist" src="assets/proton-preview-dark.svg" width="100%">
          </picture>
        </a>
      </p>
      <h3><a href="https://github.com/badenpiland/proton-apps-updater">proton-apps-updater</a></h3>
      <p>
        <img alt="Shell" src="https://img.shields.io/badge/Shell-pacman%20%2B%20Omarchy%20Menu-7aa2f7?style=flat-square&labelColor=1a1b26">
        <img alt="Zero AUR" src="https://img.shields.io/badge/source-official%20only-9ece6a?style=flat-square&labelColor=1a1b26">
      </p>
      <p>Install, update, and remove Proton's Linux suite (Mail, Pass, Authenticator, Meet, Drive CLI, Pass CLI, VPN &amp; Bridge) on Omarchy strictly from <strong>official Proton feeds</strong> and Arch repos — zero AUR, checksum-verified, packaged natively for <code>pacman</code>, and wired into the Omarchy menu.</p>
      <pre lang="bash">git clone https://github.com/badenpiland/proton-apps-updater.git
cd proton-apps-updater &amp;&amp; ./install.sh</pre>
    </td>
    <td width="50%" valign="top">
      <p align="center">
        <a href="https://github.com/badenpiland/omarchy-omaclaus-theme">
          <img src="https://raw.githubusercontent.com/badenpiland/omarchy-omaclaus-theme/main/preview.png" alt="Omaclaus classic Christmas theme for Omarchy" width="100%">
        </a>
      </p>
      <h3><a href="https://github.com/badenpiland/omarchy-omaclaus-theme">omarchy-omaclaus-theme</a></h3>
      <p>
        <a href="https://github.com/badenpiland/omarchy-omaclaus-theme/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/badenpiland/omarchy-omaclaus-theme?style=flat-square&color=e0af68&labelColor=1a1b26"></a>
        <img alt="Omarchy Theme" src="https://img.shields.io/badge/Omarchy-holiday%20theme-d93829?style=flat-square&labelColor=1a1b26">
      </p>
      <p>A classic <strong>Christmas</strong> theme for Omarchy locked to a strict holiday palette — coal black, warm snow white, Santa red, classic pine green, and tinsel gold — paired with 5 custom 5K/6K Christmas spoof wallpapers.</p>
      <pre lang="bash">omarchy theme install https://github.com/badenpiland/omarchy-omaclaus-theme.git</pre>
    </td>
  </tr>
</table>

---

## Omarchy Ecosystem Contributions

| Project | Contribution | Status |
| :--- | :--- | :---: |
| [`omacom/omarchy`](https://github.com/omacom/omarchy/pull/21508) | Add Omaclaus holiday theme (`#21508`) | ![Open](https://img.shields.io/badge/PR-open-9ece6a?style=flat-square&labelColor=1a1b26) |
| [`omacom/omarchy-pkgs`](https://github.com/omacom/omarchy-pkgs/pull/1120) | Add `omareader-bin` package for live web theme sync (`#1120`) | ![Open](https://img.shields.io/badge/PR-open-9ece6a?style=flat-square&labelColor=1a1b26) |
| [`nixfred/blip`](https://github.com/nixfred/blip/pull/96) | Keep mixed 1:1 chats on iMessage when `prefer_imessage=on` (`#96`) | ![Merged](https://img.shields.io/badge/PR-merged-bb9af7?style=flat-square&labelColor=1a1b26) |
| [`jankeesvw/omarchy-workspace-name`](https://github.com/jankeesvw/omarchy-workspace-name/pull/12) | Add `maxShown`, `alwaysShown 0`, and updated monitor-workspaces path (`#12`) | ![Open](https://img.shields.io/badge/PR-open-9ece6a?style=flat-square&labelColor=1a1b26) |
| [`omasword`](https://github.com/badenpiland/omasword/pull/30) | Preserve unreadable `config.json` instead of overwriting it (`#30`) | ![Merged](https://img.shields.io/badge/PR-merged-bb9af7?style=flat-square&labelColor=1a1b26) |

---

## About &amp; How I Work

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Day Job — Enterprise Operations</strong>
      <br><br>
      Support team lead in enterprise managed services with <strong>16+ years in tech support</strong>. I build the on-call, alerting, and process side of support so teams stay calm when things break.
    </td>
    <td width="50%" valign="top">
      <strong>After Hours — Omarchy &amp; AI-Directed Building</strong>
      <br><br>
      I build small, practical tools for <a href="https://omarchy.org">Omarchy</a>. I spec the work, direct AI agents, test it hard on my own desktop, and ship. Dad in North Carolina.
    </td>
  </tr>
</table>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/footer-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/footer-light.svg">
    <img alt="badenpiland — built for omarchy.org" src="assets/footer-dark.svg" width="100%">
  </picture>
</p>
