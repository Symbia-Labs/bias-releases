# Bias

A tape-machine view for the TASCAM Model 12, 16, 24 and 2400, on the Mac. A meter bridge of every channel against the recorder's tracks, a deck and counter that follow the recorder, Audio Unit inserts on the strips that print to the SD card, Bias Tape (our own multitrack tape model) in the tape slot, markers and takes against the recorder's timecode, MIDI control of the plugins, and an MCP server so an agent can work the session. The mixer's own recorder stays the tape machine; Bias follows it.

This repository holds the downloads and release notes. Bias's source is not published; the "Source code" archives GitHub attaches to each release contain only this README.

**[Get Bias on the Mac App Store](https://apps.apple.com/app/id6817483036)** — $9.99, one-time purchase. The builds under [releases](https://github.com/Symbia-Labs/bias-releases/releases) are earlier betas and support only the Model 2400.

## Requirements

- macOS 13 or later, on Apple Silicon or Intel (one universal app, from 1.0.0-rc.3).
- A TASCAM Model 12, 16, 24 or 2400 connected to the Mac by USB. The beta builds need a Model 2400.
- Audio Unit effects on the Mac for the inserts.

## Installing

These steps are for the beta builds. They are signed with our Developer ID and notarized by Apple, so they open without a Gatekeeper warning.

1. Open the DMG and drag **Bias** to Applications.
2. On first launch macOS asks to let Bias use the **microphone**. Click **Allow**. The inserts run on the 2400's USB channels, which macOS treats as audio input.

Builds downloaded before September 21, 2026 were unsigned. Installing a signed build over one of those keeps your settings, and macOS asks for the microphone once more.

## Before using inserts

On the Model 2400, each strip's **INPUT SEL** and **REC OUT** switches decide what Bias hears, what the strip plays and what goes to tape. For the other mixers, see the [documentation](https://www.symbia-labs.com/bias/docs/). On a mixer with an MTR/USB SEND POINT menu, set every channel to PRE CMP before arming, or the channel feeds back.

| Goal | INPUT SEL | REC OUT |
| --- | --- | --- |
| Track through inserts and print them | USB | Off |
| Play back what was printed | MTR | Off |
| Straight input, no inserts | MIC/LINE | Off |

**Never set INPUT SEL to USB with REC OUT on.** The 2400 then sends the strip's USB return back to the Mac, Bias processes its own output, and the strip builds into loud noise. Bias watches for this and mutes the strip's return within a fraction of a second, but keep monitors down the first time you set a strip up.

## Beta terms

Everything in the beta builds is free until the end of the beta, the date shown under the gear at the top right → **License** (December 31, 2026). After that they keep working. Nothing is locked either way.

Builds before 1.0.0-rc.2 stop working on their date; install a newer one from this page.

## Reporting a problem

Click the ⚠ at the top right of the app. Your mail app opens with a report to **help@symbia-labs.com** already filled in. Nothing is sent automatically.

---

Bias is an independent product of Symbia Labs and is not affiliated with or endorsed by TEAC Corporation. TASCAM and Model 2400 are trademarks of TEAC Corporation.
