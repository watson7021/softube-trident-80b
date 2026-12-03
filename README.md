<h1 align="center">Softube Trident 80b - Analog Channel Strip Plugin for Windows 10/11</h1>

<p align="center"><i>A channel strip plugin that models the input, EQ, and output stages of the Trident 80B console. Mixing and tracking engineers reach for it when they want British console color on individual tracks without leaving the DAW.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ffa500?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="Softube Trident 80b on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://watson7021.github.io/softube-trident-80b/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Softube Trident 80b

Softube Trident 80b is a native audio plugin that recreates the channel section of the Trident 80B mixing console as a single insert. Softube built it from a licensed model of the original circuit rather than a generic analog flavor, so the EQ curves, filter slopes, and preamp drive follow the behavior of the hardware channel. It runs as a VST3, VST2, and AAX plugin inside a digital audio workstation, which distinguishes it from standalone console emulation suites that require their own host.

The plugin was made for the everyday work of tracking and mixing on Windows: shaping a vocal with the high and low shelving bands, cleaning up low-mid buildup with the parametric midrange, and pushing the output stage for gentle harmonic thickening. It sits on individual channels alongside your other inserts, so it occupies the same slot as a stock EQ and compressor and needs no separate routing.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB |
| GPU or network | Display at 1280x800, internet for activation | Display at 1920x1080, wired connection for license sync |
| Storage | 500 MB free for plugin and presets | 1 GB free on an SSD |
| Host | VST3, VST2, or AAX 64-bit plugin host | A current DAW that supports VST3 |

## What It Does

* Models the Trident 80B mic preamp stage, adding input gain and harmonic character before the EQ.
* Shapes tone with high and low shelving bands plus a sweepable parametric midrange.
* Cuts rumble and hiss with switchable high-pass and low-pass filters at the channel input.
* Drives the output stage into saturation for density and edge on drums, bass, and vocals.
* Stores and recalls full channel settings as presets inside the plugin window.
* Runs as a 64-bit VST3, VST2, or AAX insert inside your existing DAW session.
* Reports gain reduction and level changes visually so you can set drive by eye and ear.

## Why It's Useful

A stock DAW EQ can cut and boost, but it cannot give a snare the specific midrange push and top-end sizzle of a British console channel. Softube Trident 80b puts those curves in one window, so you stop stacking three plugins to approximate a sound you already know from records.

When you are tracking a full band, the preamp section lets you commit character to the recorded file instead of saving every decision for the mix. That reduces the number of plugins on each channel later and keeps sessions lighter as track counts climb.

The drive control is the practical part for many users. Instead of reaching for a separate saturator, you push the output stage until the source thickens, then back off. It is one knob that replaces a chain, and it keeps the console's voicing intact rather than piling a second color on top.

## Getting Started

1. Run the Softube installer and let it place the VST3, VST2, and AAX files in the default plugin folders.
2. Open Softube Central, sign in, and activate the Trident 80b license to your machine.
3. Launch your DAW and rescan plugins so the new entry appears in the insert list.
4. Insert Trident 80b on a vocal or drum track and set the input gain so the meter sits around the middle.
5. Sweep the midrange band across the source to find the frequency that needs cutting, then dial in a small boost on the high shelf.

## Common Tasks

**Shape a vocal with the EQ.** Insert the plugin on the vocal track, engage the high-pass filter around 80 Hz, cut 2 to 4 dB at the frequency where the voice sounds boxy, and add a gentle high shelf for air.

**Add console saturation to a drum bus.** Set input gain higher than unity, watch the output meter, and increase drive until the transients thicken. Trim the output fader so the bus level matches bypass.

**Commit preamp color while tracking.** Place the plugin on the record-enabled track, set the preamp gain so peaks stay below clipping, and print the take with the character baked in.

**Save a channel preset for a recurring source.** Dial in a setting you like on a bass or snare, click the preset menu, and save it under a name you will recognize next session.

## FAQ

### Does Trident 80b run without a Softube account?

You need a Softube account and an activated license to use the plugin. Activation happens through Softube Central and can be moved between machines from that app.

### Can I use Trident 80b in Reaper, Cubase, or Pro Tools?

Yes. It installs as VST3 and VST2 for hosts like Reaper and Cubase, and as AAX for Pro Tools. Check that your host is running the 64-bit version.

### Does the plugin add latency that needs compensating?

The plugin reports its latency to the host, so most DAWs compensate automatically. If you hear a timing offset, check that delay compensation is enabled in your DAW settings.

### Can I install Trident 80b on more than one Windows PC?

Your license allows installation on multiple machines tied to your account. Use Softube Central to manage which computers are activated at any given time.

## Notes

Softube and Trident are trademarks of their respective owners. Trident 80b is a Softube product; this page describes its Windows use and is not affiliated with the console's original manufacturer.