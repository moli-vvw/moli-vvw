<!--
  moli-vvw · profile save file
  skin    : GitSkins pixel-rpg-hud (16-bit Pixel RPG HUD)  — https://github.com/Furina-he/gitskins
  arena   : Contriboom contribution animation             — https://github.com/ststyin/Contriboom
  build   : python scripts/build_profile_skin.py           (hero / sections / buttons)
  refresh : .github/workflows/gitskins-widgets.yml         (telemetry, every 6h)
            .github/workflows/contriboom.yml              (arena, daily 00:23 UTC)
-->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
    <img src="./assets/hero-light.svg" alt="moli-vvw — 16-bit pixel RPG player card" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/moli-vvw?tab=repositories"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-profile-dark.svg"><img src="./assets/btn-profile-light.svg" alt="Repositories" height="30"></picture></a>
  <a href="https://gitskins.blessc.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-skin-dark.svg"><img src="./assets/btn-skin-light.svg" alt="GitSkins theme studio" height="30"></picture></a>
  <a href="images/contriboom/light/game.svg"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/btn-arena-dark.svg"><img src="./assets/btn-arena-light.svg" alt="Replay the contribution arena" height="30"></picture></a>
</p>

---

刚建号的存档：仓库还在搭，先把门面立起来。想聊点什么，开个 Issue 就行。

> New save file — repos still loading. Issues are open if you want to say hi.

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-arena-dark.svg">
    <img src="./assets/sec-arena-light.svg" alt="XP Ledger · Contribution Arena" width="100%">
  </picture>
</p>

<p align="center">
  <a href="images/contriboom/light/game.svg"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./images/contriboom/dark/game.svg">
    <img src="./images/contriboom/light/game.svg" alt="贡献日历被做成像素竞技场：机器人布点、方块被炸掉、再重建复原" width="100%">
  </picture></a>
</p>

贡献日历在这里被做成一个循环关卡：机器人巡场 → 炸弹炸掉当天贡献方块 → 自动重建 → 重播。
每天 **08:23 CST** 按最新贡献重新渲染，点开图片可以单独播放或重启动画。

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/sec-live-dark.svg">
    <img src="./assets/sec-live-light.svg" alt="Telemetry · Player Telemetry" width="100%">
  </picture>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/live-github-stats-dark.svg"><img src="./assets/live-github-stats-light.svg" alt="GitHub stats" width="49%"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/live-coding-rhythm-dark.svg"><img src="./assets/live-coding-rhythm-light.svg" alt="Coding rhythm" width="49%"></picture>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/live-commit-streak-dark.svg"><img src="./assets/live-commit-streak-light.svg" alt="Commit streak" width="49%"></picture>
  <picture><source media="(prefers-color-scheme: dark)" srcset="./assets/live-recent-activity-dark.svg"><img src="./assets/live-recent-activity-light.svg" alt="Recent activity" width="49%"></picture>
</p>

所有图片都是仓库里的静态 SVG —— 没有第三方统计服务，不会 503，也没有脚本。
数字来自 GitHub Actions 每 6 小时的自查，浅色/深色跟随系统主题切换。

---

<p align="center">
  <a href="https://gitskins.blessc.com"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/gitskins-badge-dark.svg"><img src="./assets/gitskins-badge-light.svg" alt="Styled with GitSkins" height="32"></picture></a>
</p>
