<div align="center">
  <img src="https://github.com/PyFlat.png" width="88" alt="PyFlat" />
  <h1>PyFlat</h1>
  <p>
    Apps, tools and Macro Deck plugins by <a href="https://github.com/PyFlat-Studios-JS">Jonas</a> and <a href="https://github.com/PyFlat-JR">Johannes</a><br />
    Mostly Dart and Flutter, running on our own server
  </p>
  <p>
    <a href="https://discord.gg/Wq97cRAGb6"><img src="https://img.shields.io/badge/Discord-Join_us-5865F2?style=flat-square&logo=discord&logoColor=white" alt="Discord" /></a>
    <a href="#macro-deck-plugins"><img src="https://img.shields.io/badge/Macro_Deck-4_plugins-26527c?style=flat-square" alt="Macro Deck plugins" /></a>
  </p>
</div>

## Apps

Most of our apps live in private repositories. Questions, feedback and beta access go through our [Discord](https://discord.gg/Wq97cRAGb6).

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/ranked-tracker.svg" width="48" alt="" />
      <p><b><a href="https://fnrt.pyflat.com">Fortnite Ranked Tracker</a></b><br />
      Live ranked progress of Epic accounts, tournaments with leaderboards and qualification paths, and a loot pool read straight from the game files.</p>
      <p><a href="https://fnrt.pyflat.com"><img src="https://img.shields.io/badge/Web-Open-26527c?style=flat-square&logo=googlechrome&logoColor=white" alt="Web: Open" /></a></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/mealplanner.png" width="48" alt="" />
      <p><b><a href="https://mealplanner.pyflat.de">Mealplanner</a></b><br />
      Meal planning for families: suggest and vote on meals, track the pantry with barcode scanning and share shopping lists.</p>
      <p><a href="https://mealplanner.pyflat.de"><img src="https://img.shields.io/badge/Web-Open-26527c?style=flat-square&logo=googlechrome&logoColor=white" alt="Web: Open" /></a> <img src="https://img.shields.io/badge/iOS-TestFlight-26527c?style=flat-square&logo=apple&logoColor=white" alt="iOS: TestFlight" /> <img src="https://img.shields.io/badge/Android-Closed_test-26527c?style=flat-square&logo=android&logoColor=white" alt="Android: Closed test" /></p>
    </td>
  </tr>
</table>

## Macro Deck plugins

Plugins for [Macro Deck 3](https://macro-deck.app), the open-source macro pad for Windows, macOS and Linux.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/device-battery-info.svg" width="48" alt="" />
      <p><b><a href="https://github.com/PyFlat/Device-Battery-Info">Device Battery Info</a></b><br />
      Battery levels of your computer, Android phone, Bluetooth devices and gaming peripherals, right on your deck.</p>
      <p><a href="https://macro-deck.app/store/com.pyflat.device-battery-info"><picture><source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" /><img src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" alt="Open in the Macro Deck Store" height="36" /></picture></a></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/system-media.svg" width="48" alt="" />
      <p><b><a href="https://github.com/PyFlat/System-Media">System Media</a></b><br />
      Connects the Music Player widget to whatever is playing on your computer: Spotify, browsers, Apple Music and more.</p>
      <p><a href="https://macro-deck.app/store/com.pyflat.system-media"><picture><source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" /><img src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" alt="Open in the Macro Deck Store" height="36" /></picture></a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/printer-control.svg" width="48" alt="" />
      <p><b><a href="https://github.com/PyFlat/Printer-Control">Printer Control</a></b><br />
      Progress, temperatures, webcam and controls for your 3D printers, plus automations when a print starts or fails.</p>
      <p><a href="https://macro-deck.app/store/com.pyflat.printer-control"><picture><source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" /><img src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" alt="Open in the Macro Deck Store" height="36" /></picture></a></p>
    </td>
    <td width="50%" valign="top">
      <img src="https://raw.githubusercontent.com/PyFlat/.github/main/assets/system-hotkeys.svg" width="48" alt="" />
      <p><b><a href="https://github.com/PyFlat/System-Hotkeys">System Hotkeys</a></b><br />
      Global keyboard shortcuts as triggers for automations and widgets, even while another app has focus.</p>
      <p><a href="https://macro-deck.app/store/com.pyflat.system-hotkeys"><picture><source media="(prefers-color-scheme: dark)" srcset="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Dark.png" /><img src="https://assets.macro-deck.app/branding/Open%20in%20the%20Macro%20Deck%20Store%20Badge%20Light.png" alt="Open in the Macro Deck Store" height="36" /></picture></a></p>
    </td>
  </tr>
</table>

## Dart packages

Our servers and apps are written in Dart from end to end. These packages are shared between all of them:

| Package | What it does |
|---|---|
| [**dart_auth**](https://github.com/PyFlat/Dart-Auth) | Password hashing, JWT and TOTP for shelf servers |
| [**roomsocket**](https://github.com/PyFlat/Roomsocket) | Lightweight WebSocket server with rooms and a shelf adapter |
| [**pyflat_shared_utils**](https://github.com/PyFlat/Shared-Dart-Utils) | Logger, rate limiter, task scheduler and the lints we use everywhere |

## Built with

<p>
  <img src="https://skillicons.dev/icons?i=dart,flutter,postgres,docker,cs,dotnet,py&perline=7" alt="Dart, Flutter, PostgreSQL, Docker, C#, .NET, Python" />
</p>

<details>
  <summary><b>Older projects</b></summary>
  <br />

- [Plant The Bomb](https://github.com/PyFlat/Plant-The-Bomb), a Bomberman-style game in Python, and its [Map Builder](https://github.com/PyFlat/PTB-Map-Builder)
- [Mastermind](https://github.com/PyFlat/Mastermind)
- [Hangman](https://github.com/PyFlat/Hangman) and [Snake](https://github.com/PyFlat/Snake)

</details>
