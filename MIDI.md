# Overview of MIDI
## Introduction
We’re employing [MIDI](https://www.midi.org/specifications) as our method of outputting actual sound from the “instruments” we’re developing. MIDI, short for “Musical Instrument Digital Interface” is the sole standard by which electronic instruments, computers, and software communicate and share musical information. Put simply, MIDI is how digital music is produced and played. MIDI on its on is just data - it contains no sounds or music, only numbers, which then need to be interpreted by software or a hardware controller into actual sound. The most common way to accomplish this is through a DAW (digital audio workstation), such as [Garageband](https://www.apple.com/mac/garageband/) or [Ableton Live](https://www.ableton.com/en/live/). These programs allow musicians to quickly edit MIDI data through a visual interface, as well as specify what particular sound the MIDI should output through. Essentially, a DAW allows you to decide if you want your MIDI notes to sound like they were played by a guitar, or a piano, or a Skrillex-style dubstep bass.
## MIDI Commands
There is a staggering amount you can do with MIDI, but for our purposes, 


# MIDI and Our Project
What this means for our project is that we can take the action of a user strumming a broom handle, and translate that into MIDI data, which we can then feed through a DAW to produce a realistic-sounding guitar chord.