# Overview of MIDI
### Introduction
We’re employing [MIDI](https://www.midi.org/specifications) as our method of outputting actual sound from the “instruments” we’re developing. MIDI, short for “Musical Instrument Digital Interface” is the sole standard by which electronic instruments, computers, and software communicate and share musical information. Put simply, MIDI is how digital music is produced and played. MIDI on its own is just data - it contains no sounds or music, only numbers, which then need to be interpreted by software or a hardware controller into actual sound. The most common way to accomplish this is through a DAW (digital audio workstation), such as [GarageBand](https://www.apple.com/mac/garageband/) or [Ableton Live](https://www.ableton.com/en/live/). These programs allow musicians to quickly edit MIDI data through a visual interface, as well as specify what particular sound the MIDI should output through. Essentially, a DAW allows you to decide if you want your MIDI notes to sound like they were played by a guitar, or a piano, or a Skrillex-style dubstep bass.
### MIDI Commands
There is a staggering amount you can do with MIDI, but we'd like to highlight a certain few commands that we plan on using to create realistic sounding performances.
- **Note On:** specifies that a note has been played. This includes the specific note and its velocity (how hard it was played - this is usually used to indicate volume, and subtle changes in timbre).
- **Note Off:** specifies that a note is done playing. Combined with Note On, these commands allow a note to be played for a certain duration.
- **Control Change:** indicates that some sort of control has been turned on. These are usually effects like reverb, chorus, portamento, sustain, etc.
- **Pitch Bend:** signals that the pitch of the note has been bent up or down (creating an effect like a guitar playing bending a string).
- **Program Change:** changes a "patch" or "preset" within a synthesizer or sampler. This will be used to change the sound of a guitar or keyboard, for example.

### More on MIDI
As you may have realized by now, MIDI is both incredibly powerful and incredibly complicated. For more information, take a look at some of the helpful sources we've found below:
- [_What is MIDI_](http://emerald.tufts.edu/programs/mma/ctfm/WhatIsMIDI2017.pdf), Paul Lehrman, PhD (Tufts University)
- [_MIDI Tutorial_](https://www.cs.cmu.edu/~music/cmsip/readings/MIDI%20tutorial%20for%20programmers.html), Carnegie Mellon School of Computer Science
- [_How MIDI Works_](https://entertainment.howstuffworks.com/midi.htm), Dave Roos (HowStuffWorks)
- [_MIDI Basics - Common Terms Explained_](https://www.noterepeat.com/articles/how-to/213-midi-basics-common-terms-explained), NoteRepeat


# MIDI and Our Project
What this means for our project is that we can take the action of a user strumming a broom handle, and translate that into MIDI data, which we can then feed through a DAW to produce a realistic-sounding guitar chord.
![MIDI Diagram](https://github.com/jackosx/CAMP/blob/master/docs/assets/MIDI%20Diagram.jpeg)
The same general process will be used to create other instruments later in the project (such as drums, bass, and possibly a keyboard). The beauty of MIDI is that if we want to add instruments, we can just create a new MIDI channel and apply a different synthesizer or sampler. Of course, we need a way to create and play MIDI files through GarageBand in real time.
### RtMidi
As its creators put it:
> [RtMidi](http://www.music.mcgill.ca/~gary/rtmidi/index.html) is a set of C++ classes that provides a common API for realtime MIDI input/output RtMidi significantly simplifies the process of interacting with computer MIDI hardware and software.

We will actually be using [Python-RtMidi](https://spotlightkid.github.io/python-rtmidi/), a Python binding for the RtMidi library implemented using Cython. This way, its drastically easier to create and edit MIDI in realtime as each user plays their "instruments". For example, here's sample code from the Python-RtMidi site that opens the first available MIDI output and plays a single middle C note on channel 1:
```python
import time
import rtmidi

midiout = rtmidi.MidiOut()
available_ports = midiout.get_ports()

if available_ports:
    midiout.open_port(0)
else:
    midiout.open_virtual_port("My virtual output")

note_on = [0x90, 60, 112] # channel 1, middle C, velocity 112 (out of 127)
note_off = [0x80, 60, 0]
midiout.send_message(note_on)
time.sleep(0.5)
midiout.send_message(note_off)

del midiout
```
We're also looking into some of the [MIDI programming sources](https://www.midi.org/17-the-mma/98-midi-programming-and-diy-tools) listed on the official MIDI association website, such as the [Kinect MIDI Controller](https://archive.codeplex.com/?p=kinectmidicontroller), which allows you to "use a Kinect Sensor as a MIDI controller for your DAW." Currently, we're thinking this may be a fantastic way to implement the drums in our virtual band.