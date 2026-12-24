# trance-midis

Transcribed MIDI files, from monophonic trance melodies and arps to full dry General MIDI arrangements.

| File | Artist / track | BPM | Key | Length |
|---|---|---|---|---|
| [probspot-together.mid](midis/probspot-together.mid) | Probspot - Together | 136 | Eb minor | 4-bar loop, 4 times |
| [ty-parr-national-aerobic-championship-theme.mid](midis/ty-parr-national-aerobic-championship-theme.mid) | Ty Parr - National Aerobic Championship Theme | 153.09 | F major / D minor -> G major / E minor | 70 bars (1:49) |

## Probspot - Together

### The track

[Probspot](https://www.probspot.net/) is a Swedish progressive house and trance project. Discogs lists the producer as Hans Rikard Fredriksson. Before the label releases, Probspot had an artist page on the original mp3.com. The Wayback Machine has [mp3.com/probspot](https://web.archive.org/web/20010413181435/http://mp3.com/probspot) from April 2001, redirecting to `artists.mp3s.com/artists/210/probspot.html`. That page was never archived.

"Together" comes from the mp3.com years. It is not on Probspot's Spotify page, and I found no commercial release of it. The original upload went down with old mp3.com.

Later releases, from [Spotify](https://open.spotify.com/artist/25b3yInH8F1O0e3GKdc19h):

- *Blueberry* (2004), played on *A State of Trance 500* and *A State of Trance Episode 700*
- *Foreplay EP* (2004)
- *Organic Waveforms* (2005), the debut album on Lost Language
- *Heatsink EP* (2006)
- *Stalker* (2007)

### The MIDI

| | |
|---|---|
| Tempo | 136 BPM. Note onsets fit a 16th grid at 135.99 BPM, and the synced delay gives the same tempo. |
| Pattern | Constant 16th notes, one at a time, mostly in 3-note low-mid-high cells that cross the 4/4 bar. |
| Loop | 4 bars of 64 notes, played 4 times. It starts on the G#5 at the top of the A#3, D#5, F5, G#5 run. |
| Chords | Ebm, Bbm, B, Db/Ab, Abm |
| Range | D#3 to G#5 |
| Delay | The original synth has a dotted-8th ping-pong delay at about -17 dB. The MIDI holds only the dry notes, so add a dotted-8th delay on your synth. |
| Method | Transcribed from a 14-second clip in two independent passes. Notes where the passes disagreed were checked against the audio spectrum. The loop start was corrected by ear in Cubase. |


## Ty Parr - National Aerobic Championship Theme

### The track

Theme song from the 1988 Crystal Light National Aerobic Championship television broadcast, also known as "The Champions". Ty Parr performed the vocal version and Dan Slider contributed instrumental versions. For years it circulated mainly from broadcast recordings before getting digital releases and a physical reissue from Enjoy The Ride Records.

### The MIDI

| | |
|---|---|
| Tempo | 153.09 BPM (`4/4`, 480 PPQN). |
| Key | F major / D minor for bars 1-38, modulating up two semitones to G major / E minor for bars 43-70. |
| Length | 70 bars (108.94 s, 3,930 notes). Spoken announcer intros, roll-call loops, and commercials are omitted. |
| Format | SMF Format 1, 8 tracks (conductor + 7 active General MIDI channels): lead vocal (`GM 65`), choir (`GM 52`), synth brass (`GM 62`), Hook B lead guitar (`GM 29`), rhythm/finale solo guitar (`GM 27` -> `GM 29`), synth bass (`GM 38`), and Ch 10 GM drums. |
| Dryness | Holds only dry notes and program changes, with 0 control-change, pitch-wheel, aftertouch, or sysex events. |
| Method | Transcribed from separated stems of the 1988 broadcast recording across 10 specialist passes and checked against dry `TimGM6mb.sf2` renders. |
