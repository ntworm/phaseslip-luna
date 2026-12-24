# PhaseSlip for LUNA

![PhaseSlip](icon.png)

PhaseSlip is a LUNA Add On that aligns the phase between clips that recorded the same source. Pick a reference track, and it measures every clip of the other mics against it, then moves the audio inside each clip so the mics sum in time.

- Measures clip by clip, and proposes a cut in a pause when the delay changes inside a take.
- Can follow a delay that changes within a segment, in fractions of a sample, when it measures a better sum.
- Can correct phase in the low end, with one fixed filter per clip, for example when one mic has a low cut.
- Finds inverted polarity.
- You hear the original and the whole-sample alignment before anything is written. Apply uses one processed copy of the clip, with the continuous delay and the phase correction, only when the measured delay is stable and the sum gains at least 0.5 dB in a band between 60 Hz and 4 kHz and loses no more than 0.25 dB in any band up to 16 kHz. Otherwise it applies the slips.
- Nothing is written before you press Apply, and every Apply can be undone with LUNA's Undo.
- Runs on your computer: your audio never leaves it. It connects only for the license check with Gumroad, the version check and problem reports; LUNA asks you to allow it. Failure reports are off until you say yes: the first time you open PhaseSlip it asks once (Send failure reports / Don't send), and you can change it later in **Report a problem**. A report holds the error text, the Add On version, the system name and version, the license type and the last 20 console errors, with folders, e-mails and license keys taken out.

It is for engineers and producers who record or mix multi-mic sources in LUNA: drums, guitar amps with two mics, piano, choirs, and dialogue with boom and lavs.

## Try it, then buy it

- Free 20-day trial key: https://gabworm.gumroad.com/l/phaseslip-luna-trial
- License, US$19.90, one computer per key: https://gabworm.gumroad.com/l/phaseslip-luna
- One purchase covers the three editions: the same paid key also activates the Ableton Live extension and the standalone app.
- Manual: https://ntworm.github.io/phaseslip-desktop/manual/
- Install: get it from UA Universe, or download `PhaseSlip-LUNA-1.0.4.lunaaddon` from the [latest release](../../releases/latest) and double-click it. Open PhaseSlip, press **License** and paste your key. If you update from 1.0.2, PhaseSlip asks for your license key once. Open **License**, paste the same key and press **Activate**, with the computer online.

## Requirements

LUNA 3.1.1 or newer. Tested on Windows; the Mac build of LUNA is not tested yet, so reports from Mac are very welcome.

## License and support

PhaseSlip is commercial software. Using it means accepting the [End User License Agreement](EULA.txt). This repository holds only the release package; the source code is not public.

Support: gabwormtrad@gmail.com
