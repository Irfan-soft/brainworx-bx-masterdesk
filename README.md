<h1 align="center">Brainworx Bx Masterdesk - Mastering Console Plugin for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-4c9a2a?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Brainworx Bx Masterdesk - mastering console, 5-band EQ, mid/side processing, stereo width</i></p>

<p align="center"><img src="./assets/cover.png" alt="Brainworx Bx Masterdesk on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Windows Setup Button</h2>

<p align="center">
  <a href="https://irfan-soft.github.io/brainworx-bx-masterdesk/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Brainworx Bx Masterdesk

Brainworx Bx Masterdesk is a mastering console plugin from Brainworx for Windows DAWs. It combines a 5-band EQ, stereo width control, and mid/side processing in a single insert for finishing mixes on the master bus.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core x86-64 | Quad-core x86-64 |
| RAM | 4 GB | 8 GB |
| Display | 1280x800 | 1920x1080 or higher |
| Storage | 500 MB free | 1 GB free |
| Plugin formats | VST3, AAX Native | VST3 in a 64-bit DAW |

## Recipes
​
### Recipe 1: Insert the plugin on your master bus

Load Bx Masterdesk as the final insert so the console shapes the full mix.

1. Open your DAW's mixer and select the master output track.
2. Add an insert slot and choose Brainworx Bx Masterdesk from the VST3 list.
3. Confirm the plugin window opens and the meters respond to playback.
4. Leave the plugin bypassed until you finish setting levels upstream.

**Gotcha:** Placing it before a limiter means the limiter reacts to your EQ moves, so decide the insert order first.
​
### Recipe 2: Shape low end with the 5-band EQ

Use the low shelves and bands to tighten subbass and clean up mud.

1. Enable the low band and set it to a shelf below 80 Hz.
2. Cut 2 to 3 dB around 250 Hz to remove boxiness.
3. Sweep the low-mid band while the mix loops to find the muddy spot.
4. A/B the EQ with the bypass button to keep only moves that help.

**Gotcha:** Wide boosts on the low bands eat headroom fast, so recheck output level after every change.

### Recipe 3: Set stereo width for the master

Adjust width without collapsing mono compatibility.

1. Open the stereo width control and note the current percentage.
2. Nudge width up in small steps while listening on headphones.
3. Switch the mix to mono and check that key elements stay audible.
4. Back off width until the mono fold-down holds together.

**Gotcha:** Width above 100 percent can phase-cancel centered bass, so keep the low band narrow.
​
### Recipe 4: Process mid and side independently

Treat center and sides separately to control vocal focus and reverb tails.
​
1. Switch the console to mid/side mode.
2. Boost the mid channel slightly to firm up vocals and kick.
3. Cut the side channel in the low frequencies to keep bass mono.
4. Compare mid/side balance against the linked stereo state.

**Gotcha:** Heavy side-channel EQ can make cymbals and reverb lopsided, so check the balance in context.

### Recipe 5: Save and recall a master chain preset

Store your finishing settings as a preset for the next project.

1. Dial in your EQ, width, and mid/side settings on a finished mix.
2. Open the plugin preset menu and choose Save As.
3. Name the preset after the genre or project type.
4. Load it on a new master bus and adjust only the EQ to fit.

**Gotcha:** A preset saved from a loud mix may overdrive a quieter one, so reset gain staging after loading.

### Recipe 6: Compare processed and bypassed output

Use level-matched bypass to judge whether the console is helping.

1. Trim the plugin output so bypassed and active loudness match.
2. Loop a dense section of the mix.
3. Toggle bypass repeatedly without watching the screen.
4. Keep the settings only if the processed version wins blind.

**Gotcha:** Louder always sounds better, so match levels before you trust any A/B result.

## FAQ

### Does Bx Masterdesk run as VST3 and AAX on Windows?

Yes. It installs as a 64-bit VST3 and AAX Native plugin, so it loads in DAWs that support either format.

### Can I use Bx Masterdesk on individual tracks instead of the master?

It works on any insert, but the width and mid/side controls are designed for full-mix use and can behave oddly on single sources.

### Does the plugin add latency that needs compensation?

It reports its latency to the host, so keep plugin delay compensation enabled in your DAW to avoid timing drift.

### Can I automate the EQ and width controls?

Yes. Every control is exposed for host automation, so you can ride width or EQ bands across a song section.

## Notes

Brainworx and Bx Masterdesk are trademarks of Brainworx. Windows is a trademark of Microsoft Corporation. Plugin formats and host compatibility are set by the vendor, so confirm the current release notes before updating your DAW.

<!-- m:02b7325a7b -->

