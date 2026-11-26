# lamiera 64

*superficie suonabile a 64 pulsanti*

A fork of [lamiera](https://github.com/phonk/lamiera) for the **DJ TechTools Midi Fighter 64**: the 8×8 grid of arcade buttons becomes a handpan seen from above. One HTML file, no dependencies, no install.

**▶ Play it: [phonk.github.io/lamiera64](https://phonk.github.io/lamiera64/)**

![lamiera 64](screenshot.png)

## Connect

Open the page in Chrome or Edge on a desktop, plug in the Midi Fighter 64 and press **enable** next to MIDI. The controller is found by name and its LEDs are taken over by the page; when you leave, they go back to the controller's own colours.

The Midi Fighter 64 must be on its factory map (bank 1, notes 36–99 on channel 3). If pressing a corner switches banks, turn off *Corner Button Bank Change* in the Midi Fighter Utility.

Without the controller, the grid on screen plays with mouse or touch, and the computer keyboard works as in lamiera.

## The grid is the pan

```
s  ⇧  8  9  9  7  s  s        ⇧  shift
s  8  8● 9● 9● 7● 7  s        D  ding
6  8  8● 9  9  7● 7  5        s  shell
6  6● 6  D  D  5  5● 5        ●  centre of a field
6  4  4  D  D  3  3  5
4  4● 4  2  1  3  3● 3
s  4  2● 2● 1● 1● 3  s
s  s  2  2  1  1  s  s
```

- Each cluster of buttons is a tone field, placed where it sits on a real handpan; the four in the middle are the **ding**.
- The button that carries the note name is the **centre** of its field: full fundamental. The buttons around it strike **towards the edge**: more octave and twelfth.
- The **corners** are the shell: a dry knock on the steel.
- The buttons have no velocity, so strength comes from the hand: press **two or three buttons of the same field together** (within 15 ms) for a bigger strike. The base strength is the **dynamics** control.
- With **percussion** past a third, a button **held down mutes** its note, like a finger resting on the pan.

## Light

Every strike sends amber rings across the buttons from where it landed, for as long as the note rings; the field that was struck lights up grey-white, the ding glows claret with the actual output level. The grid on screen mirrors the LEDs.

## Shift

The top-left button is **shift**: hold it for a moment, or tap it to latch, and the grid turns into the controls. Counting rows from the bottom:

| row | buttons |
|---|---|
| 1 | dynamics, 8 steps |
| 2 | brightness, 8 steps |
| 3 | roll, 8 steps |
| 4 | reverb, 8 steps |
| 5 | percussion, 8 steps |
| 6 | the last three scales · 8va down · 8va up · long tail · grit |
| 7 | the first eight scales |
| 8 | shift · · · · · soft · roll · damp |

8va, long tail, soft and roll latch on and off; damp silences everything.

## Sound

The same engine as lamiera: a modal resonator bank in an AudioWorklet, calibrated on recordings of real handpans, with double decay, the steel shell, the air cavity and finger muting. See the [lamiera README](https://github.com/phonk/lamiera#sound) for the measurements and sources. Audio and MIDI recording, MIDI in and out work as there.
