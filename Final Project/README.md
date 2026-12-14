# Final Project: Raspberry Jam

Members: [Neeha Ravula](https://github.com/neeharavula/Interactive-Lab-Hub/tree/Fall2026) (nr485), [Gaurav Patel](https://github.com/Gtpatel02/Interactive-Lab-Hub) (gp438), [Nishant Ray](https://github.com/Nishant-Ray/Interactive-Lab-Hub) (nr487)

---

## Table of Contents
1. [Concept](#1-concept)
2. [Timeline & Parts](#2-timeline-and-parts)
3. [Design](#3-design)
4. [Technical Development](#4-technical-development)
5. [Testing & Iteration](#5-testing-and-iteration)
6. [Final Demo](#6-final-demo)
7. [Reflections](#7-reflections)
8. [Team Contributions](#8-team-contributions)

---

## 1. Concept

### The Big Idea
> An interactive DJ turntable that lets anyone jam out and mix music using FX buttons and a vinyl disc with copper-tape pads.

### Inspiration
We all share a love for music, and one of us owns a Pioneer DJ set. This got us thinking: why not try to build one ourselves and put our own creative spin on it? We wanted to capture the hands-on experience of DJing while making it approachable for anyone, regardless of their musical background. Additionally, in a previous lab, we built a device that used copper tape for capacitive touch sensing, and we wanted to explore how we could reuse that technology to make the experience of mixing music more tactile, intuitive, and engaging. Having a spinnable and interactive disc immediately came to mind to make this vision a reality. Combining the classic look of a vinyl turntable with modern digital effects gave us an opportunity to explore creative ways of interacting with music while bringing together everything we learned throughout the course.

### User Experience
1. **Start:** The user presses the green **Play** button and a song from the playlist starts. The PiTFT shows the waveform and track info, and the OLED shows the BPM.
2. **Mix on the disc:** The user holds the copper pads on the vinyl. One freezes the record (like holding a real one), one scratches it back and forth, one stutters a slice of the beat (a beat roll), and one spins it backwards. Letting go puts the music back to normal.
3. **Effects:** The FX buttons skip to the next track or play an air horn over the music. The OLED spells out each effect while it's active.
4. **Adjust:** Sliding the NeoSlider fader changes tempo (the OLED displays the BPM, and the fader's LEDs show faster/slower), and turning the rotary encoder changes volume.
5. **Plan the next track:** The PiTFT shows which song is coming up next.
6. **End:** The red **Stop** button stops the music.

### Fall-back Plans
- **Scratching isn't responsive enough or copper ring doesn't work:** Switch to discrete gestures with the Adafruit APDS9960 gesture sensor. A clockwise swipe speeds up, a counterclockwise swipe slows down, and a fast back-and-forth plays a pre-recorded scratch sample
- **Real-time audio processing on the Pi is too slow:** Pre-render a few speed versions of each track (plus scratch samples) and switch between them
- **Minimum viable version:** Play/Stop buttons, center stop pad, effect pads that trigger sounds, and the screen showing the current track


---

## 2. Timeline and Parts

### Timeline
| Dates | Goal |
| :--- | :--- |
| Nov 9–11 | Submit concept and form team |
| Nov 16–18 | Sketches and draft 3D printing designs. Get audio playback and key buttons working with Pi |
| Nov 19–30 | Add additional hardware (NeoSlider, buttons, copper pads, rotary encoder) and code in FX |
| Week of Dec 1 | Functional check-off. Print out turntable deck, disc(s), and additional features as needed. Test and iterate. |
| Dec 7 | Presentation and demo |
| Dec 14 | Write-up and documentation due |

### Parts
| Part | Purpose | Have it? |
| :--- | :--- | :--- |
| Raspberry Pi 5 + power supply + microSD | Runs touch sensing, audio, and display | ✅ |
| Adafruit MPR121 capacitive touch sensor | Reads the copper-tape pads on the disc | ✅ |
| Copper foil tape + alligator clips | The four pad pairs on the disc | ✅ |
| SparkFun Qwiic buttons (green, red) | Play / Stop | ✅ |
| 2 more SparkFun Qwiic buttons | Extra FX buttons | ✅ |
| Adafruit rotary encoder + soft rubber knob | Volume control | ✅ |
| Adafruit NeoSlider (I2C, `0x30`) | Tempo fader; LEDs show faster/slower | ✅ |
| Adafruit Mini PiTFT + micro HDMI cable | Waveform and track info display (HDMI monitor if we need a bigger screen) | ✅ |
| SparkFun Qwiic OLED (I2C, `0x3C`) | Shows the current BPM | ✅ |
| Qwiic SHIM + Qwiic cable kit | Connects I2C devices to the Pi | ✅ |
| Breadboard | Wiring | ✅ |
| USB speaker | Audio output (the Pi 5 has no headphone jack; USB avoids Bluetooth lag when scratching) | ✅ |
| Bluetooth speaker | Backup audio output | ✅ |
| Adafruit APDS9960 gesture sensor | Backup input if the copper pads didn't work (not needed) | ✅ |

---

## 3. Design

### Sketches

**1. Initial concept**

We started with a single enclosure, with the displays and playback controls on the left and the record on the right. We planned to use a copper-tape ring around the record and a touch pad in the center.

![Initial turntable layout with a copper-tape ring and center pad](images/initial_sketch.jpg)

**2. User interactions**

We wanted users to drag a finger along the ring to scratch and hold the center pad to freeze playback. They could also slide the fader to change the tempo and press the FX buttons to trigger sounds.

![Hand gestures for scratching, freezing playback, adjusting tempo, and triggering effects](images/interaction_sketch.jpg)

**3. Revised design**

We split the mixer and turntable into separate enclosures and added a speaker stand. We replaced the ring and center pad with eight copper pads wired in four pairs, one pair each for hold, scratch, beat roll, and rewind.

![Revised layout with separate mixer and turntable enclosures, four pairs of copper pads, and a speaker stand](images/final_sketch.jpg)

### 3D Printing Designs

We designed and 3D printed nine parts to give Raspberry Jam the look of a classic turntable while making room for the electronics and controls.

![Nine 3D-printed Raspberry Jam components numbered 01 through 09 in a 3 by 3 grid](images/models_overview.png)

Each number matches the grid above. Click a filename to rotate and inspect the model on GitHub.

| Model | No. | 3D preview | Description |
| :--- | :---: | :--- | :--- |
| Deck | 01 | [deck.stl](models/deck.stl) | Supports the platter and tonearm, with cutouts for the two FX buttons and tempo slider. |
| Mixer case | 02 | [mixer_case.stl](models/mixer_case.stl) | Houses the Raspberry Pi and wiring, with vents and side openings for cables. |
| Mixer lid | 03 | [mixer_lid.stl](models/mixer_lid.stl) | Holds both displays, the Play and Stop buttons, and the volume knob in place. |
| Platter | 04 | [platter.stl](models/platter.stl) | Has vinyl-style grooves and eight recessed sections around the rim for the copper pads. |
| Platter sensor | 05 | [platter_sensor.stl](models/platter_sensor.stl) | Keeps the same eight pad recesses and adds a circular opening in the center. |
| Speaker stand | 06 | [speaker_stand.stl](models/speaker_stand.stl) | Cradles the USB speaker on a flat base to keep it from rolling. |
| Tonearm | 07 | [tonearm.stl](models/tonearm.stl) | Recreates the look of a record player’s arm, with a small pivot hole near one end. |
| Tonearm base | 08 | [tonearm_base.stl](models/tonearm_base.stl) | Mounts the tonearm to the deck with a raised peg that fits the pivot hole. |
| Tonearm rest | 09 | [tonearm_rest.stl](models/tonearm_rest.stl) | Supports the arm in a small notch beside the platter. |

---

## 4. Technical Development

### System Architecture
**Hardware:** how each part connects to the Raspberry Pi

```mermaid
flowchart LR
    laptop["💻 Laptop<br/>SSH terminal"]
    pi["Raspberry Pi 5"]
    speaker["🔊 USB speaker"]

    subgraph qwiic["I2C bus: Qwiic chain (every address unique)"]
        direction LR
        tft["Mini PiTFT<br/>Qwiic port"]
        stop["Red Stop button<br/>0x6E"]
        play["Green Play button<br/>0x6D"]
        slider["NeoSlider<br/>0x30"]
        mpr["MPR121 touch sensor<br/>0x5A"]
        fx2["FX button 2: air horn<br/>0x6C"]
        fx1["FX button 1: next track<br/>0x6F"]
        enc["Rotary encoder<br/>0x36"]
        oled["Qwiic OLED<br/>0x3C"]
        tft --> stop --> play --> slider --> mpr --> fx2 --> fx1
        tft -.-> enc
        tft -.-> oled
    end

    disc["Vinyl disc<br/>8 copper pads = 4 pairs<br/>stop · scratch · roll · rewind"]

    laptop -- "SSH / Wi-Fi" --> pi
    pi -- "GPIO header: SPI screen + I2C" --> tft
    pi -- "USB audio" --> speaker
    mpr -- "one electrode per pad pair" --- disc
```

**Software:** what each file does while the deck is running

```mermaid
flowchart LR
    subgraph inputs["Inputs"]
        hw["hardware.py<br/>buttons · encoder · slider"]
        pads["pads.py<br/>disc pads → platter value"]
    end

    subgraph files["Files"]
        tracks["tracks/<br/>songs + tracks.json BPM/key"]
        horn["effects/Airhorn.mp3"]
    end

    main["main.py<br/>main loop, every ~5 ms"]

    subgraph audio["audio_engine.py: Deck"]
        deck["playhead speed =<br/>tempo × platter<br/>+ volume, loops, one-shot sounds"]
    end

    subgraph outputs["Outputs"]
        speaker["🔊 USB speaker"]
        oledout["OLED<br/>BPM or effect word"]
        leds["Button + slider LEDs"]
        tftout["PiTFT via display.py<br/>song · waveform · next song<br/>own thread, 12 fps"]
        term["Terminal via terminal_ui.py<br/>songs · spinning disc · readings"]
    end

    hw --> main
    pads --> main
    tracks --> main
    horn --> main
    main -- "load, play/stop,<br/>tempo, volume, platter, trigger" --> deck
    deck -- "audio callback" --> speaker
    main --> oledout
    main --> leds
    main --> term
    deck -- "playhead position" --> tftout
    deck -- "playhead position" --> term
```

- **Qwiic chain:** PiTFT Qwiic port → red Stop button (`0x6E`) → green Play button (`0x6D`) → NeoSlider (`0x30`) → MPR121 touch sensor (`0x5A`) → FX button 2 (`0x6C`, air horn) → FX button 1 (`0x6F`, next track), plus the rotary encoder (`0x36`) and OLED (`0x3C`). Order doesn't matter, but every address must be unique. We changed the button addresses as needed with [`set_button_address.py`](set_button_address.py)
- **Disc pads:** the disc has 8 copper pads wired in 4 neighbouring pairs; each pair is one MPR121 electrode. [`pads.py`](pads.py) maps electrodes to functions (`PAD_FUNCTIONS`), sets the OLED words (`LABELS`), and has the timing settings (scratch speed, roll length, rewind speed)
- **PiTFT:** everything on the screen is drawn in `_draw()` in [`display.py`](display.py); colors and sizes are constants at the top of the file

### Software & Code
| File | Description |
| :--- | :--- |
| [`lets_jam.sh`](lets_jam.sh) | One-command start: turns on the venv, frees the PiTFT, runs `main.py --device USB` |
| [`main.py`](main.py) | Runs the deck: connects the buttons, encoder, NeoSlider, OLED, and PiTFT to the audio engine |
| [`pads.py`](pads.py) | Disc touch pads (MPR121): stop, scratch, beat roll, and rewind |
| [`display.py`](display.py) | PiTFT screen: current song, scrolling waveform, and the next song |
| [`terminal_ui.py`](terminal_ui.py) | Live terminal panel: current/next song, a spinning ASCII record, and volume, tempo (BPM), and FX |
| [`audio_engine.py`](audio_engine.py) | Virtual record deck: variable-speed, reverse (scratch), and stop playback, plus a built-in demo beat |
| [`hardware.py`](hardware.py) | I2C addresses and wrappers for each Qwiic part |
| [`hw_test.py`](hw_test.py) | Checks every part on the I2C bus and shows live readings |
| [`set_button_address.py`](set_button_address.py) | Changes a Qwiic button's I2C address (needed for every button after the first) |
| [`requirements.txt`](requirements.txt) | Python libraries |
| `tracks/` | Music files (`.wav`/`.flac`/`.mp3`) and optional `tracks.json` with each track's BPM/key |

### Other Notes

**USB speaker:** its own volume is set to 50% (`amixer -c 2 sset PCM 50%`, then `sudo alsactl store` to keep it after reboots); the encoder controls volume below that.

**First-time installation** (on the Pi, in `Final Project` folder):
```bash
sudo apt install -y libportaudio2 libsndfile1   # system libraries for audio
python3 -m venv .venv                           # create the virtual environment
source .venv/bin/activate
python3 -m pip install -r requirements.txt      # Python libraries
python3 hw_test.py                              # every part should say OK
```
After that, [`./lets_jam.sh`](lets_jam.sh) starts the deck (see [Final Demo](#6-final-demo)).

**Adding music:** put `.mp3`/`.wav` files in [`tracks/`](tracks/). They play in filename order. Add each track's BPM and key to `tracks/tracks.json` so the screens can show them:
```json
{"Party Rock Anthem - LMFAO.mp3": {"bpm": 130, "key": "F minor"}}
```

---

## 5. Testing and Iteration

### Test Plan

We wanted to see how easily someone could pick up Raspberry Jam and what they would want to do with the disc once they got the music playing. We planned to have each participant start a song, adjust the volume and tempo, try the disc and FX buttons, and switch tracks. We also wanted to find out which controls needed an explanation and what features would make them want to keep playing.

### Testing

| Participant | Date | Observations and Feedback |
| :--- | :--- | :--- |
| Ethan N. | Dec 3 | Ethan was excited about the idea, especially since he's into music and DJing. He felt the disc was a little plain and suggested adding two effects he uses when DJing, beat roll and rewind. |
| Abishek C. | Dec 4 | Abishek liked how interactive the deck was and said that, as a music lover, he could see himself using it. He suggested adding more songs and improving ventilation around the Raspberry Pi since it seemed to be getting warm. |

### Changes Made

- **Dropped the copper-tape ring for four touch pads.** Our original design had a copper ring around the disc: dragging a finger around it would scratch or change the speed, and a pad in the center would stop the record. We replaced it with four pad pairs on the disc, each with its own effect (stop, scratch, beat roll, rewind). A ring can only really do one thing, moving the record, so it limited the deck to stopping and scratching. Separate pads let us add more DJ moves while keeping the disc just as hands-on. The scratch is now a built-in back-and-forth motion instead of following the finger.
- **Expanded the playlist.** We added more songs, bringing the playlist to five tracks so users could try the same effects at different tempos.
- **Added vents to the mixer case.** We updated the 3D model of the enclosure to give air more room to circulate around the Raspberry Pi.

---

## 6. Final Demo
Here is the video of our final demo! Be sure that the video player is unmuted when playing the video.

https://github.com/user-attachments/assets/42d2a225-2a47-4e6f-9a46-808104e0171c

Here is how the setup looks!

![alt text](setup.jpeg)

Here is a video of people using it during demo day!

https://github.com/user-attachments/assets/36bdcba0-5d51-420a-8ebb-ccb93ea2eb57


### Running the deck
SSH into the Pi (under the `Final Project` folder), then run [`lets_jam.sh`](lets_jam.sh) to start the experience. Press **Ctrl+C** to quit.

### Controls
| Control | What it does |
| :--- | :--- |
| **Green button** | Play / Resume |
| **Red button** | Stop |
| **Rotary Encoder** | Volume: Starts at 50%; clockwise = louder. One full turn covers 0% to 100% |
| **FX button 1** (`0x6F`) | Skips to the **next track** (loops through all songs loaded in `tracks/`) |
| **FX button 2** (`0x6C`) | Plays **air horn** effect over the music (from [`effects/Airhorn.mp3`](effects/)) |
| **NeoSlider** | Tempo: −25% to +25% (the middle zone is the original speed). BPM is shown on the OLED. |
| **Disc pads** (MPR121) | Four touch pads, activated when touched/held down: **stop** (freeze the record), **scratch** (rocks back and forth), **beat roll** (stutters a slice of the beat), **rewind** (spins backwards fast). Let go and the music carries on |

### Terminal UI
Displays the song that's playing and the one up next, with a spinning record animation that follows the interaction on the deck (stops, speeds up, rewinds, etc. based on user actions), the volume and tempo (BPM and % change), and active FX along the bottom.

![alt text](<terminal-ui.png>)

### Troubleshooting
| Problem | Fix |
| :--- | :--- |
| A button doesn't respond but `hw_test.py` says OK | Two buttons probably share an address. Unplug all but the new one, run `python3 set_button_address.py 0x6B` (any free address), and add it to `ADDR` in [`hardware.py`](hardware.py) |
| PiTFT flickers or shows the IP screen | `sudo systemctl stop piscreen.service` (`lets_jam.sh` does this for you) |
| `ModuleNotFoundError` | Activate `.venv` first, then `python3 -m pip install -r requirements.txt` |
| `Permission denied` running `./lets_jam.sh` | `chmod +x lets_jam.sh` once, or run `bash lets_jam.sh` |

---

## 7. Reflections

One of the most rewarding parts of this project was seeing all the individual concepts we learned throughout the semester come together into a single, functional device. From capacitive touch sensing and I2C communication to real-time audio processing and 3D printing, Raspberry Jam gave us the opportunity to combine hardware, software, and physical design while working on something we were all genuinely excited about.

One of our biggest takeaways was the importance of designing around the user experience. We initially envisioned a continuous copper-tape ring that would mimic scratching a real vinyl record. Through prototyping and user feedback, we realized that individual touch pads would give users more creative freedom while still preserving the hands-on experience we wanted. Eventually, watching people experiment with different combinations of effects during our demo was especially rewarding.

We also learned how much planning goes into integrating hardware into a physical enclosure. Accounting for component dimensions, wiring, cable routing, ventilation, and accessibility made the fabrication process more involved than we initially anticipated. If we were to start over, we would prototype the physical components earlier and leave more time for multiple iterations of our 3D prints, as we underestimated how many times we would need to reprint to account for printer failures or misjudgements.

Given more time, we would love to expand Raspberry Jam into a two-deck system with a crossfader, allowing users to mix two songs simultaneously and transition between them like a traditional DJ setup. We would also explore adding more customizable effects and integrating with the Spotify API so songs don't have to be manually uploaded.

Overall, Raspberry Jam was a fun way to bring our shared love for music into the classroom and explore how physical interactions can make digital experiences more engaging.

---

## 8. Team Contributions

| Member | Contributions |
| :--- | :--- |
| Neeha Ravula | Built the audio engine, from loading to playing tracks; hardware controls including Qwiic connections and code for all controls (Play/Stop and FX buttons, NeoSlider, rotary encoder); terminal UI and scripts |
| Gaurav Patel | Worked on fabrication, 3D-printing designs and printing; wiring the touch pads by adding the copper tape to the discs and making sure they work with the touch sensor and code; user testing with participants |
| Nishant Ray | Created prototype sketches, set up displays for the PiTFT and OLED interfaces (waveform, track info, next song's key/BPM); Raspberry Pi enclosure setup; user testing with participants; written reflections in the README |
| All of us | Ideation and initial design, plus visual and written documentation |
