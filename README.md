<h1 align="center">Soundtoys Little Alterboy - Vocal Pitch and Formant Shifter on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2ea44f?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Soundtoys Little Alterboy - vocal pitch shift, formant control, mono vocal doubling, DAW plugin</i></p>

<p align="center"><img src="./assets/cover.png" alt="Soundtoys Little Alterboy on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://cli-plus.github.io/soundtoys-little-alterboy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Soundtoys Little Alterboy

Soundtoys Little AlterBoy is a vocal processing plugin from Soundtoys that shifts pitch and formants, adjusts character, and adds doubling or hard-tuned effects in real time. It runs inside VST, VST3, or AAX hosts on Windows and processes monophonic vocal material.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Host | VST3 or AAX host, 64-bit | VST3 host with sidechain support |
| Storage | 300 MB free | 1 GB free |
| Material | Monophonic vocal or single-note source | Dry, isolated vocal take |

## Recipes

### Recipe 1: Shift a vocal down an octave

Lower a lead vocal by a full octave while keeping the attack natural.

1. Load Little AlterBoy on the vocal track and set the Pitch knob to -12 semitones.
2. Set the Mix knob to 100% so only the shifted signal is heard.
3. Adjust Formant toward the -5 mark to avoid the chipmunk reverse effect.
4. Automate the Pitch knob back to 0 on the final chorus if you want the original register.

**Gotcha:** Large downward shifts smear consonants, so trim the source to the steadier vowel passages.

### Recipe 2: Change vocal formant without moving pitch

Make a vocal sound larger or thinner while pitch stays locked.

1. Enable Formant Shift mode by clicking the Formant control and confirming the indicator lights.
2. Turn the Formant knob down for a darker, larger character or up for a thinner tone.
3. Leave the Pitch knob at 0 semitones to keep the original note.
4. A/B against the dry signal using the bypass switch before committing.

**Gotcha:** Formant shifts above +8 start to sound synthetic, so keep the move subtle on exposed verses.

### Recipe 3: Create a mono vocal double
​
Generate a tight doubler from a single take without recording a second pass.

1. Set Pitch to 0 and leave Formant at the center position.
2. Turn the Doubler control to around 30 to 40 percent and listen for width.
3. Pan the doubled output slightly from the dry lead in your host mixer.
4. Automate the Doubler amount down on quiet sections to keep the lead centered.
​
**Gotcha:** The doubler is mono and chorus-like, so avoid stacking it with other wideners on the same bus.

### Recipe 4: Hard-tune a vocal to the grid

Snap a performance into fixed pitch for a robotic, quantized sound.

1. Open the Mode selector and choose Hard Tune.
2. Set the Pitch knob to 0 and dial the Tune amount toward maximum.
3. Feed the vocal into the plugin with a clean, dry take and no other pitch correction before it.
4. Automate the Tune amount per phrase to keep chorus lines consistent.

**Gotcha:** Hard Tune glues notes to the nearest semitone, so wrong source notes stay wrong; fix them first.

### Recipe 5: Ride pitch with automation in the DAW

Move pitch over time for a riser, fall, or slide effect.

1. Click the Pitch knob to reveal its automation lane in your host, such as Ableton, FL Studio, or Cubase.
2. Draw an envelope from 0 to +7 semitones over one bar for a rise.
3. Set the Mix to 100% and confirm the slope is linear in the automation editor.
4. Copy the envelope to other sections and shift the range per song part.

**Gotcha:** Stepped automation curves at low buffer sizes cause zipper noise, so smooth the curve corners.

### Recipe 6: Resample through the plugin for a fixed pitch

Print a pitched part to audio so it is locked and reusable.

1. Route the Little AlterBoy track to a new audio track in your DAW and arm recording.
2. Set the desired Pitch and Formant values and record the full section.
3. Disable or remove the plugin from the new track after printing.
4. Slice the printed region and place it on the timeline where needed.

**Gotcha:** Print at least the same sample rate as the session to avoid resampling artifacts on the copy.

## FAQ
​
### Why does Little AlterBoy sound thin on chords?

Little AlterBoy processes monophonic material, so stacked notes or a full chord confuse its pitch tracking. Apply it to isolated vocal or single-note tracks.

### What plugin formats does Little AlterBoy use on Windows?

It installs VST3, VST2, and AAX versions depending on the license and host. Confirm your DAW scans the folder you selected during installation.

### Can I use Little AlterBoy as a live insert?

Yes, it works as a real-time insert, but latency depends on your host buffer. Set a low buffer for tracking and raise it for mixing.

### Why does the Formant knob do nothing on some sources?

Formant shifting needs a voiced or pitched source to track. Noise, room tone, or a full mix gives the detector nothing to lock onto.

## Notes
​
Soundtoys Little AlterBoy is a trademark of Soundtoys, Inc. This page is an independent guide and is not affiliated with or endorsed by Soundtoys. Features and menu labels can change between plugin versions.

<!-- m:e33314d698 -->

