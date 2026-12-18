# PhaseSlip for LUNA

![PhaseSlip](icon.png)

When close mics, overheads, a room mic, or a boom and lavs record the same source, each one hears it a little late. In the mix those delays cancel parts of the sound: the kick loses its weight, the snare gets hollow, a voice turns metallic. Fixing it by hand means zooming into the waveforms and nudging clip after clip.

PhaseSlip is a LUNA Add On that does it for you. Pick a reference track, and it measures every clip of the other mics against it, sample by sample, then slips each clip by whole samples so the mics sum in time.

- Measures clip by clip, and proposes a cut in a pause when the delay changes inside a take.
- Finds inverted polarity.
- You hear the original and the aligned version before anything is written.
- Nothing is written before you press Apply, and every Apply can be undone with LUNA's Undo.
- Runs on your computer: your audio never leaves it. It connects only for the license check with Gumroad, the version check and problem reports; LUNA asks you to allow it. Failure reports are off until you say yes: the first time you open PhaseSlip it asks once (Send failure reports / Don't send), and you can change it later in **Report a problem**. A report holds the error text, the Add On version, the system name and version, the license type and the last 20 console errors, with folders, e-mails and license keys taken out.

It is for engineers and producers who record or mix multi-mic sources in LUNA: drums, guitar amps with two mics, piano, choirs, and dialogue with boom and lavs.

## Open beta

PhaseSlip for LUNA is in open beta: it is free to try and not on sale yet. Get a free 20-day key, use it on your real sessions, and tell me what broke or what you miss with **Report a problem**, at the top of the PhaseSlip window. The paid release comes after the beta.

- Free 20-day key: https://gabworm.gumroad.com/l/phaseslip-luna-trial
- Install: get it from UA Universe, or download `PhaseSlip-LUNA-1.0.2.lunaaddon` from the [latest release](../../releases/latest) and double-click it. Open PhaseSlip, press **License** and paste your key.

## Requirements

LUNA 3.1.1 or newer. Tested on Windows; the Mac build of LUNA is not tested yet, so reports from Mac are very welcome.

## License and support

PhaseSlip is commercial software. Using it means accepting the [End User License Agreement](EULA.txt). This repository holds only the release package; the source code is not public.

Support: gabwormtrad@gmail.com
