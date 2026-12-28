# Bias

Bias is a Mac application that adds Audio Unit effects to TASCAM Model mixers. Each channel is processed on the Mac and returned over USB, so the mixer's SD card records the finished sound. Bias supports the Model 12, 16, 24 and 2400.

**[Get Bias on the Mac App Store](https://apps.apple.com/app/id6817483036)**

- [Product page](https://www.symbia-labs.com/bias/), with the current price and version
- [Quick Start](https://www.symbia-labs.com/bias/docs/quickstart/), including the switch settings for each mixer
- [Documentation](https://www.symbia-labs.com/bias/docs/)
- [Bias Tape white paper](https://www.symbia-labs.com/bias/tape/)

## Requirements

- macOS 13 or later, on Apple silicon or Intel.
- A TASCAM Model 12, 16, 24 or 2400 connected directly to the Mac by USB.
- Audio Unit effects on the Mac.

## Avoiding feedback

Turn **REC OUT** off on any channel whose source switch is set to USB. On mixers with an MTR/USB SEND POINT menu, select PRE CMP. Without these settings the channel's output returns to its own input and feeds back. Bias mutes the loop within a fraction of a second. Lower your monitors when you first configure a channel.

## Beta builds

The [releases](https://github.com/Symbia-Labs/bias-releases/releases) in this repository are beta builds for the Model 2400 only, up to 1.0.0-rc.4 of September 22, 2026. They came before the App Store version, which is the current one. Builds from 1.0.0-rc.2 onward keep working after the beta ends on December 31, 2026. Earlier builds stop on that date.

Bias's source is not published. The "Source code" archives that GitHub attaches to each release contain only this README.

## Support

Select ⚠ at the top right of the app to open a prefilled message to **help@symbia-labs.com**. Nothing is sent without your action.

---

Bias is an independent product of Symbia Labs and is not affiliated with or endorsed by TEAC Corporation. TASCAM and Model 2400 are trademarks of TEAC Corporation.
