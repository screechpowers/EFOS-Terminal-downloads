# EFOS

TERMINAL \>\_

Manual for Ableton Move (Schwung module), version 0.118.226 (15 December 2026)

![EFOS Terminal on the Move: pads, knobs and buttons](device.png)

EFOS Terminal is a generative instrument for the Ableton Move layout: eight tracks that write their own rhythms, melodies and sounds, and that you steer, mutate and perform. It runs on the Move as a Schwung module and takes over the whole Move: screen, pads, knobs and buttons.

## 1 The Move

EFOS Terminal takes over the whole Move. Below are the Move's buttons and what they do in EFOS; the screen and the rest of this manual use the EFOS names in CAPS.

| Part | What it does |
| Screen | Shows the page you are on: eight knob values, and a bottom line with status or the last action. On track pages it reads LEN and CLOCK; on ENGINE pages with a NOISE knob also the noise colour (WHITE, PINK, BROWN, BLACK). |
| 8 knobs | The eight values of the current page. **Touch** a knob to see its full name and value on the bottom line. Some knobs have a second value under SHIFT (see each page). |
| Volume knob | Master volume. Never stored in presets. |
| Jog wheel | TEMPO (40 to 240 BPM): 1 BPM per click, SHIFT = 0.1 BPM. In the menu and in PRESETS it scrolls the list. Press the jog = confirm; with no menu open it opens MENU \> ENGINE for the selected track; while a step is held it opens TRIG CONDITIONS for that step. |
| Track buttons (4, left of the pads) | The four keys, top to bottom: TRIGGERS, PITCH, ENGINE, PERF. A press opens page 1 of that key: the page you play on. Press the same key again for its next page; after the last page it goes back to page 1. |
| Pads, 4 rows of 8 | The top row (row 1 in this manual) is always the eight tracks, on every page: the selected track is white and flashes its own colour on each hit, the others show their own colour and flash white on a hit. The flash is short (25 ms); a hit that comes while it still lights goes dark for a moment first, so fast hits and rolls show as separate flashes. Rows 2 to 4 change per page. |
| TRIG CONDITIONS | As on Elektron boxes: a condition per step decides whether it plays. Hold a step: the screen says PRESS JOG FOR TRIG CONDITIONS (or the step's condition). Hold the step and press the jog: the categories open (TRIG CONDITIONS T1 STEP 5: OFF, %, A:B, FILL, PRE, NEI, 1ST, LAST; NOW = the current one); turn the jog to pick, press the jog to open it, \< = cancel. You may let go of the step now. OFF clears the condition at once. In a category the knobs set it, and every turn counts at once: % = knob 1 PROB (1 to 99 %, starts at 50 %); A:B = knob 1 A and knob 2 B (B 2 to 8, A never above B, starts at 1:2; the screen says TURN KNOB 1 = A, KNOB 2 = B); FILL, PRE, NEI, 1ST, LAST = knob 1 NOT (off or on). Press the jog or \< when you are done. A condition on an empty step puts the step there; turning a step off clears it; COPY takes it along. The choices: **OFF**; **1 % … 99 %** the chance that the step plays (the track's PROB still counts as well); **A:B** (1:2 … 8:8): plays on pass A of every B passes of the track since PLAY (1:4 = the first of every 4); **FILL / NOT FILL**: only while FILL (TRIGGERS row 2 pad 5) is held / only while it is not; **PRE / NOT PRE**: only when the last other condition on this track was met / was not; **NEI / NOT NEI**: the same, but from the track before (T2 looks at T1; T1 has none, so NEI never plays there); **1ST / NOT 1ST**: only on the first pass after PLAY / never on it; **LAST / NOT LAST**: only in the bar before a preset change (a load waiting for the bar, or the PRESET LOOPER moving on) / never there. A step whose condition is not met counts as an empty step (also for tracks that listen to it). With the menu open, pressing another step switches to that step. |
| 16 step buttons | The steps of the selected track (or other functions per page). \< \> (Left / Right) switch step pages for tracks longer than 16; SHIFT + \< \> nudges the selected track's pattern one step (not on PERFORM). The screen shows the page (STEPS 17-32 (2/4)); \< and \> light up only when there is a page that way. Hold a step and turn a knob (not on PITCH): the value goes to that step only (a P-LOCK), for example PROB 50 % on one hit; the knob itself stays where it was for the other steps. An empty step that gets a P-lock goes on; a step that was on stays on. While you hold the step, the knob's own box on the screen and the bottom line show the step's value (STEP 5 PROB 50 %); let go and the box shows the knob's own value again. Holding the same step again and turning goes on from that value. A P-LOCK uses the same lanes as REC (motion recording): SHIFT + REC clears them, DEL + the knob clears that knob. A short tap (under 0.3 s) turns a step on or off; holding a step longer never changes it, whatever you do while holding. While a step is held, every knob box shows that step's P-LOCK at once (knobs without one show their own value), also when you change page. Turning a step off with a tap also clears its P-LOCKs (UNDO brings them back). A P-LOCK lasts until the next trigger: over the empty steps after it the value stays, and a trigger without a P-LOCK plays the knob's own value again (HOLD on: it lasts until the next P-LOCK; page P-LOCK, after MOD 3). |
| \+ / − | The pages of that key (+ = next); past the last page it goes round to the first and back. SHIFT + / − = track length. |
| Menu, Back (\<) | MENU opens the menu: ENGINE, PRESETS, BUFFER, SCREENSAVER, MIDI, MIRROR SCREEN, VERSION. SHIFT + MENU opens PRESETS. BUFFER keeps a recording: SAVE asks which (the last take of the Sample button, or the buffer of a SAMPLE track: what REC, OVERDUB or FILE put there) and saves it as a WAV with a random name in Samples/Recordings, where LOAD.A / LOAD.B of the wavetable engines and ALGO FILE find it at once (and Move itself too). RENAME (the quick names or TYPE) and DELETE (press twice) work on the files in that folder. VERSION (the last row) shows the installed version on the right, for example 0.118.115; pressing it opens POWER TEST: at the top the timing of EFOS on the Move (TICKS / S, how long a PRESET LOAD and a SCREEN DRAW take, and CHANGE \> SCREEN: from a song or looper change to the screen), then FX CPU, 1 SLOT: how much of one processor core one slot of each effect takes, then the power and battery information the Move gives; the jog scrolls, \< goes back. Top right of the MENU screen: CPU 34% (how hard the EFOS engine works, not the whole Move) and a battery icon with the charge left, for example 72%; a + in front means it is charging. When the Move gives no battery level, the icon is left out; PSU shows when only the adapter can be seen. MIRROR SCREEN shows a QR code: point your phone's camera at it and the EFOS mirror page opens: the Move's screen on your phone, as wide as the Move drawing below it. Double tap the screen for fullscreen on / off; the phone stays awake while the page is open. The address uses the Move's wifi IP (move.local when there is none); the phone must be on the same wifi. EFOS switches Schwung's Mirror Display on when it is off (when Schwung allows it). Press the jog or \< to close it. \< goes back one level. With no menu open, \< first stops the PRESET LOOPER or SONG MODE, otherwise it parks EFOS (see chapter 9). |
| Play | PLAY: play / stop. |
| Mute (M) | Mute and solo, see chapter 3. |
| SHIFT | On pads and keys: all tracks instead of the selected one. On knobs: the second value of that knob where it has one; every other knob of a track sets the same value on all eight tracks (the screen says ALL TRACKS). |
| UNDO | Takes back the last change (a generator, a random pad, a preset load, a recording, …), up to 16 steps back. SHIFT + UNDO = redo. |
| Delete (X) | **DELETE menu:** hold DEL and tap a track pad (row 1): DELETE T3 opens for that track; hold DEL, then SHIFT + a track pad = DELETE ALL TRACKS. The lines, small to big: TRIGGERS (all hits off), NOTES (every step back to the root note, RANGE 0), MOD (all modulation links), P-LOCKS (the values you set by hand on a held step), REC-LOCKS (what REC recorded), SOUND (the engine's own default sound; pattern, notes and MOD stay) and TRACK (the track back to its INIT state). The engine always stays. The jog picks a line, a press deletes it (T3 NOTES DELETED), \< cancels, UNDO brings it back. P-locks set before v0.118.152 count as REC-LOCKS. DEL on its own opens CLEAR MOD? (when you let go): the jog picks what goes: ALL MOD of the selected track, one link of it (for example LFO1 \> CUTOFF), or ALL TRACKS. Press the jog to clear it, \< cancels. With no modulation anywhere it only says NO MOD TO CLEAR. Hold DEL and turn a knob to clear that knob's recording and, on ENGINE, its modulation links instead. SHIFT + DEL = INIT; the screen shows a big INIT with \< UNDO under it for a moment: everything silent at once and every knob of every track back to its start value (no notes, the default kit (1 THUMP kick, 2 SNARE, 3 FM-PERC hi-hat at full NOISE, 4 HANDS clap, 5 SHARK bass, 6 ACID second bass, 7 J60 chords, 8 HIVE), no melody on any track (RANGE 0, one pitch), effects off, VAR.1, VAR.2 and CHAOS off, recordings cleared, GROOVE and TUNE link back, a loaded sample removed from its track, the master compressor back to its start and MASTER LENGTH OFF; effect tails, sends, CAP, stutter and repeat are emptied too). LEVEL starts in balance: 100 84 72 88 91 86 77 72 (kick loudest). Tempo, volume and MAIN SCALE / ROOT stay. Track 1 is selected on TRIGGERS page 1 and all tracks start again from step 1. UNDO brings the settings back. |
| LOOP | Opens the PRESET LOOPER (again = close): FROM, TO, BARS, REPEAT on knobs 1–4, see chapter 8. SHIFT + LOOP starts and stops it. While it runs the screen shows LOOP 3/7 2 BARS ROUND 1/4 with a bar that fills while the preset plays; \< stops it. On the MOD page, after touching RND A or B, LOOP switches that random loop instead. |
| Capture | CAP loops what you just heard, at once: each press loops the last 1, 2, 4 or 8 bars counted back from the moment you press, then off. The loop stays on the beat because it is whole bars. If less has played since PLAY, it takes the bars there are. Hold CAP for half a second = off at once. The button lights while it loops. |
| COPY | **Steps:** hold a step and press COPY (or hold COPY and tap a step): that step is the source (STEP 3 COPIED); keep COPY held and tap one or more other steps, also on another step page with \< \>: each gets its trigger (on or off), all its P-LOCKs and its melody note. Same track only; UNDO takes it back. **Tracks:** hold COPY, tap the source track, then one or more target tracks: each becomes a copy of it (pattern, melody, sound and effects; its mute stays). Keep holding the source pad and tap a second track to SWAP the two. UNDO takes it back. |
| TRACK SWAP | Hold a track pad (row 1) and press \< or \>: the screen shows SWAP T2 \> T5 as the target moves (it stops at T1 and T8). Let go of the pad: the two tracks change places (pattern, sound and effects; the mutes stay where they are), the screen says TRACK SWAPPED and the moved track stays selected. Back on its own track = nothing happens. UNDO takes it back. |
| Record | REC: motion recording, see chapter 2. |
| Sample | Records the microphone (or line-in) into one general buffer, whatever track or engine is selected: it always records whole bars (44 kHz, 16 bit), so the take loops in time. While the pattern plays, a press waits for the next bar (WAIT FOR THE BAR) and then records 4 bars (fewer at slow tempos, as a take holds at most 16 s); press again while recording and it stops at the end of the bar it is in (so 1, 2 or 3 bars); press again while it waits = cancel. With the pattern stopped it starts at once. The screen says RECORDING NOW and shows the wave as it comes in; the button is red while recording and white again when the take is done (TAKE READY). To play it, set a SAMPLE track to ALGO BUFFER: the track loads the take at once, and every new take of the Sample button replaces it by itself. The take stays in the general buffer until the next one, also after INIT; it is not kept when EFOS restarts (a take loaded into a track is, with the track). |

Help and speech: MENU on the Move shows the module's help pages (help.json), and when the Move's screen reader is on, EFOS speaks the page you open, the name of a touched knob and every message on the bottom line. EFOS saves its state on the Move every 10 seconds and when you quit. When you open EFOS again it comes back as you left it; press PLAY to continue.

## 2 Keys and pages

Four keys on the left, each with its own pages. Page 1 of every key is the page you play on; the pages after it go deeper.

| Key | Pages (+ / −) | For |
| TRIGGERS | TRIGGERS, TRIGGERS 2, STUTTER, STUT.LFO | When a track plays: algorithm, rotate, density, probability, variation, length; clock, listen to another track, repeat; stutter and repeat. |
| PITCH | PITCH, PITCH 2, PITCH 3 | What it plays: pitch, range, follow and harmony, glide, melody variation; scale, root, detune, Turing; the arp (PITCH 3). |
| ENGINE | ENGINE, ENGINE 2, MOD, FX SLOTS, SIDECHAIN, CHANNEL | How it sounds: its algorithm and nature (ENGINE), the shape of the sound (ENGINE 2), modulation, the two effect slots and the channel strip of the track. |
| PERF | PERFORM, PERFORM 2, SEND A, SEND B, COMP, ALL ENGINE, ALL TRIGGERS | Playing live over everything: breaks, chaos, filter, swing, sends, master compressor, mutate, default; one parameter across all tracks. |

**Names:** a knob name gives the part it belongs to first, then what it does: F.ATK = the attack of the filter envelope, C.DEC = the decay of the click, STUT.P = the stutter PROB. Where the header already names the part, the name is a whole word (SIDECHAIN: AMOUNT, TIME, SOURCE). Families keep their name: VAR.T = variation of the triggers, LFO1.S = speed of LFO1. VAR is a little change every loop; RND (on the pads) is something new at once. Touch a knob to read its full name.

**Scales (SCALE, MAIN.S):** 40 scales in four groups: BASIC (CHROM, FREE), CONVENTIONAL (MAJOR, MINOR, DORIAN, PHRYG, LYDIAN, MIXO, LOCRI, PMAJ, PMIN, BLUES, WHOLE, OCTA, HMIN, MMIN, HIRA, IWATO, INSEN, KUMOI), DISSONANT (NEAP, DHARM, PERS, HUNG, HIJAZ, TODI, ENIGM, PROM) and MICROTONAL (17EDO, 19EDO, 24EDO, 31EDO, BP, PELOG, SLEND, RAST, BAYAT, HARM, ALPHA, GAMMA). With 40 choices the knob does not speed up and each scale holds for 3 clicks; touch the knob to see the group and the full name. Older presets may land on another scale, the list was reordered.

**Option knobs:** a knob with fewer than 15 options does not speed up, and each option holds for a few clicks so you do not shoot past it: 8 clicks with 2 or 3 options, 6 with 4, 5 with 5, down to 3 with 8 or more. This counts for every knob with few options, also the ENGINE knobs (VOICE and CHORUS on J60, N.TYPE, ALGO) and OCTAVE, HARM, MODE and LIST.N on PITCH. RANGE on PITCH does not speed up either: one value per 2 clicks, so 1 is easy to find. A knob that picks an option (ALGO, MODE, HARM, VOICE, SCALE, CLOCK, LIST.T, LOOP.N, ROLL.L, CHORUS and the like) shows a short line on what the picked option does at the bottom of the screen while you touch it, for example A: NOTES RUN ON EVERY STEP. **Lists** longer than the screen (MENU, PRESETS, ENGINE, the file lists) have a scrollbar on the right: the block shows where you are and how long the list is.

**SHIFT on a knob:** where a knob has its own SHIFT function (ATTACK, COLOR, PAN and so on), SHIFT gives that. Every other knob of a track sets the same value on all eight tracks while SHIFT is held; the screen says ALL TRACKS. On an FX slot it goes to every track with the same effect in that slot.

The header shows the selected track, its engine and its length, and on the right the page number (for example 1/2). On PERF the header can show the master length and the CPU load of the engine, updated twice a second.

### REC: motion recording

Press REC so it lights, and press PLAY. Turning a knob now records its value on the steps that pass while you turn; on playback the knob follows the recording on those steps, and steps without a recorded value play the knob where it is. Every knob that shapes the sound can be recorded, also under SHIFT: ENGINE (also the newer knobs such as the SAMPLE knobs, SIDECHAIN and CHANNEL), MOD, the FX slots, the send amounts, PROB and PAN on a track; the send knobs, PERFORM, the compressor and STUTTER for all tracks. Knobs that build the pattern (ALGO, ROTATE, LENGTH, CLOCK, DENS, the VAR knobs, L.TRIG, RPT.T, pitch MODE) and the send TYPE are not recorded.

| | |
| Track recordings | Run on the steps of that track (up to 64), up to 16 knobs per track. |
| Global recordings | Sends, PERFORM and compressor run on the master clock (STUTTER knobs are per track and record on the track): the master length, or 4 bars when it is off. Up to 16 knobs. |
| Indicator | A knob with a recording shows a small dot at the top right of its name on the screen, and the light under the knob on the Move blinks. The light burns steadily when an LFO or random modulation moves that knob; with both, it blinks. |
| Clear one knob | Hold DEL and turn that knob a little: its REC recording and its step P-locks go, on every knob. A small dot at the top right of a knob cell shows it has a recording or P-locks. On ENGINE this also removes its modulation links; the screen says what was cleared. |
| Clear a page | SHIFT + REC: on a track page the recordings of that track, on PERF the global recordings. |

Press REC again to stop recording; the recording keeps playing. UNDO brings back what you cleared. Recordings are saved in presets.

## 3 Tracks: select, mute, solo

Pad row 1 works the same on every page. The selected track's pad is white. Press a pad in rows 2–4 that has no function and no track is selected: the white light goes out, the screen shows ---- instead of the track, and the knobs do nothing, so nothing turns by accident; only SHIFT + a knob that sets all tracks still works. A pad in row 1 selects a track again. M has two states: off, or on (M lit). Tap M to switch; holding M also counts as on while you hold it.

| | M off (normal) | M on (M lit) |
| Tap a track | select track | mute on / off |
| SHIFT + tap | mute on / off | solo: only this track |

- **Group mute:** hold SHIFT and M together and tap tracks. They blink; when you let go of SHIFT or M they all flip at once.
- **Solo** is one track at a time. Do it again on the same track to end it: then all tracks play, also after you added tracks to the solo or muted others. A soloed track always sounds, also if it was muted. Silenced tracks pulse.
- **Muting while a solo is on** first turns the solo into plain mutes (you hear the same), then flips the mute, so a mute always does what it says.
- A track flashes white on every hit.

## 4 TRIGGERS

### TRIGGERS: when a track plays

TRIGGERS has two pages of knobs (press TRIGGERS again for the next page). SHIFT + any knob on them = the same on all tracks.

| | |
| ALGO | How the rhythm is made: EUCL (Euclidean: the hits spread as evenly as they can), TURING (a Turing machine: the rhythm changes by itself, see knob 2), ALG.G (algorithm grooves, a library of 16 grooves: FOUR, BACK, OFF, 8THS, 16THS, TRESIL, CLAVE, RUMBA, BOSSA, CINQ, DEMBOW, BREAK, 2STEP, SHUFFL, GALLOP, AFRO) ROLL (an even base rhythm like EUCL, with now and then a run of 16ths in a row on top: handy for a quick double kick or a burst of bass notes) OTOMAT (the track plays on the wall hits of the shared OTOMAT field, see OTOMAT below; its own pattern is not used) or one of five more, which work for every length up to 128 steps: INTERV (the gaps between the hits follow a series: 3-3-2, Fibonacci, primes, 5-4-3-2, 2-3-5, 4-3-3-2, now and then one step off; DENS scales the gaps), DOUBLE (a base rhythm where a hit is now and then followed by a second one, then a rest), HEMIOL (two layers of evenly spaced hits against each other, 3:4, 5:4, 3:2, 5:3, 2:3 or 4:5; DENS = how many of the hits play, layer A first), PHRASE (the rhythm as a classical phrase of 4, 6 or 8 bars of 16 steps: motif A, A' (a little changed), B (the contrast, on the off-beats), A'' (back, with a fill at the end); DENS = how full the motif is) and MARKOV (every step is a hit with a chance that depends on the gap since the last hit: short gap unlikely, longer more and more likely). Pressing the active algorithm again makes a new pattern. Going back to an earlier algorithm brings its pattern back. |
| Knob 2 | Follows ALGO. With TURING it is TURING: 0 = locked; turned up, every step that has just played may become a new hit or rest, at the density; fully up, every round is new. Back to 0 locks what you hear. LINK (PITCH 2) makes this and the melody TURING one machine. With ALG.G it is GROOVE: picks the groove. With ROLL it is ROLL.L: how many 16ths in a row (2–16). With INTERV it is SERIES, with DOUBLE DBL.P (how often a hit is doubled: 25, 50, 75, 100 %), with HEMIOL RATIO, with PHRASE BARS (4, 6 or 8) and with MARKOV CHAIN (SOFT, MID, HARD, STRICT: how strongly the gap decides). With EUCL it is empty (----). With OTOMAT knobs 2–4 are CELL, COL and ROW (see OTOMAT below). |
| DENS | Density: how many hits. With ALG.G the middle plays the groove as written; to the left only the heaviest hits stay, to the right ghost notes come in. With ROLL, DENS sets the hits of the even base rhythm; SHIFT + DENS = ROLL.D, how often a run comes (0 = no runs, otherwise at least one), for this track only. |
| ROTATE | Turns the pattern step by step, to the right when you turn right, with every ALGO. With EUCL the pattern is made again rotated; with the others the steps there are move along (steps you drew move too). The rotation stays when DENS, GROOVE or ROLL.L makes a new pattern. |
| PROB | Probability per step. |
| VAR.T | How much the rhythm changes each loop: hits of your pattern move one step or drop out, a new hit never appears (DENS 0 stays silent). It plays a variation on your pattern and never overwrites it: back to 0 = exactly your pattern. |
| VAR.V | Velocity variation (accents): 0–64 depth, 64–127 less and less locked. |
| LENGTH | Track length 1–128 (8 step pages of 16). Turned slowly (a pause of more than 0.15 s between clicks) it moves exactly one step per 2 clicks, however big the steps the knob sends, so every length is easy to land on; turned fast it jumps further, as far as the knob sends. On 4, 8, 16, 32, 64 and 128 it always stops (also a fast turn never jumps over them) and holds for 5 more clicks; turned slowly it also holds on 3, 6, 12, 24, 48 and 96 for 2 clicks. A new length keeps your pattern: shorter hides the last steps (longer again brings them back), longer than ever before repeats the pattern into the new steps. |

### TRIGGERS 2

Knob 1 CLOCK, knob 2 LIST.M, knob 3 LIST.T (on knob 3 like LIST.N on PITCH), knob 4 LOOP.N.

| | |
| CLOCK | Clock divider /8 /4 /3 /2 1 X2 X3 X4, locked to the master clock: after a change, also one made by MOD, the next step waits for the beat grid of the new clock. |
| LIST.M | Listen mode for LIST.T: POST (default) = the track only follows the source's hits that pass the source's DENS and PROB, also while the source is muted; its stutters and repeats are not passed on. PRE = every pattern step of the source, before its PROB. The listening track's own LIST PROB (SHIFT + PROB) still decides on top. SHIFT = all tracks. |
| LIST.T | Listen triggers: also play on the hits of another track (OFF, T1–T8): for example a bass that hears the kick plays on the kick's hits as well as on its own. SHIFT = every track hears the same track as the selected one; that track itself goes OFF. |
| LOOP.N | Loops the last 4, 8, 10, 12, 14, 16, 24, 28, 32, 64, 96 or 128 steps of the track as you heard them, stutters and glitches included; all the way left = OFF. Only while playing. |

Pads, row 2 (SHIFT = all tracks; every press shows what it did on the screen). Colours: VAR.1 and V1.INT orange, VAR.2 and V2.INT green, FILL pink; bright = on. VAR.1 and VAR.2 are fixed loops made from your triggers, so your pattern is never lost; change it and they follow. Both may run at once. Unlike VAR.T, which changes the triggers a little every loop.

| Pad | What it does |
| 1 VAR.1 | Each press one step on: OFF (as written), then 4 variants with as many hits as your rhythm (the downbeat stays, some other hits move to a free step nearby), back to OFF. |
| 2 VAR.2 | On / off. Every press that turns it on makes a new random fill: free 16ths are added, more and more towards the end of each bar, now and then a short run of 16ths. The added hits are ghost notes, played softer; your own hits stay. |
| 3 V1.INT | How often VAR.1 plays: OFF, EVERY BAR (VAR.1 all the time), EVERY 2, 3 or 4 BARS (then only the last bar of every 2, 3 or 4 plays VAR.1, the rest as written). Each press steps on; after 4 comes OFF. A bar = 16 steps, counted from PLAY. The pad is lit while VAR.1 is on. |
| 4 V2.INT | The same for VAR.2: EVERY 2 BARS plays the fill on the second bar, EVERY 4 BARS on the fourth, so the fill comes at the end of every 2, 3 or 4 bars. |
| 5 FILL | Hold: the steps with the trig condition FILL play, the steps with NOT FILL rest (see TRIG CONDITIONS). SHIFT + hold = all tracks. |
| 7 TURING+, 8 TURING− | A hit with a new note on the next step, or a rest there, like the write switch of a Turing machine (hold = on every step while held). |

Row 3 (purple) shapes a held repeat with the stutter's LFO DEST (for example VOLUME or LP CLOSE): pads 1–4 SWEEP UP, the DEST moves from 0 to full over 1/8, 1/4, 1 or 2 bars; pads 5–8 SWEEP DOWN, from full back to 0 over 1/2, 1, 2 or 4 bars. One of each can be on; when both are on, the UP comes first and the DOWN follows; SWEEP UP alone stays open until you let go, SWEEP DOWN alone starts open. The lit pad again = off. On the stutters of PROB both work too, within each stutter: UP over 1/8, 1/4, 3/8 or 1/2 of it, then DOWN over 1/4, 1/2, 3/4 or all of the rest. While you hold a REPEAT pad, a row 3 pad starts the sweep again with its time. Row 4 (blue): REPEAT 1/32, 1/16, 1/8, 3/16, 1/4, 1/2, 1 bar or REVERSE of the selected track, while you hold the pad; it starts on the 16th. Pads 1–7 are a note repeat: the engine of the track is struck again at that rate (its own pattern waits while you hold), so every repeat is a fresh hit and effect tails ring on; RISE is the velocity of the strikes, SWEEP and the LFO move their DEST on the track (not PITCH DOWN / UP), RAMP, BREAK (skip) and VAR.C change the strikes. Pad 8 REVERSE plays the audio of the last step backwards. SHIFT = all tracks (the master repeat, which repeats the audio of the whole mix). While you hold a repeat pad, tap row 1 pads to add or drop tracks; with M on (or MUTE held) row 1 mutes and unmutes tracks instead, as always. Step buttons set or clear steps.

### OTOMAT

A generative sequencer after Otomata by Batuhan Bozkurt (2011), built from its rules (own code). There is one field of 8 × 8 squares, shared by all tracks: each column belongs to a track (T1 left to T8 right) and so does each row (T1 top to T8 bottom). On the field are cells, each moving UP, RIGHT, DOWN or LEFT. Every 16th each cell moves one square. A cell that hits a wall turns around and plays a hit: a cell moving up or down plays the track of its column, a cell moving left or right the track of its row. When two or more cells land on the same square, each of them turns a quarter clockwise; so the pattern keeps changing slowly without you doing anything.

Set ALGO (TRIGGERS, knob 1) to OTOMAT on every track that should listen to the field; the other tracks keep their own pattern. A track on OTOMAT does not play its own steps: the step buttons show where the field played it this loop. The first time, the field starts with 5 cells, and a track that turns OTOMAT while no cell plays it gets a cell of its own (moving up in its column). On TRIGGERS page 1 knobs 2–4 then follow the ALGO, as knob 2 does for the others; knobs 5–8 stay. While you touch knob 2, 3 or 4 the lower half of the screen shows the field: each cell is a dot with a tick on the side it moves to, the square you edit is a filled square.

| | |
| CELL | Knob 2: the cell on the square you edit: ---- (none), UP, RIGHT, DOWN, LEFT. UNDO takes it back. |
| RND.F | SHIFT + knob 2: a new random field with this many cells (0 = empty, up to 16); the value shows how many cells there are now. |
| COL | Knob 3: the column of the square you edit (T1–T8). |
| ROW | Knob 4: the row of the square you edit (T1–T8). |

PLAY from the start puts the field back where it was when you last changed it, so a song starts the same each time. The field is saved with the preset.

### STUTTER

The pads are the same as on TRIGGERS. There are no stutter pads: you stutter with the knobs of this page and PROB. A stutter or repeat starts on the next 16th and catches a hit you just missed. The knobs belong to the selected track; SHIFT + turn sets that knob for all tracks and for the master repeat.

| | |
| PROB | The chance that a hit of the track starts a stutter of that hit, 2, 4 or 8 16ths long: with LENGTH 1/16 and RAMP, BREAK and VAR.C off you hear the hit retriggered on every 16th. At 100 % every hit that falls outside a running stutter starts one. A muted track does not stutter. |
| LENGTH | The length of one repeat, 1/128 to 1 bar. |
| RAMP | The stutter speeds up in steps: 0 = off, then 1, 2 or 3 steps, each halving the repeat (1/16, 1/32, 1/64), spread evenly over the stutter and always on the grid. Never faster than 1/64. Works on held stutters (over one bar) and the ones PROB starts. |
| BREAK | Now and then a repeat is reversed or skipped (only RAMP changes the length). |
| SHAPE | The shape of each repeat: left open (the repeat sounds in full), right tight (a short strike that dies at once). |
| VAR.C | Variation of the stutter clock, 0 (off) in the middle. Left = clock divider: now and then a repeat plays and the next 1 (or 3) stay silent, a slower clock. Right = clock multiplier: now and then a repeat splits into 2 (or 4) shorter ones. Further from the middle more often, and from about 70 % also /4 and x4. Always on the grid. |
| LFO | One LFO over the stutter: how far it moves its destination. Its SPEED and DEST are on the next page, STUT.LFO. SHIFT = all tracks, as every knob of this page. |
| MIX | Stutter mix. |

**STUT.LFO** (+ after STUTTER): SPEED = the speed of the stutter LFO: at the left end one cycle per repeat (it follows LENGTH), further right 1 bar down to 1/64 on the clock. DEST = its destination (and where SWEEP goes): LP OPEN, LP CLOSE, HP OPEN, BP SWEEP, PITCH DOWN, PITCH UP, VOLUME, PAN. SHIFT + turn = all tracks and the master repeat.

Destinations for the LFO: LP OPEN, LP CLOSE, HP OPEN, BP SWEEP, PITCH DOWN, PITCH UP, VOLUME, PAN. A stutter you hold sweeps over one bar; the stutters of PROB and the short glitches of CHAOS sweep over exactly their own length and always give at least two repeats; a CHAOS glitch fades out towards its end. A CHAOS glitch starts on the hit itself and lasts one step of that track, swing included. Presets from before v107 keep their stutter: BREAK becomes RAMP and GLITCH, SHAPE becomes (WOBBLE) the LFO.

## 5 PITCH

### PITCH: what a track plays

| | |
| PITCH | With RANGE OFF the pitch of the sound, free. With RANGE on the octave, C1 to C7 with C4 in the middle, so the melody always stays in the scale. SHIFT + PITCH = OCTAVE −2..+2, also with RANGE OFF. On SAMPLE: −24 to +24 semitones, one click per semitone; 0, ±3, ±5, ±7, ±12 and ±24 hold for 3 clicks, so they are easy to find (also TUNE.A and TUNE.B on WT DRUM). |
| RANGE | The scale switch per track. OFF (left) = free, atonal pitch: for percussion. Exception: while the MAIN key (PERFORM 2) is on, a synth track (TEX, ACID, J60, SHARK, HIVE, NEBULA) with RANGE OFF snaps its pitch to the nearest note of the key; drums and noise engines stay free. Turned up = the track follows SCALE and ROOT (PITCH 2) within this range; FULL at the right. With RANGE on, VAR.P and modulation on PITCH also land only on notes of the scale. |
| LIST.N, HARM | LIST.N (listen notes): OFF or another track. This track then plays the note that track plays at that moment, harmonised in the scale. HARM: UNI, 3RD, 4TH, 5TH, 6TH, OCT, −3RD, −5TH, −OCT, or ANSWER (the note the other track played one step before, a third up). While LIST.N is on, RANGE sets how far the notes may go from the root: OFF at the left (the very note of the followed track, HARM does nothing), then ±1 to ±12 semitones, FULL at the right (no limit). SHIFT + LIST.N = MODE: A, the lane runs on the clock; B, it moves on each pattern hit, also one that DENS, PROB or MUTE takes away (so a track that follows it keeps moving). On J60, with or without LIST.N, HARM picks the chord of every note (with LIST.N its root is the followed note): UNI = one note, 3RD = triad, 4TH = sus4, 5TH = root, fifth and octave, 6TH = root, third and sixth, OCT = root and octave, −3RD / −5TH = the triad with that note an octave down, −OCT = root, third and the octave below, ANSWER = root, third and seventh; all in the scale. VOICE then only spreads the notes (TRIAD close, SPREAD, DEEP). |
| PORTA | Glide between notes, OFF to 2 s (the screen shows the time). SHIFT = all tracks. |
| VAR.P | Random pitch on every hit of this track: with RANGE on it jumps to notes of the scale within the range, with RANGE OFF it is free. Sound variation (VAR.S) never moves the pitch. |
| VAR.M | How much the melody changes each loop; back to 0 = exactly your melody. |
| LENGTH | The pitch lane's own length, 1–128; on this page \< \> reach every step page of the lane. It turns exactly like the TRIGGERS LENGTH: slow one step per 2 clicks, fast further, holding on 4, 8, 16, 32, 64, 128 (5 clicks) and, slowly, on 3, 6, 12, 24, 48, 96 (2 clicks). |

Pads, row 2 (SHIFT = all tracks): 1 RND.M a new melody, 2 RND.P a new pitch (with a melody: a new octave). Pads 7 and 8 as on TRIGGERS. Row 3 is empty. Row 4: melody variations, on and off, one at a time (off brings your melody back): DOWN and UP (the whole line one scale step; a note past the edge folds an octave back), INVERT, REVERSE, SHUFFLE, OCTAVE (some notes jump an octave), SIMPLE (only root, third and fifth), ANSWER (the second half repeats the first and ends on the root). Steps: the note lane; hold a step and use + / − or the jog to move that note one scale step. On an ACID track, tapping a step cycles it through PLAIN, ACCENT, SLIDE and ACCENT + SLIDE (white = accent, outline = slide).

### PITCH 2

| | |
| SCALE, ROOT | The scale and key of this track (SHIFT = all tracks). They count only while the MAIN key (PERFORM 2, MAIN.S) is OFF; otherwise the knobs show MAIN and every track with RANGE on plays in the MAIN key. Tracks with RANGE OFF stay free. |
| TUNE | A slow, wandering detune of this track, up to about ±60 cents: an old synth that never quite stays in tune. 0 = off. |
| TURING | Like the Turing Machine module: at 0 (LOCK) the melody repeats exactly. Turned up, every note that has just played may turn into a new random note in the range and scale; fully up, every round is new. Back to 0 locks what you hear. SHIFT + TURING = LINK: one machine with the TRIGGERS Turing, so a step that changes also gets a new note. |
| ACCENT, SLIDE | ACID: how many steps get an accent or a slide, at random. SHIFT + ACCENT = ACC.A, how hard an accent hits (100 % = the 303); SHIFT + SLIDE = SLD.T, how long a slide glides (10 to 500 ms, 60 ms = the 303). On other engines these knobs show ----. |
| MODE, OCTAVE | Knobs 7 and 8: the same MODE and OCTAVE as SHIFT + LIST.N and SHIFT + knob 1 on PITCH, here on their own knob. MODE: A = the notes run on the clock, every step; B = the next note on every pattern hit, also one that DENS, PROB or MUTE takes away (you only hear the notes of the hits that sound; a track that follows keeps moving). OCTAVE: −2 to +2. SHIFT = all tracks. |

### PITCH 3: ARP

An arpeggiator for every engine (SHIFT + knob = all tracks). The 101, MS-20, POLYSIX and SID have an ARP of their own on their engine pages; on those PITCH 3 shows ----. Every hit of the track starts the arp: instead of one note it plays the notes one after the other, until the end of the step (HOLD: until the next hit). The arp is a part of the sound of the track and works with every ALGO, also with the pitch lane, RANGE and the P-locks.

| | |
| 1 ARP | OFF, UP, DOWN, UP/DN, RND or ORDER (the notes in the order of the list; with SRC = LANE the order of the pitch lane, the other modes sort it). |
| 2 RATE | 1/4, 1/8, 1/16, 1/32, 1/64 of a beat, or the triplets 1/8T, 1/16T and 1/32T. |
| 3 OCT | 1 to 4 octaves: the notes again, an octave higher each time. |
| 4 GATE | The length of each arp note, 10 % to FULL (far right: the note rings on until its own decay). A shorter gate cuts the note. |
| 5 VAR.A | Variation: now and then an arp note is a rest or another note of the list. 0 = OFF. |
| 6 SWING | Every second arp note comes late. 0 = OFF. |
| 7 HOLD | OFF: the arp plays for one step of the track. ON: it keeps running until the next hit. |
| 8 SRC | CHORD: the notes of the chord around the pitch of the hit (the HARM chord of the pitch lane; without a chord a plain triad 0, +4, +7) or, with RANGE on, the scale notes on every second degree. LANE: the notes of the pitch lane, from the step of the hit onward (up to 8). |

## 6 ENGINE

### ENGINE and ENGINE 2

**PLAY pad:** on the sound pages of ENGINE (ENGINE, ENGINE 2 and the engine's own extra pages), row 3 pad 3 is a green PLAY pad: one hit of the selected track, also when stopped. A track with RANGE on plays its ROOT note (the MAIN ROOT when MAIN is on); a track with RANGE 0 plays at its own PITCH. On SAMPLE it plays one hit from START on every press too (never start / stop); after a new take of the Sample button the first press loads the take. **Hold a step** and press PLAY: you hear that step as the sequencer plays it, with its P-locks (for example a START per step on SAMPLE), its note and its velocity (a VAR.2 step as a ghost note); this works on every engine, SAMPLE too. The held step itself stays on or off as it was. The step's values stay until the next step plays or the next PLAY without a held step.

**Note on the older texts below:** since version 0.118.183 the algorithm page is page 1, called ENGINE, and the filter and envelope page is page 2, called ENGINE 2. Where an engine description below says ENGINE 2 for its algorithm knobs, read ENGINE; where it says ENGINE for the filter or envelope, read ENGINE 2.

Page 1 (ENGINE) holds the algorithm and the nature of the sound: knob 1 is ALGO or the main knob of the engine, then the sound in signal order, then the filter envelope, then NOISE and N.TYPE, and LEVEL on knob 8 on every engine (SHIFT + LEVEL = PAN). Page 2 (ENGINE 2) holds the shape of the sound, in the same places on every engine: the ones you reach for first on 1–3 (FILTER or CUTOFF, then P.ENV, F.ENV or DRIVE, then VAR.S), CURVE on 4, the envelope ATTACK, HOLD, DECAY on 5–7 (the order of the envelope) and VAR.D on 8. Every knob exists once per engine. The extra knobs that used to sit on ENGINE 2 moved: to a page ENGINE 3 (TEX MODE, J60 ATK.F, MATTER NOISE, SHARK CURVE, NEBULA REVERB, THUMP SUSTN and TONE.C, SOPHIE TYPE.F), to a free place on the engine's own page (SNARE MIX.R on WIRES knob 6, TANK FDBK on TANK ENV knob 2, WAVETABLE MIX.B on OSC knob 4), or they are gone (WT DRUM TUNE.B: it is on OSC). SID is unchanged, and so are the 101, MS-20 and POLYSIX, which have their own envelope: there DECAY is on knob 6 of ENGINE 2 (101, POLYSIX: F.ENV, ATTACK, DECAY, SUSTN, REL on 4–8) and the MS-20 ENV page reads VAR.D, -, -, REL, ATTACK, E2.HLD, DECAY, SUSTN. On ENGINE, SHIFT + a knob sets that value on all tracks with the same engine; on ENGINE 2, on all tracks. A few knobs have a second job under SHIFT instead, where the two belong together: SHIFT + CUTOFF = RESO, SHIFT + LEVEL = PAN, on FM-PERC, THUMP, SNARE and SOPHIE SHIFT + P.ENV = P.DEC (on THUMP, SNARE and SOPHIE: how fast the pitch sweep falls, middle = as the model was built, left up to 4x shorter, right up to 4x longer; THUMP 909 has its own P.DEC on ENGINE 2), on MATTER SHIFT + NOISE = N.TYPE, on NEBULA SHIFT + SIZE = TEX. RND.S and the N key also give the SHIFT jobs a new value. A knob without a job shows ----. While you hold SHIFT the header says ALL TRACKS (ENGINE: ALL and the engine name). Knobs that pick a waveform (SHARK WAVE, ACID WAVE, the THUMP wave choices) show a picture of the wave instead of a number.

| Knob | ENGINE 2 (page 2) |
| 1 FILTER / CUTOFF | FILTER: left of the middle low-pass closing, middle open, right high-pass opening. ACID: CUTOFF, SHIFT = RESO. J60, SHARK and HIVE: CUTOFF, with RESO on knob 2 and F.AMT on knob 3 (SHIFT = F.DEC): the whole filter together (Lef 24 nov). THUMP: DRIVE (it has no filter). NEBULA: its own FILTER, low-pass left, open in the middle, high-pass right. |
| 2 P.ENV / DRIVE | P.ENV on FM-PERC (SHIFT: P.DEC), the textures and THUMP: the pitch drop at the start of each hit (THUMP: slow 808 to deep 909). J60, SHARK and HIVE: RESO. DRIVE on HANDS. ACID: F.ENV, the filter decay, next to CUTOFF (its RAT distortion is on ENGINE 2). DUST, MATTER and NEBULA: DRIVE, a soft saturation after the engine (0 = clean). |
| 3 VAR.S | (J60, SHARK and HIVE: F.AMT here, SHIFT = F.DEC; their VAR.S is on ENGINE 2.) How much the sound drifts each loop; 0 = keep. It never moves PITCH, DECAY, ATTACK or LEVEL (decay variation is VAR.D), nor anything else that changes the pitch: P.ENV (the pitch envelope) and on THUMP the knobs that tune the body (STACK RATIO, WAVE B.PIT, SKIN TENSN). A new random sound (RND.S, MUTATE SOUND) keeps those too. Pitch variation is VAR.P on PITCH. On engines with a NOISE knob it never moves NOISE and FILTER drifts half as much; at NOISE 100 % only the noise itself varies (BLACK: DENS, FMOD, SIZE), nothing tonal. The V key (a small sound variation) leaves PITCH alone too. |
| 4 CURVE | ENV CURVE, the shape of the whole envelope: left LOG (a slow start; the decay falls exponentially, the classic drum), middle LIN, right EXP (a snappy attack; the decay holds and then falls quickly, so it sounds longer). The filter envelope takes the same curve. On ACID and MATTER it shapes the decay of the sound. THUMP has no CURVE: its SUSTN (how much body stays) is on ENGINE 3; SHARK has no CURVE here either, it is on ENGINE 3. |
| 5 ATTACK | 0 to 4 s. The attack is never longer than the decay, so a short DECAY always sounds short (a drone keeps its full attack). ACID: GATE is on knob 6 (the note length, 10 % to 100 % of a step, middle = 50 %), knob 5 is empty. THUMP: the kick fades in over 0 to 4 s, so it loses its click (0 = the model as it is). |
| 6 HOLD | The time at full level between the attack and the decay, 0 to 8 s (far right = ALL). On FM-PERC, TEX, DUST, J60, MATTER, SHARK, HIVE, SOPHIE, SAMPLE, WAVETABLE, WT DRUM and NOISE. HANDS, NEBULA, THUMP, SNARE and TANK have no HOLD: knob 6 stays empty. ACID: GATE, the note length, takes this place. Without HOLD the sound starts to fade straight after the attack. |
| 7 DECAY | Length of the sound: 0 = off, then fine steps at the bottom up to 4 s (FM-PERC, THUMP and HANDS up to 2 s; the synths TEX, DUST, J60, SHARK, HIVE, NEBULA, WAVETABLE and SAMPLE up to 8 s, with the middle of the knob still at 1 s; the screen shows the time); fully open = DRONE MODE on every engine but FM-PERC, ACID, HANDS and THUMP. A drone fades out when you mute the track or press STOP, and starts again on the next hit. |
| 8 VAR.D | Random decay for this track, relative to DECAY. Middle = OFF; at random each hit's DECAY knob is turned up to 64 steps down (VAR.D left) or up (VAR.D right), so it also works from DECAY 0. Most hits stay close to DECAY; now and then one is far shorter or longer, so even a very short DECAY sometimes rings out. SHIFT + VAR.D = CLK.D (this track only): how often a new random decay comes, on the tempo grid: 1/64, 1/32, 1/16 (default), 1/8, 1/4 or 1 BAR. All hits within one grid cell share the same decay, so at 1/16 the fast 32nds or 64ths of a repeat, a stutter or a faster track clock sound alike within a step, at 1/64 each gets its own; at 1 BAR the decay changes once a bar. |
| LEVEL | LEVEL is on ENGINE (page 1), knob 8 of every engine: track volume. SHIFT + LEVEL = PAN (C in the middle). Knob 8 of ENGINE 2 is VAR.D. |

| Engine | ENGINE (page 1), knobs 1 to 7 (8 = LEVEL) |
| THUMP | ALGO, four knobs of the kick model, CLICK, C.DEC |
| SNARE | ALGO, knob 2 of the ALGO (909: BAL, XXX: INDEX, 000: TYPE.B), B.DEC, R.TUNE, R.DEC, X.MOD (XXX and 000), DRIVE, R.MIX. On 808: ALGO, NOISE (how much white noise, the 808's SNAPPY), N.DEC (how long the noise sounds, 20 ms to 1 s), B.DEC, R.TUNE, R.DEC, DRIVE, R.MIX. The 808 noise is white noise through a high-pass, as on the TR-808; COLOR on WIRES makes it darker or brighter; NOISE changes only the noise, the body stays. Extra page WIRES: W.TYPE, COLOR, W.RESO, W.DEC, SNAP, W.MIX (knob 8); on 808, W.DEC and W.MIX are on ENGINE 2 as N.DEC and NOISE. The SNARE track starts as the pure 808, at start-up and after INIT. |
| FM-PERC | RATIO, INDEX, FOLD, DRIVE, NOISE, N.TYPE |
| SAMPLE | Four pages, one per group. ENGINE (page 1, the source): ALGO, START, LENGTH, SLICES, SLC.I, VAR.I, IN.GN on 7 (MIC and RADIO; dim on FILE and BUFFER, which have no input), LEVEL on 8. SHIFT + START or LENGTH turns finely, 1/8 of a click (START and LENGTH then show one decimal), for this track only; a plain turn is whole clicks again. ENGINE 2 (filter and envelope): FILTER, VAR.S, ATTACK, HOLD, DECAY, CURVE, VAR.D. HOLD = how long the sound stays at full level before DECAY fades it: OFF, then up to 8 s, fully right = ALL (the whole slice). So HOLD 6 s with a short DECAY plays 6 s at full level and then a short tail. PITCH/TIME: PITCH (the same knob as on PITCH), TUNE.S, ENV.P, STRETCH, FIT, DIR, SLC.M. SLC.M (slice mode, SLICE or ENV): SLICE = a hit plays only its slice and stops at its end (as before). ENV = the slice is only a start point in the whole sample: the envelope (HOLD, DECAY) decides how long it sounds, and it runs on past the slice end into the following slices, to the end of the sample (no wrap). ENV works on DIR FWD; REV, PING and the L. loops stay inside their slice. FIT still stretches one slice, not the whole run. FIT ON: one hit plays the slice (or the part) over exactly the track length in steps, whatever its own length; it follows the tempo, LENGTH and CLOCK, from 25 to 1600 % (STRETCH then shows FIT). Put a hit on step 1, HOLD on ALL and DECAY open to hear it to the end. REC/LO-FI: TIME.M, SYNC, GAIN (the gain of the sample and the monitor, it was knob 8 of the source page), MON.L, BITS, RATE. SHIFT on these pages = the knob on all SAMPLE tracks, except SHIFT + START or LENGTH (fine, this track). In the LOAD list SHIFT + jog shows the folder tree as the Move sees it (three levels, D = folder, F = file, ERR = cannot read). |
| GRAINBRAIN | A granular sampler (group TEXTURE) that plays a sample of its own: load a WAV with the green LOAD pad (row 3 pad 1, the same list as ALGO FILE on SAMPLE, also .sfz) or record with the red REC pad (row 3 pad 2; the microphone or line-in, TIME.M and SYNC on ENGINE 3). Without a sample it is silent. ENGINE: POS (where the first head reads), SIZE (a grain, 5 ms to 500 ms), DENS (grains a second, 1 to 200), HEADS (1 to 4 playheads), SPREAD (the distance between the heads, fully right = evenly over the whole sample, and their place in the stereo field), TEXT (the grain window: soft, flat top, percussive), REVERB (the Clouds reverb), LEVEL on 8. ENGINE 2 is the fixed envelope page like every engine: FILTER, VAR.S, CURVE, ATTACK, HOLD, DECAY, VAR.D. ENGINE 3: P.SPRD (every grain gets a random pitch, up to 12 semitones up or down), JITTER (every grain starts a little off the head), FREEZE (ON: the heads stay at POS; OFF: they move on through the sample at its own speed), TIME.M and SYNC for REC. PITCH works as on SAMPLE (plus or minus 24 semitones in whole steps). Grains only start while the envelope runs: a hit starts the cloud, DECAY ends it, and the reverb tail ends with it. RND.S gives a new cloud from the same sample (POS, SIZE, DENS, HEADS, SPREAD, TEXT, REVERB, P.SPRD, JITTER) and never moves PITCH, DECAY, ATTACK or LEVEL. The sample is saved with the preset like on SAMPLE. |
| HANDS | CLAPS, GAP, ROOM, TYPE.N (SHIFT: MIX.N), FILT.N, ATK.N, DEC.N |
| SOPHIE | ALGO, COLOR, METAL, FDBK (SHIFT: MODE), M.DEC, CRUSH, DRIVE |
| ACID | WAVE, F.ENV, F.AMT, NOISE, N.TYPE, –, SLIDE (SHIFT: SLD.T), ACCENT (SHIFT: ACC.A); SLIDE and ACCENT are the same knobs as on PITCH 2 |
| SHARK | WAVE, SUB, NOISE, DRIVE, F.ATK, VAR.S, CHORUS (OFF, I, II, I+II: the J60's Juno chorus), CHOR.A (how much, starts at 0) |
| J60 | In signal order (Lef 26 nov). ENGINE 2, the source: VOICE (SINGLE for bass, TRIAD, SPREAD, DEEP), WAVE (SAW, PULSE, SAW+PU), PWM (works on the pulse), SUB, NOISE (white noise into the filter), HPF (4 steps as on the Juno-60, 0 = flat), F.KEY (the cutoff follows the note), F.ATK. The page after it, **VIB/FX**, is there only on a J60 track: VIB (the LFO on the pitch, up to a semitone), VIB.R (0.3 to 19 Hz), VIB.D (the vibrato fades in after each note, up to 3 s), DRIFT (analog: each voice wanders slowly out of tune, up to 20 cents), DRIVE, VAR.S, CHORUS, CHOR.A (chorus amount; starts at 0, so turning CHORUS on adds nothing until you turn CHOR.A in). |
| HIVE | ALGO, SPREAD, CHAR, PERC, DRIVE, F.ATK, VAR.S |
| SID | ENGINE 2: the chip's envelope ATTACK, DECAY, SUSTN, REL (release) on knobs 1 to 4, then the ARP on 5 to 8: ARP (OFF, UP, DOWN, UP/DN, RND; SHIFT = HOLD), RATE (1/16, 1/32, 1/64 of the track clock, or 50 HZ, the C64 frame), OCT (-3 .. +3), CHORD (SINGLE, TRIAD, SPREAD, DEEP; the notes come from HARM on PITCH, as on J60). The SID has no VAR.D. Page 3 CHIP: WAVE (TRI, SAW, PULSE, NOISE and the combined T+S, P+T, P+S, P+T+S), PW (SHIFT = PWM, a slow sweep of the pulse width), SUB (OFF, -1 OCT, -2 OCT), SUB.L, CHIP (6581 or 8580). |
| DUST | CHAOS, DENS, FDBK, METAL, NOISE, N.TYPE |
| MATTER | VOICE, CRACK, SCRAPE, RUMBLE, DRIFT, DROP, BREAK (NOISE with SHIFT: N.TYPE is on ENGINE 3 knob 1) |
| TEX | MORPH, WARP, DETUNE, XMOD, FOLD, NOISE, N.TYPE |
| NEBULA | ALGO, SOURCE (the 7 other tracks, PING, OSC or NOISE), POS, SIZE (SHIFT: TEX), DENS, FDBK, RESO (with SOURCE = OSC: WAVE: SINE, TRI, SAW, PULSE; with a track or NOISE as source: empty). OSC is an oscillator of NEBULA's own at the track's pitch (RANGE, FOLLOW, PORTA and the pitch lane work as on any synth); the hits and the envelope gate it, and the grains are cut from it. A new NEBULA track starts on OSC. The GRID FX NEBULA and GRAIN are not changed: they work on the sound of their own slot. |

Pads: row 2 pad 1 RND.S (a new sound, the engine stays; PITCH, ATTACK, DECAY, CURVE, LEVEL, PAN, PROB and the pattern stay where you set them, as with every random or mutated sound); row 4 the sends: pads 1–4 SEND A at 5, 10, 20 or 35 %, pads 5–8 SEND B; pads 4 and 8 have their own colour and their own value: hold one and turn the jog to set it (0–100 %, the screen shows it; SHIFT = all tracks), it is kept per track and in the preset, and the pad changes colour when it is not the default 35 %; pad 1 or 5 again while lit = off. SHIFT = all tracks. Row 3 only shows pads of the engine of the track: the same order on every ALGO of a SAMPLE track: pad 1 = REC (red; LOAD, green, on ALGO FILE), pad 2 = OVERDUB (orange; not on FILE), pad 3 = PLAY (green: the whole sample once from the start, through the track, bright while it plays; again = stop; SHIFT = all SAMPLE tracks), pad 4 = the source's own pad: RND.R on RADIO (purple, a new station). Pad 8 = MONITOR (blue, as bright as MON.L): press = the monitor off at once, again = back on at the value it had (SHIFT = all SAMPLE tracks). On a WAVETABLE or WT DRUM track, row 3 pads 1 and 2 are LOAD.A and LOAD.B (green): the file list opens in the folder of that layer's table (else Wavetables), with folders and subfolders; jog = pick, PRESS JOG = open a folder or play that table in the layer, \< = up a folder (at the top it closes). The list stays open so you can try the next table; \* marks the one that plays. The pad again closes it. The pads are the same on ENGINE and ENGINE 2. Modulation is set on MOD 1–3 (see below).

### Drum engines: RESO, FB.AUX, FB.TON on ENGINE 3

FM-PERC, SNARE, HANDS, THUMP and SOPHIE have the same extra knobs on their ENGINE 3 page (on a SNARE after WIRES). RESO (knob 1; on THUMP knob 4, on SOPHIE it is under SHIFT + CUTOFF as before) is the resonance of the track filter, left = as before. FB.AUX sends the finished track back into itself through a soft clip, like an aux send that feeds its own input: a little thickens and warms, more overdrives, at the top it howls. It only runs by hand, never by RND or MUTATE, and only while the voice sounds. FB.TON is the tone of that loop: left dark, middle flat, right bright. THUMP also gets its FILTER on ENGINE 3 (knob 3), because it had none. The channel EQ, SAT and MONO stay on the CHANNEL page.

### Engines (MENU → ENGINE)

The list has six groups, each under its own heading: DRUMS (THUMP, SNARE, FM-PERC, SOPHIE, HANDS, WT DRUM), BASS (ACID, SHARK, SID, 101, MS-20), SYNTH (J60, HIVE, WAVETABLE, POLYSIX) and TEXTURE (TEX, DUST, MATTER, NOISE), FX (TANK, NEBULA) and SAMPLE (last). The header shows the group of the engine you are on; the jog skips the headings. The list scrolls; turn the jog to hear each engine at once. SHIFT = all tracks.

[TABLE]

### MOD 1, MOD 2, MOD 3, MOD 4: movement

Every modulation source has its own knobs, and on these pages the label starts with the source: S = speed, W = wave, A = amount, D = destination. Each source moves one destination. A **\*** after a destination on a D knob means that another source of this track has the same destination; the bottom line then adds ALSO and the names of those sources (for example ALSO LFO2,ENV).

| | |
| MOD 1 | LFO1.S, LFO1.W, LFO1.A, LFO1.D, then the same for LFO2. SHIFT + A = LFO1.O / LFO2.O, the OFFSET: in the middle (0) the LFO swings up and down around the knob it moves, as before; to the right the swing moves up until, fully right, it only goes above the knob; to the left it moves down until it only goes below. The size of the swing stays AMOUNT, so with AMOUNT 0 the offset does nothing. S is on the clock: PAT, 8BAR, 4BAR, 2BAR, 1/1 down to 1/256. SHIFT + S = free in hertz, 0.05 to 100 Hz. The last turn decides: turned without SHIFT the LFO is on the clock, turned with SHIFT it is free; the screen shows 1/16 or 3.2 HZ. W picks the wave: SINE, TRI, SAW UP, SAW DN, SQUARE, S&H, RANDOM. SHIFT + W = LFO1.P / LFO2.P: the wave starts later in its cycle, 0 to 315 degrees in steps of 45, so two LFOs on the same speed do not peak together (180 turns SINE, TRI and SQUARE upside down). |
| MOD 2 | Knobs 1–4: LFO3.S, LFO3.W, LFO3.A, LFO3.D; knobs 5–8: LFO4.S, LFO4.W, LFO4.A, LFO4.D. A third and a fourth LFO per track that work exactly like LFO 1 and 2 (SHIFT + S = free in Hz, SHIFT + W = PHASE, SHIFT + A = OFFSET). |
| MOD 3 | Knobs 1–4: ENV.AT, ENV.DC (attack and decay, 0 to 4 s), ENV.A, ENV.D: an envelope that starts on every hit of the track, rises to full over ENV.AT and falls back to 0 over ENV.DC. Knobs 5–8: E2.AT, E2.DC, ENV2.A, ENV2.D, a second envelope exactly like the first, with its own destination. |
| MOD 4 | RNDA.S, RNDA.A, RNDA.D on knobs 1–3, knob 4 empty, the same for RND B on knobs 5–7, knob 8 empty: random values on the clock. SHIFT + A = SMOOTH: 0 = stepped, further right the values glide. |
| P-LOCK | Options for the P-LOCKs of the selected track, for every locked knob (SHIFT = all tracks). GLIDE = GLIDE: over the last part of each step (OFF, up to 100 % = the whole step) every locked knob glides to the value of the next step (so towards the next trigger), so a TUNE of −12 on one step and 0 on the next slides instead of jumping. HOLD = HOLD: OFF = a P-LOCK lasts until the next trigger, ON = it lasts until the next P-LOCK (round the pattern), also over triggers without one; with HOLD on, turning a locked knob does not change it between the locks. Both only while the sequencer plays. |
| D (destination) | Turn through the knobs of the ENGINE pages (with and without SHIFT; WIRES and OSC knobs with W. and O. in front) TUNE (stepless pitch, ±12 semitones at full amount), CLOCK (the clock of the whole track, /8 to X4: triggers and notes jump along and stay on the beat; CLK.D is not a destination), SEND A and SEND B (how much this track sends; the send effects themselves are shared and stay as they are), FX1.M and FX2.M (the MIX of FX slot 1 and 2 on ENGINE page 6, when that effect has a MIX; CRUSH has a hidden MIX that stays full and only the modulation moves), FX1.T and FX2.T (the effect type of slot 1 or 2: the modulation steps through FILTER, DRIVE, CRUSH, RING, RESO, DELAY and SPRING, never GRAIN or OFF; the new type takes over on the next hit of the track, starts empty and keeps the slot's four knob values; the header then shows the type you hear with ~ in front), REC (SAMPLE only: each new cycle starts a recording); then the first three knobs of each GRID FX slot (FX1.1 to FX1.3 and FX2.1 to FX2.3; the bottom line adds the knob's own name, e.g. GRID FX FX1.1 FREQ), TRIG.P, TRIG.D, TRIG.R and VAR.V (TRIGGERS), VAR.P, CHAOS, STUT.P and STUT.M (STUTTER), EQ.L, EQ.M, EQ.H, CHAN.S and CHAN.C (CHANNEL), SIDE.A (SIDECHAIN), ENV.A, RNDA.S, RNDA.A, RNDB.S, RNDB.A, and last LFO1.S, LFO1.A, LFO2.S, LFO2.A, LFO3.S, LFO3.A (a free LFO's speed in Hz). An LFO may move itself. The bottom line and the pick message show the category in front, e.g. LFO1.D \> ENGINE CUTOFF. Let go of the knob and that destination is picked at once; with your finger still on it, it is picked after 2 seconds of standing still. OFF = no destination. **TRIG.D and TRIG.R** work inside the core, for every ALGO and every pattern length, and a source is read once per loop, at its first step. TRIG.R reads the pattern shifted: a source in the middle (no shift) moves it right when it goes up and left when it goes down, up to one whole loop at full amount; it is on top of the ROTATE knob. TRIG.D thins the pattern out: the knob is at 100 % (every step plays) and a source takes it down; the steps with the lowest weight in the bar (the off-beats) drop out first, the downbeats last, and no step is ever added. With an LFO use its OFFSET (SHIFT + LFO.A) set to below, or the source is only active on half of its cycle. |

Modulation is calculated once per 128 samples, so above about 100 Hz it gets coarse. DEL removes all modulation of the track. A modulation on DECAY never turns DRONE on: only the knob itself, fully open, does.

### FX SLOTS

Two kinds of effects, as on a mixing desk. **Slots** are insert effects: two per track, the track's sound goes through slot 1 and then slot 2, and they belong to that track only. The stereo width of a GRAIN or SPRING in slot 1 also goes through slot 2 when that is FILTER, DRIVE, CRUSH or RING (left and right each through it); after a DELAY, RESO, GRAIN or SPRING in slot 2 the width of slot 1 is added as it is. **Sends** (A and B, on PERF) are two shared effects: one of each for all tracks, and every track chooses how much it sends (ENGINE row 4). So at most four effects work on a track: its two slots and the two sends.

The top row of knobs (1–4) = slot 1, the bottom row (5–8) = slot 2. The header shows both, for example T1 GRID FX 1:FILTER 2:RING (the page number always shows: with long effect names GRID is left out, then the names get shorter, for example T1 FX 1:PHAS 2:FLAN); touching a knob tells which slot it belongs to. FILTER's TYPE shows LP, BP or HP. MIX is always the slot's last knob (4 and 8). DRIVE's third knob is a bell EQ after the drive: EQ.F picks the frequency (60 Hz–12 kHz), SHIFT + EQ.G sets its gain (−12 to +12 dB, middle = 0). CRUSH has FILTER, BITS, RATE: FILTER is low-pass to the left, open in the middle, high-pass to the right; it filters only what the crush adds, the clean sound stays untouched (low-pass softens the sharp edges, fully left leaves almost the clean sound; high-pass leaves only the fine grit on top); BITS = fewer bits to the right, RATE = a lower sample rate to the right, SHIFT + RATE = JITTER: the sample rate wobbles at random (0 = steady). A new track and INIT start with both slots OFF; the header then says GRID FX (EMPTY). Row 2 picks the type of slot 1 (DRIVE, FILTER, CRUSH, RING, RESO, DELAY, GRAIN, SPRING), row 3 the type of slot 2 (MAXIM, TUBE, FOLD, TAPE, PHASER, FLANGE, WIDE, TANK); hold a pad 1 s to put another effect on it, see GRID FX LIBRARY. Press the lit pad again for OFF: the slot stops taking in sound. DELAY, RESO, GRAIN and SPRING let their tail ring out first (a frozen GRAIN fades); the others stop at once. SPRING is a spring reverb (SIZE, DECAY, TONE, MIX); SHIFT + MIX = FDBK feeds the output back into the springs: a longer, louder, dirtier tail; in the last quarter it goes further, and fully open the springs ring by themselves (held by a limiter). MUTE or STOP silences it. A newly picked effect starts with its knobs in the middle of a safe range. Row 4: the sends, as on ENGINE. After the slots, EFOS Terminal evens out the level automatically (slowly, within −9 to +6 dB), so effects do not make a track jump in volume.

### GRID FX LIBRARY

The 16 pads of rows 2 and 3 on FX SLOTS, and the same pads on MOD 1, MOD 2, MOD 3, MOD 4, P-LOCK and SIDECHAIN, are 16 places for effects, each pad its own: row 2 feeds slot 1, row 3 slot 2. Press a pad = that effect on, press it again = off. **Hold a pad for 1 second**: the screen shows ROW r PAD n and the jog picks which effect from the library sits on that pad, one effect per click (SHIFT + jog jumps to the next group), skipping effects already on another pad of the same row (each effect once per row), stopping at the first and the last (the effect you pick is heard at once); let go and the pad keeps it. The library is in groups, and the screen shows the group of the effect: FILTER (FILTER, RESO, TANK), DISTORTION (DRIVE, CRUSH, MAXIM, DENSE, TUBE, SPIRAL, FOLD, TAPE, HUGE), DYNAMICS (PRESS, OTT), MODULATION (PHASER, FLANGE, ENSMBL, RING, VOCODR, A.TUNE), DELAY (DELAY, TP.DLY), REVERB (SPRING), GRANULAR (GRAIN, NEBULA), STEREO (WIDE). Knob 2 jumps to the first effect of the next or previous group. A pad that holds an effect you picked from the library (not the pad's own default) is green: dim when off, bright when on. The choice of the 16 is saved with the preset; INIT and a new preset start with row 2 DRIVE, FILTER, CRUSH, RING, RESO, DELAY, GRAIN, SPRING and row 3 MAXIM, TUBE, FOLD, TAPE, PHASER, FLANGE, WIDE, TANK.

| | |
| VOCODR | VOCODER: the track's own sound (for example a recorded voice on SAMPLE) shapes a carrier through 16 bands from 100 Hz to 8 kHz. CARR = the carrier: NOISE (whispering), SAW, PULSE, TRI or SINE (an oscillator on the track's own notes, so on its melody in the scale; it reads the pitch lane on every step, also without hits, and follows LIST.N; SAW works best, SINE and TRI have few harmonics and sound thin), TUNE (a saw on the pitch of the sound itself, snapped to the scale: a robot that sings what you sing), T1 to T8 (another track's sound, taken as the SIDECHAIN takes it). FORMNT moves the carrier's bands 0.5x to 2x (small or big voice; SHIFT + FORMNT = OCT, the oscillator's octave from -2 to +1), TIME = how fast the bands follow (2 to 300 ms), MIX. The hiss above about 5 kHz of the track goes through as it is, so S and T stay clear. |
| A.TUNE | AUTOTUNE: finds the pitch of the sound (80 to 1200 Hz) and pulls it to the nearest note of the track's scale (the main scale when MAIN is on; scales that are not 12 notes per octave use their nearest semitones). SPEED (HARD = at once, the robotic effect; to the right up to 300 ms, more natural), AMOUNT (how much of the way to the note), TRANSP (-12 to +12 semitones), MIX. Works best on one voice or one instrument at a time; with a chord or noise it leaves the sound as it is. |
| MAXIM | A maximizer: Airwindows ADClip8. BOOST, CEIL, MODE (the eight ADClip modes), MIX. |
| DENSE | Airwindows Density2: density and saturation. DENS, HPF, OUT, MIX. |
| TUBE | Airwindows Tube2: tube warmth. INPUT, TUBE, MIX. |
| SPIRAL | Airwindows Spiral2: smooth distortion. INPUT, HPF, PRES, MIX. |
| FOLD | Airwindows Fracture2: a wavefolder. DRIVE, FRACT, THRESH, MIX. |
| TAPE | Airwindows ToTape8: tape. INPUT, TILT, FLUTR (flutter), MIX. |
| PRESS | Airwindows Pressure5: a compressor. PRESS, SPEED, MEWI, MIX. |
| HUGE | Airwindows Huge: a big, loud saturation. HUGE, NASTY, MIX. |
| TANK | The TANK engine's filters as an effect on the track: DRIVE, FREQ (30 Hz to 11 kHz), HARM, MIX. SHIFT: RESO (soft to self-oscillating, starts at 86 %), GRIT, ENV (an envelope follower moves both filters up to 4 octaves on loud parts: right up, left down, middle off; starts at UP 50 %), FDBK (as SPRING: the feedback band sits on FREQ and goes round through one period of filter 2, so it howls on every FREQ; from about 70 % it sustains, above 85 % it wanders and runs away; STOP silences it). TANK on a TANK engine, or on a WAVETABLE, is meant to go strange. |
| NEBULA | The NEBULA engine's Clouds as an effect on the track's own sound: POS, SIZE, DENS, MIX. SHIFT: ALGO (GRAIN, STRET., LOOP.D, SPEC.: granular, stretch, looping delay, spectral), TEX, REVERB, FDBK (its right end = FREEZE). The same module as GRAIN, which stays granular only; like GRAIN it asks a lot of the CPU. |
| TP.DLY | TAPE DELAY, a tape echo on the clock: every repeat a little darker and more saturated, as tape wears: TIME (1/32, 1/16, 1/16D, 1/8, 1/8D, 1/4, 1/4D, 1/2; follows the track's CLOCK), FDBK (above about 95 % it holds itself: dub, the saturation keeps it in bounds), FILTER (in the feedback: left of the middle every repeat darker, right thinner, middle open), MIX. SHIFT + FDBK = WOW (the tape's slow wobble and fast flutter), SHIFT + FILTER = SAT (tape saturation in the loop, also darker). The loop of the send TAPE in a slot. Slot OFF: the repeats ring out. |
| BBD | A dirty bucket-brigade delay, in the DELAY group: like the old BBD chips, the clock sets the time and the bandwidth together, so a longer time is also duller, and every repeat loses a little more top. TIME (15 ms to 500 ms, free, not on the clock; a new TIME glides and bends the pitch), FDBK (the top runs away, held by the saturation: by hand only, MUTATE and RANDOM never go there), GRIT (noise that builds up in the repeats, drive, jitter of the clock and a faint trace of the clock itself), MIX. SHIFT + FDBK = LFO.D (the depth of the slow clock wobble). Slot OFF: the repeats ring out. |
| FREAK | An experimental delay: two taps (the second a golden-ratio away) feed two resonators, a fifth apart, that ring the repeats; two slow internal LFOs and a chaos source (a logistic map) move the time and the resonator tuning. TIME (free, 25 ms to 1 s, or on the clock when SYNC is on: 1/32 to 1/2), FDBK (the top runs away: by hand only), CHAOS (from a calm drift to full chaos), MIX. SHIFT + TIME = SYNC (turn to the right = on, the knob then shows the note value), SHIFT + FDBK = MOD (the internal LFOs), SHIFT + CHAOS = RESO (the pitch of the resonators, 70 Hz to 5 kHz). Slot OFF: the repeats ring out. |
| OTT | A three-band compressor that pushes loud parts down and pulls quiet parts up, in the style of the well-known OTT (bands split at 120 Hz and 2.4 kHz). DEPTH (how hard, with make-up gain), TIME (attack and release, 1/8 to 8 times), UP (how much the quiet parts come up), MIX. Ported from TinyHouse's multiband compressor (BSD-3, own code there). |
| PHASER, FLANGE | The phaser and flanger of the sends, in stereo. RATE, DEPTH, FDBK, MIX. |
| WIDE | Mono to stereo: a short delay on one side (Haas). WIDTH, TIME (1 to 30 ms), LOW.C (keeps the low end in the middle). |
| ENSMBL | The chorus of the sends, in stereo, wide. RATE, DEPTH, WIDTH, MIX. |

The Airwindows effects by Chris Johnson (MIT) are ported unchanged. MENU \> VERSION shows how much CPU one slot of each effect takes on your Move.

### SIDECHAIN

ENGINE 7/8: another track ducks this one.

| | |
| AMOUNT | How deep the duck goes, 0 = off. |
| TIME | How long each duck lasts, against the source. Middle = FOLLOW: the duck follows the source's level (down at once, back in about 150 ms). To the left (−) it lets go earlier than the source: after each hit of the source it dies away in 1 s down to 1/64 s, so a long kick can give a short pump. To the right (+) it holds on longer: back in 150 ms up to 1.5 s. SHIFT + TIME = FILTER: a filter on what the sidechain hears (not on the sound): to the left low-pass (only the kick's low end ducks), to the right high-pass, the middle = off. |
| SOURCE | The track that ducks this one: OFF, T1–T8 (T1 by default). |

The duck works after the slots and the channel strip, so slot tails duck too; send A/B on POST get the ducked sound, PRE does not.

### CHANNEL

ENGINE 8/8: a channel strip at the end of every track, the same for every engine, before the track's LEVEL and pan.

| | |
| EQ.L, EQ.M, EQ.H | Low shelf (120 Hz), mid bell, high shelf (8 kHz): −12 to +12 dB, 0 in the middle. |
| EQ.F | The frequency of the mid bell, 100 Hz to 8 kHz. |
| MONO.B | BASS MONO: how much of the low end goes to the middle (pan and stereo width alike). SHIFT + MONO.B = MONO.F: below which frequency, 60 to 300 Hz. |
| SAT | Analog console saturation before the compressor: Airwindows Channel9 by Chris Johnson (MIT), 0 = off up to 200 %. SHIFT + SAT = S.TYPE, the console: NEVE, API, SSL, TEAC or MACKIE. |
| COMP | A simple compressor, one knob: how much. Attack and release are fixed, the level is made up automatically. It works before the SIDECHAIN, so the ducking stays. |

Knob 5 is free. SHIFT + a knob sets all tracks (EQ.L, EQ.M, EQ.F, EQ.H, COMP); MONO.B and SAT have their own SHIFT job.

### GRAIN

The granular mode of Mutable Instruments Clouds, ported from its open-source code (MIT): up to 40 grains from the last 1.3 seconds of the track, the module's diffuser and its reverb, with 16-bit grains and the reverb's 12-bit memory as on the module. The grains spread over the stereo field; that width joins the track after its pan.

| | |
| SIZE | Grain length, about 30 ms to 0.5 s. SHIFT + SIZE = POSITION: how far back the grains read, from just now to the oldest sound. |
| DENS | Left of the middle: grains at an even rate (EVN), more towards the left end. The middle: no new grains (NONE). Right of the middle: grains at random moments (RND), more towards the right end. SHIFT + DENS = TEXTURE (TEX): the grain shape, from hard edges through a triangle to a smooth bell; the last quarter adds the diffuser, which smears the grains together. |
| PITCH | Left half: −12 to +12 semitones, 0 in the middle of that half. Right half: every grain gets its own random pitch, from 0 up to ±12 semitones at the right end. SHIFT + PITCH = REVERB: the Clouds reverb on the grains. |
| MIX | Dry to wet. SHIFT + MIX = FDBK: the grains go back into the buffer. At the right end the knob shows FREEZE: recording stops, the grains keep playing what is in the buffer, and the reverb opens up as on the module. |

Presets from before v83 load with their old DENS as random grains and their old PITCH in the same semitones; TEXTURE starts in the middle and REVERB at 0.

GRAIN costs more CPU than the other effects. If you place one while the CPU load is 60 % or more, the screen shows CPU HIGH: 78%; it is placed anyway. Whenever the CPU load reaches 85 % (for example many UNISON voices), the screen shows CPU HIGH 87%, at most once every 10 seconds.

## 7 PERF

**OUT meter:** on the PERFORM pages the header shows the output level, −36 to 0 dBFS, with a slow fall. The box at the right end, as high as the level bar, is filled for 1.5 s when the output reached the soft ceiling. **Clip warning per track:** when the selected track's peak (after LEVEL and its effects, before the master) reaches −3 dBFS, the bar under its LEVEL number blinks fast while the track sounds. Turn LEVEL or the compressor down until it stops. **Gain staging:** the 8 tracks are summed with 12 dB of headroom through an analog-style summing amp (clean at normal levels, a soft, slightly asymmetric rounding only when many loud tracks pile up). The output stays clean up to −3 dBFS; above that a soft knee keeps every peak under −0.3 dBFS. COMP AUTO make-up aims the peaks at −3 dBFS at the output (below the overload block of the OUT meter).

### PERFORM

| | |
| Knobs | DENS (break / fill, middle = off), PROB (the master probability for every hit of every track, 100 % = all play), CHAOS (per hit: the velocity varies, now and then a roll in the grid, 2 hits as 32nds or 4 hits as 64ths starting on the hit, or a short glitch; pitch drifts only a few cents, like an old synth; it works on all tracks like the other PERFORM knobs: hold one track pad in row 1 and turn = only that track), FILTER (low \< off \> high), DELAY, WASH (opens send A a little on every track and pushes its tail: a quick wash over everything; send B, the delay by default, is left alone, it has its own DELAY knob), COMP (push the master compressor), MAKEUP (the master make-up gain that goes with COMP, for all tracks: far left = AUTO, as loud as without the compressor, then 0 to +12 dB; the same knob as MAKEUP on the COMP page). The track volume is LEVEL on ENGINE page 1, knob 8. While audio runs the header shows the CPU load. |
| Pads | Row 2 = MUTATE SOUND, one pad per track (pad 3 = T3): the sound of that track changes a little (never its pitch), so a few presses give a clearly different sound. SHIFT + pad = only a new pattern for that track, the sound stays. The pad lights, the track is selected and the step row shows its pattern for two seconds. Row 3 = MUTATE per part: SOUND, TRIGGERS, PITCH, LENGTH, FX, PROB, CHAOS. Row 4 = BACK in the same order, each pad the opposite of the pad above it: **with a preset loaded** (the preset with the number on the PRESETS list) the part goes back to the **last saved version of that preset**; **without a loaded preset** it goes to default: SOUND (the default kit, see INIT), TRIGGERS (calm), PITCH (tracks 5–8 RANGE 8, the others off), LENGTH 16, FX (off), PROB (100 %), CHAOS (off). Pad 8 = ALL: with a preset loaded the whole preset (all tracks, tempo stays) goes back to its last saved version, without one everything goes back to default. Rows 3 and 4: without SHIFT the selected track, SHIFT = all tracks. One exception: SHIFT + pad 8 of row 4 = ALL RANDOM: every track, everything new at once: triggers (with a random ALGO), melody, sound, effects, PROB, CHAOS and the length (4, 8, 16, 32 or 64), and here also ATTACK, DECAY, CURVE, LEVEL, PAN and PITCH, which random leaves alone everywhere else. The engines stay. UNDO takes it back. After a press the bottom line shows the new value of the selected track, for example T1 LENGTH 32, T1 PROB 65% or T1 FX DRIVE + RING; with SHIFT it starts with ALL:. UNDO takes any of these back. REPEAT is on TRIGGERS row 4. |
| Steps | The sequencer of the selected track, as on every page: steps and track length work here too. |
| MASTER LENGTH | SHIFT + \< \> (or SHIFT + the arrow keys) on any PERFORM page: OFF, 1/16, 1/8, 1/4, 1/2, 1, 2, 4, 8 or 16 bars (1/16 = one step). Every track keeps its own length, but all start again together on each master boundary. Saved with the state. Because of this, NUDGE (SHIFT + arrow keys) does not work on PERFORM. |

### PERFORM 2

| | |
| SWING | Knob 1: every second 16th comes later, for all tracks. OFF (50 %, straight) to 75 %. |
| EVO.AM, EVO.IN, EVO.BR, EVO.AMT | Knobs 2, 3, 4 and 8: EVOLVE, the ALL RANDOM pad (SHIFT + the white pad) done slowly. EVO.BR is how many bars one round takes: OFF, 8, 16, 32 or 64. Every round a new ALL RANDOM is drawn as a target and the sound glides there over those bars; the next round starts from where it is. EVO.AM (0 to 100 %) is the share of the values that take part. EVO.AMT (knob 8, 0 to 100 %) is the master amount: how far the sound glides in a round; at 0 (HOLD) the rounds stop moving anything and the present state stays, at 100 % it is full. EVO.AM, EVO.IN and EVO.AMT turn in steps of 5 %, and 0, 25, 50, 75 and 100 % hold for 3 clicks so they are easy to land on. EVO.IN (0 to 100 %) is how far it goes and how much joins in: the sound always, the effect knobs from about 25 %, the triggers from about 50 %, the pitch from about 75 % (as a chance per track that grows to certain at 100 %). Triggers, pitch and lengths jump at the start of a round, everything else glides. The effect types, the engines, the master effects and the master compressor stay. A knob you turn yourself is left alone for the rest of the round. Changing the EVO.BR or loading a preset starts a new round. |
| MAIN.S, MAIN.R | Knobs 5 and 6: the MAIN key. It overrules the SCALE and ROOT of every track with RANGE above 0. MAIN.S fully left = OFF: each track plays its own SCALE and ROOT (PITCH 2). While MAIN is on, synth tracks with RANGE OFF snap to the nearest note of the key too. |

### SEND A and SEND B

| | |
| T1 SND, T1 PRE | The only two knobs of this track (the label shows its number): how much of it goes to the send, and PRE = before the track level (level 0 then leaves only the wet sound). |
| TYPE, 4 knobs, RETURN | Shared by all tracks (the header says SEND A PLATE: ALL); changing them changes the send for every track: ROOM (SIZE, DAMP, TONE, WIDTH: a room, after Freeverb; SIZE at the top = FREEZE), HALL (SIZE, DECAY, TONE, MOD: a big wide hall, a port of Airwindows Galactic; MOD detunes it), PLATE (the plate reverb of earlier versions), SPRING (see below), SHIMMER (SIZE, DECAY, SHIMMER, TONE: the plate with an octave up fed back into it, through the pitch shifter of Clouds; SHIMMER = how much), CLOUDSEED (SIZE, DECAY, MOD, TONE: a lush, long reverb, a port of the Schwung CloudSeed module; TONE cuts the highs, it comes 3 ms later than the other send), DELAY, TAPE (SHIFT + FDBK = FILTER on the repeats: low-pass left, high-pass right, open in the middle; each repeat gets darker or thinner), BBD, PHASER, FLANGE, CHORUS, LOOP (a driven feedback loop, like a wild tape echo), GRAIN (SIZE, DENS, PITCH, TEX; Clouds with a little reverb, wide stereo, one cloud for every track that sends to it; WASH on PERF raises its FEEDBACK when it sits in send A), SPRING (SIZE, INTENS, TONE, DRIVE: a tank of 3 springs of different length, driven harder for more boing; SIZE = the length of the springs (20 to 200 ms); TONE = left dark, right bright; INTENS = INTENSITY: the decay up to 85 %, above that the tank feeds back and fully open it runs away, held by saturation, like TAPE; WASH raises it in send A). |
| TONE (PLATE) | Works only on what goes into the reverb: left = low-pass down to 300 Hz, middle = OPEN, right = high-pass up to 3 kHz. You hear it only in the reverb. |

Pads: only row 4, the same send pads as on ENGINE: pads 1–4 SEND A at 5, 10, 20 or 35 %, pads 5–8 SEND B; pads 4 and 8 have their own colour and their own value: hold one and turn the jog to set it (0–100 %, the screen shows it; SHIFT = all tracks), it is kept per track and in the preset, and the pad changes colour when it is not the default 35 %; pad 1 or 5 again while lit = that send off (pad 1 white); the other pads only set their level, so SHIFT + the same pad puts every track on it. Selected track, SHIFT = all tracks. Rows 2 and 3 are empty here.

### COMP

The master compressor: TYPE (GLUE, PUNCH, SMASH), THRESH, RATIO (fully right = LIMIT), ATK, SAT, REL (release), MAKEUP and MIX on knob 8. MAKEUP fully left = AUTO (the compressed bus as loud as the dry bus, but never louder than −3 dBFS at the output, so the AUTO setting cannot clip), turned up = 0 to +12 dB by hand in steps of 0.1 dB. The bar at the top shows a meter next to COMP: how much it compresses, 0 to 20 dB. The sum of the tracks and sends reaches the master FX and the compressor 6 dB down (headroom), and is brought back up at the very end, so COMP and SAT do not saturate at once.

### ALL ENGINE, ALL TRIGGERS

One parameter for all eight tracks: pad row 2 picks the parameter, the knobs show it for each track. SHIFT + a knob moves all tracks by the same amount. With nothing picked the bottom line reads ROW 2 PADS: PICK THE VALUE.

On ALL ENGINE, row 4 pad 2 picks VAR.D: decay variation for each track (knob 1 = T1 ... knob 8 = T8). Unlike the one-shot random of row 3, VAR.D keeps changing the decay on every hit, like VAR.S does for the sound.

Pad row 3 gives the picked parameter a random value, full range, on the track above it (pad 5 = T5); SHIFT + a row 3 pad gives every track its own random value. Row 4 pad 1 sets every parameter of the page for all tracks at random, in safe ranges, DECAY stays as it is: LEVEL 80–120, FILTER never fully closed, DRIVE and NOISE below the top; on ALL TRIGGERS the variations stay below half, PROB above 60 %, DENS in the middle, LENGTH 4–128 and CLOCK /2, 1 or X2. UNDO takes both back.

## 8 Presets

A preset is a snapshot of everything you hear: all eight tracks (sounds, patterns, melodies, mutes, effects), the sends, PERF (with scale and compressor) and the recordings. The tempo, the master volume and solo are never stored: loading a preset keeps your tempo. There are 64 slots.

![PRESETS screen](presets.png)

### Reading the screen

| | |
| Top left | PRESETS. |
| Top right | What the jog does: LOAD, or SAVE on an empty slot. While the PRESET LOOPER runs: LOOP 2/3. |
| List | The slots. The highlighted one is the slot you are on; ---- = empty. The **number in an inverted block** = the active preset: the one you last loaded (also PATTERNS ONLY or SOUNDS ONLY), last saved, or the one the PRESET LOOPER plays; it stays after switching off or an update. \* after its name = you changed something since it was loaded or saved (the tempo does not count). After INIT (SHIFT + DEL) the active block and the cursor go to the first empty slot. Press the jog on the active preset again: OVERWRITE? with NO / YES (the jog picks, a press confirms, \< cancels); YES saves what you hear now over it, for quick small changes. "\>" on the right = the slot the PRESET LOOPER plays. |
| Bottom line | What happened or what the jog will do: SAVED 02, LOADED 02, EMPTY SLOT, PRESS JOG: SAVE, NEXT BAR: NAME, … |

### Opening

MENU → PRESETS, or SHIFT + MENU. \< goes back.

### Actions: hold SHIFT

Hold SHIFT: a list of actions fills the screen: LOAD, PATTERNS ONLY, SOUNDS ONLY, OVERWRITE, RENAME, INIT, PRESET LOOPER, SONG MODE, CLEAN UP, DELETE. Keep SHIFT held, turn the jog to an action and press the jog: it is done at once on the slot you were on (its number is in the header). Let go of SHIFT without pressing and nothing happens. OVERWRITE, CLEAN UP and DELETE ask for a second press. Without SHIFT the jog press always does LOAD (SAVE on an empty slot).

### Save

1. Turn the jog to an **empty** slot (----).
2. Press the jog. The slot gets a random name and the bottom line says SAVED.

To save **over** an existing preset: hold SHIFT, turn the jog to OVERWRITE and press the jog twice. The whole screen then says SAVED with the preset's number and name for a moment (also after OVERWRITE? YES).

**INIT** in the action list does the same as SHIFT + DEL: a fresh INIT patch, and the cursor and the active block go to the first empty slot (----). Nothing is saved yet. Make something, open PRESETS and press the jog on that empty slot: it is saved there under a random name. With no empty slot left it says so and does nothing.

### Load

1. Turn the jog to a filled slot.
2. Press the jog. While playing, the preset comes in on the next bar (the bottom line says NEXT BAR); when stopped, at once.

Changed your mind? UNDO brings back what you had.

### Load only a part

| | |
| LOAD | The whole preset. This is what you want almost always. |
| PATTERNS ONLY | Only rhythms and melodies (and the mutes); your current sounds stay. |
| SOUNDS ONLY | Only sounds and effects; your current patterns stay. |

### PRESET LOOPER

Plays the saved presets one after another, each for a set number of bars, changing on the bar. Empty slots are skipped. Open it with LOOP, or hold SHIFT in PRESETS and pick PRESET LOOPER.

| | |
| Knob 1 FROM | The first slot. |
| Knob 2 TO | The last slot; fully left = ALL (every saved preset). FROM may be above TO. |
| Knob 3 BARS | How long each preset plays: 1, 2, 4, 8 or 16 bars. |
| Knob 4 REPEAT | How many rounds: 1X to 9X, fully right = ENDLESS. After the last round the looper stops and the last preset plays on. |
| Jog press | START / STOP. |

While it runs, the bottom line on every page shows LOOP 3/7 2 BARS ROUND 1/4 (the preset, the bars left of it, the round) with a bar that fills while the preset plays. \< stops it, on every page, before \< does anything else. SHIFT + LOOP starts and stops it from anywhere. Loading a preset by hand also stops it. The settings are kept with your presets.

### Delete

Quickest: hold DELETE (the X button), put the jog on the slot and press the jog twice: the first press asks, the second empties the slot. Or put the jog on the slot, hold SHIFT, turn the jog to DELETE and press twice. UNDO right after brings it back.

### Clean up

RENAME gives the preset on the slot a name of your own. A list comes up: INTRO, VERSE, CHORUS, BRIDGE, SOLO, BREAK, BUILD, DROP, OUTRO; turn the jog and press it to take that name (a name that is already used gets a number: VERSE 2). The last row, TYPE, spells a name letter by letter, up to 14: turn the jog for the letter, press it for the next one, \< when you are done (it saves the name). \< in the list goes back without renaming.

SONG MODE plays your presets as a song, in any order: a list of rows, each row one preset played a number of times. Turn the jog to a row; knob 1 picks its PRESET, knob 2 how many TIMES (1 to 16; also SHIFT + turn the jog), knob 3 how many BARS each time (1, 2, 4, 8, 16). Knob 8 is LOOP for the whole song: ON = after the last row it starts again at the top; OFF = the song stops after the last row and that last preset keeps playing (like the PRESET LOOPER). **Hold SHIFT** to see what the knobs do: the screen shows PRESET, TIMES and BARS of the row you are on and LOOP on knob 8; let go and the list is back. The bottom line also reminds you (K1 PRESET K2 TIMES K3 BARS), and touching a knob shows what it sets on that row. The last row, + ADD ROW, adds a row (a copy of the one above) and shows LOOP ON / OFF; DEL held + jog press deletes the row you are on. Press the jog on a row to start the song (from the top) or to stop it. \< stops the song and goes back to PRESETS in one press; on any other page \< also stops it, and SHIFT + LOOP does too. Each preset comes in on the bar, like the PRESET LOOPER. While it plays, the highlighted row follows the row that plays, PRESETS shows SONG 3/7 at the top and \< STOPS THE SONG at the bottom, and the bottom line of the other pages says SONG 3/7 VERSE 1/2 \< STOPS: row 3 of 7, preset VERSE, its first of two times. The song is kept with your presets; CLEAN UP keeps the rows on their presets.

CLEAN UP moves all filled slots up so there are no empty slots between them, in the same order. Press the jog twice: the first press asks, the second does it.

### Screensaver

MENU \> SCREENSAVER sets the type (INTRO, STARS, BOOT) and the wait (OFF, 1, 5 or 25 MIN; 5 is the default). PREVIEW shows it at once. The music keeps playing; the first press or turn only wakes the screen and does nothing else (touching a knob or letting go does not wake it). Opening EFOS plays the INTRO once; any press or turn skips it.

### MIDI

MENU \> MIDI \> CLOCK IN: AUTO (default) follows an incoming MIDI clock only when Move itself follows one, EXT always follows the clock that comes in, INT never (EFOS's own TEMPO leads). MENU \> MIDI \> MIDI IN opens a monitor of what comes in on the USB-A port: the last 8 messages (channel, notes, CC, bend and so on, with a count when the same one repeats) under two first lines: UI CALLS n with the raw bytes of the last message (also a message EFOS does not understand), and DSP S0 S1 S2 S3 with how many messages the Move passed on to EFOS by source and C = clocks; messages that arrive that way start with S and the source number. If a controller shows nothing at all, nothing reaches EFOS, START and STOP, and at the top right whether a clock comes in. If a controller does nothing, look here to see whether anything arrives at all.

MENU \> MIDI \> CLOCK OUT (OFF by default) sends MIDI clock to the USB-A port: START when EFOS plays, 24 clocks per quarter on EFOS's tempo, STOP when it stops. No clock goes out while EFOS itself follows an incoming clock. CLOCK SENT shows how many clocks the Move took (OK) and refused (X). The INPUT, OUTPUT and channel rows are for the web app; MIDI notes in and out are not on the Move yet. Following an incoming MIDI clock: see chapter 9.

MENU \> MIDI \> CONTROLLER is for a MIDI controller on the USB-A port, such as a Faderfox EC4, UC4 or E16, or an ATOV Faderpunk:

- **DEVICE**: AUTO (default), EC4, E16, UC4, FADERPUNK or OTHER. With AUTO, EC4 or E16, CC 1-16 on channel 1 are read as relative knobs (the E16 layout): CC 1-8 turn knobs 1-8 of the page you are on, CC 9-16 the same knobs with SHIFT. Note 16 on channel 1 is SHIFT. UC4, FADERPUNK and OTHER read every CC as an absolute knob (0-127), for LEARN only.
- **E16**: plug it in and it works. With DEVICE on AUTO or E16, EFOS sends the E16 the message that puts it in this layout (ENTER REMOTE MODE) every 2 seconds until it answers; a toast then shows E16 CONNECTED.
- **EC4**: set it up once in Schwung (Global Settings \> Surfaces \> EC4 Setup), which writes the same layout into the EC4. After that it works with DEVICE on AUTO or EC4.
- **FOLLOW** (ON by default): the controller's 16 knobs follow the page on the screen, as above. OFF: only learned knobs do something.
- **LEARN**: ON, then touch a knob on the Move (with SHIFT if you want its SHIFT function) and turn a knob on the controller: that controller knob now always sets that knob, on that page, from any page. The screen shows LEARNED: CC 20 \> LEVEL. Turn LEARN OFF when you are done.
- **LEARNED**: the list of learned knobs. DEL + jog press removes one; CLEAR ALL removes them all (press twice).
- **MAPPINGS**: saved mappings. A mapping holds the DEVICE, FOLLOW and all learned knobs. NEW starts a mapping from the DEVICE you have chosen (without learned knobs) and names it after the device with a number: FADERPUNK 1, FADERPUNK 2. The mapping you are working in saves itself on every change (DEVICE, FOLLOW, LEARN, removing). Jog press loads a mapping, which also sets its DEVICE. SHIFT + jog press renames it (the same list and TYPE as the PRESETS rename). DEL + jog press, twice, deletes it. The active mapping is marked ACTIVE.

Keep Schwung's own setting for the surfaces on CC ONLY, otherwise Schwung takes CC 1-16 for itself and EFOS does not see them.

## 9 On the Move

### Install and update

EFOS Terminal is a module for **Schwung**, the module host for Ableton Move. With Schwung installed, open the Schwung Manager in a browser on the same network: http://move.local:7700. Use **Install Custom Module** \> **From Tarball** with the file efos-module-\<version\>.tar.gz. Installing a newer file updates EFOS; your presets and settings stay.

### Open, park, quit

| | |
| Open | From Schwung's overtake modules: EFOS Terminal. Opening plays the INTRO once; any press or turn skips it. |
| \< (no menu open) | Parks EFOS: you are back on the Move and EFOS keeps playing. Open it again to carry on. When the PRESET LOOPER or SONG MODE runs, \< stops that first. |
| SHIFT + \< | Quits EFOS. The state is saved first. |
| Move's own set | When EFOS opens while Move's own set plays on Move's own clock, Move's transport is stopped, so only EFOS plays. |
| Schwung settings | Leave EFOS (\< or SHIFT + \<), then SHIFT + touch the volume knob + step 2. |

### MIDI clock in

When the Move follows an external MIDI clock (Move's MIDI sync setting), EFOS follows it 1:1: **Start** = play from step 1, **Stop** = stop and back to step 1. Steps stay locked to the clock. The tempo is measured over the last 4 beats and held until the clock really changes, so synced delays and LFOs do not warble. PLAY on EFOS while a clock runs (no Start seen) starts at once and stays on the clock. Without an external clock, EFOS's own TEMPO leads. MIDI clock out and a controller on USB-A: chapter 8, MIDI.

### Storage

**Presets** are files you can see: /data/UserData/UserLibrary/EFOS/Presets/, one file per preset (01 NAME.json, the number is the slot). What a save replaces and what a delete removes is first copied to Presets/Backup/ (.bak, the last version of each). To back up or share presets, copy the folder; to put one back, copy the file into the folder and restart EFOS. Presets from an earlier version (the single file efs-presets-v1.json in the folder below) are moved to the new folder at the first start; that old file stays where it is. Settings and the last state are files in /data/UserData/schwung/efos/ on the Move; sample recordings in /data/UserData/schwung/efos/recordings/. They survive module updates. The last state is written every 10 seconds and shortly after every preset SAVE.

### Not on the Move yet

MIDI notes in and out, and preset files (LOAD, SAVE, EXPORT and IMPORT, which the web app has; on the Move they are left out of the menus). Presets in the 64 slots work and are kept on the Move.

EFOS Terminal never goes silent on purpose: runaway sounds are reset on their own, and the state is saved every few seconds. Where a value is out of range, the engine keeps playing.

Source and releases: https://github.com/screechpowers/EFOS-Terminal.

## Thank you ♡

To the people whose code, fonts and ideas EFOS Terminal is built on.

### Code and fonts we use

| | |
| Robin Schmidt | Open303 (MIT): the ACID engine follows it |
| James Fish | Omega (MIT): THUMP plays its eight kick models |
| Chris Johnson | Airwindows (MIT): SAT (Channel9) and the library effects MAXIM DENSE TUBE SPIRAL FOLD TAPE PRESS HUGE |
| Roland Rabien | gin (BSD-3): the WARP page follows its wavetable oscillator (bend, formant, fold, asym), as ported in TinyHouse (Mathew Taylor, BSD-3), where OTT also comes from |
| Charles Vestal | Schwung and its font4x5 (MIT): every letter on the screen and the device |
| megadake | Movy (MIT), where we found font4x5 |
| savingaurora | Elektron Pixel Font (CC BY-SA 3.0): the headings of this manual |

### Ideas we built on

| | |
| Émilie Gillet | Mutable Instruments Clouds: GRAIN and NEBULA are ports of its code (MIT), with stmlib's FFT |
| Andrew Simper | Cytomic state-variable filter |
| Välimäki, Parker and Abel | Parametric spring reverberation (2010): SPRING |
| Eowave | Quadrantid Swarm: HIVE follows its VCO models |
| Herman Gillis (Sherman) | The Sherman Filterbank 2, and Malefond's court-cirKuit: TANK is built after how they work (own code) |
| Antti Huovilainen | Transistor ladder model: SHARK's filter |
| Mihaly Horvath (Hermit) | jsSID: the SID engine is a port of its voice, ADSR, combined waveforms and filter (WTF license) |
| Jon Dattorro | Plate reverb |
| Batuhan Bozkurt | Otomata (2011): the OTOMAT sequencer follows its rules (own code) |
| Giannoulis, Massberg and Reiss | Compressor design |
| Robin Whittle | Devil Fish: ACID decay |
| Steve Duda | OTT: SMASH compression |
