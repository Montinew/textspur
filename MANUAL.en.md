# Textspur — User Guide

[Deutsch](HANDBUCH.md) · **English** · [Español](MANUAL.es.md) · [Polski](MANUAL.pl.md)

Textspur turns recordings into readable text. Everything runs on your own
computer, with no cloud and no account.

This guide covers version 1.5.0 for Windows and macOS.

---

## Contents

1. [What Textspur does](#1-what-textspur-does)
2. [Installation](#2-installation)
3. [Your first run](#3-your-first-run)
4. [The workflow](#4-the-workflow)
5. [The tabs in detail](#5-the-tabs-in-detail)
6. [Settings](#6-settings)
7. [What you end up with](#7-what-you-end-up-with)
8. [Detecting and naming speakers](#8-detecting-and-naming-speakers)
9. [Improving recognition: the vocabulary](#9-improving-recognition-the-vocabulary)
10. [Screen content from videos](#10-screen-content-from-videos)
11. [Translation](#11-translation)
12. [Where Textspur stores its data](#12-where-textspur-stores-its-data)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. What Textspur does

Textspur takes audio and video files and creates a transcript from them. Speech
recognition is handled by [WhisperX](https://github.com/m-bain/whisperX), which
runs locally on the CPU. No data leaves your computer.

What you get goes beyond plain text:

- **Who spoke when.** If you want, Textspur separates the speakers and lets you
  give them names.
- **Timestamps down to the individual word.** These are used for subtitles, and
  in the Speakers tab you can listen to any passage directly.
- **Screen content.** For video conferences, Textspur finds the slides that were
  shown and places them in the document at the right point in time.
- **Translations**, if a suitable service is configured.

**What Textspur is not:** it is not a live transcriber and not recording
software. It works on finished files.

### How long does it take

On an ordinary office CPU, a run takes about as long as the recording itself:
measured at roughly 1.1 times the recording length with speaker diarization. So
an hour of recording is done after a little over an hour. On Windows, no GPU is
needed, and none is used.

On a Mac with Apple silicon (M1 and later), Textspur runs on the GPU and is much
faster: measured on a Mac mini M2 Pro with `large-v3` and speaker diarization, a
66-minute meeting took just over 15 minutes, and a meeting of almost three hours
took about 40 minutes.

---

## 2. Installation

### Textspur itself

The installer is available under
[Releases](https://github.com/Montinew/textspur/releases/latest) as
`Textspur-<Version>-Setup.exe`. It installs per user into
`%LocalAppData%\Programs\Textspur` and needs **no administrator rights**.

The installer is not code-signed, so Windows SmartScreen shows a warning the
first time you run it. Click "More info" and then "Run anyway" to continue. If
you want to be sure, check the file against the checksum published with the
release:

```
certutil -hashfile Textspur-<Version>-Setup.exe SHA256
```

### On the Mac

For Macs there is `Textspur-<Version>-macOS-AppleSilicon.dmg`. Double-click it
to open a window showing Textspur and the Applications folder; drag Textspur onto
Applications, and you're done. From then on, Textspur starts like any other app,
fastest with ⌘ + Space and "Textspur".

The Mac version is **not yet notarized by Apple**. macOS therefore refuses the
first launch with a message saying the app cannot be opened. Here's how to get
past it:

1. Close the message with "Done".
2. Open **System Settings → Privacy & Security** and scroll all the way down.
3. Next to "Textspur was blocked", click **Open Anyway** and confirm with your
   password.

You only need to do this once. Since macOS 15, right-clicking the app and
choosing "Open" is no longer enough.

For the embedded video preview, Textspur needs the VLC player
([videolan.org](https://www.videolan.org)), installed in the Applications
folder. Without VLC, everything else works normally.

### What else Textspur needs

| Tool | Used for | How you get it |
|---|---|---|
| ffmpeg | reading audio, extracting images | The installer offers to install it via winget |
| WhisperX | the actual speech recognition | Textspur sets it up itself on the first run |
| Hugging Face token | speaker diarization | free, see below |
| Tesseract | reading text on captured slides | optional, `winget install UB-Mannheim.TesseractOCR` |

**ffmpeg** is the only prerequisite that really has to be there. On Windows, the
installer's prerequisites page checks for it and offers to install it via
winget. On the Mac, Textspur downloads ffmpeg itself on the first run, together
with WhisperX; an existing installation (for example from Homebrew) takes
precedence. If you prefer to manage it yourself, put it on your `PATH` or enter
the full path in Settings.

**WhisperX** doesn't need to be installed by hand. On the first run, Textspur
asks whether it should set up its own environment, then downloads Python 3.12
and WhisperX into `runtime` in the data folder (section 12). This is a one-time
download of just under a gigabyte. If you already have a Python installation
with WhisperX, enter its path in Settings and skip this step.

---

## 3. Your first run

1. Start Textspur.
2. On the **Source & Output** tab, click **Add...** and select a recording.
3. In the toolbar at the top, click **▶ Start transcription**.

The very first time, a lot happens in the background after that. Textspur sets
up the WhisperX environment and downloads the speech model, about two gigabytes
in total. The live log at the bottom of the window shows what's going on. From
the second run on, this step is skipped.

When the run is finished, the transcript is in the output folder, and the
**Transcript** tab shows the text.

### Turning on speaker diarization

Without speaker diarization, the whole transcript is attributed to a single
catch-all speaker. Diarization requires a free Hugging Face account:

1. Create an account at [huggingface.co](https://huggingface.co).
2. On the page
   [pyannote/speaker-diarization-community-1](https://huggingface.co/pyannote/speaker-diarization-community-1),
   accept the terms of use.
3. Under Settings, create an access token with read permission.
4. In Textspur, enter the token under **⚙ Settings** and enable diarization.

---

## 4. The workflow

Textspur is built around a table. Each row is one recording, and the row holds
everything that applies to that recording.

### One by one or merged

To the right above the table is the **Batch mode** switch.

**Batch is the default and the normal case.** Each recording becomes its own
transcript, with its own folder and its own name. Each file turns green as soon
as it's finished and can be edited in the Speakers tab while the others are
still running. If one file fails, the others keep going; the failed one stays in
the list, marked in red. If you remove a file from the table during the run, the
batch skips it without counting it as an error.

**Merging** is the exception. All recordings are joined into **one** transcript,
which is useful, for example, for a session that was recorded in several files.
In that case, the **first row** applies to the whole run: its export name and
its options. The other rows are locked, and that's exactly how you can tell
which mode you're in.

### What's in a row

| Column | Meaning |
|---|---|
| File | The file name. Green with a check mark: transcribed and editable in the Speakers tab. A red warning sign means the file failed in the last run; the tooltip gives the reason. |
| Export name | The base name for the folder and files. If it's empty, the file name is used. |
| Language | The language of the recording, preset to the default from Settings. Click it to open the selection: a single language or **Mixed** (see below). |
| Length, Format, Size | Read from the file. If it says "n/a", ffprobe is missing. |
| Audio | Keep only the audio track. **The only action that deletes anything.** |
| Copy | Leave the original where it is instead of moving it into the job folder. |
| Slides | Capture presented screen content from the video. |

### What happens to the source file

This is important enough for its own section, because this is where files get
moved.

**Default:** After a successful transcription, the recording is **moved** into
the job folder. It then sits next to the transcript and is no longer in its
original location. This keeps together what belongs together.

**Copy:** The original stays where it was, and a copy goes into the job folder.

**Audio:** For videos, an audio track is extracted after transcription and the
video is **deleted**. This is the only deleting action in Textspur. It only
kicks in once the audio track has verifiably been written, you choose it per
file, and before the run starts, a confirmation dialog lists the affected files
by name. After every run, the setting goes back to the safe default.

### Recordings in several languages

With a fixed language, Whisper transcribes **everything** in that language.
Passages in another language are silently translated, left out, or replaced with
nonsense — often with words from the vocabulary repeated over and over. For such
recordings, the **Language** column offers the **Mixed** setting, in two
variants:

**Check several fixed languages** (for example `de` and `en`): Textspur
transcribes the recording once per language and then, for each section, keeps
the version whose words best match what was actually said, acoustically.
Translated text matches the audio poorly and loses out. This is the more
reliable variant, but each language costs a full run.

**Check `auto`:** A single run; the language is detected separately for each
speech section (a few seconds up to 15 seconds). This is faster, but if the
language changes in the middle of a section, one language applies to the whole
section, and short interjections can get lost.

In the finished transcript, each segment records which language it was
recognized in. Your selection stays in place after the run. **Use as default
for new files** in the selection window makes it the default; you can change the
same default in Settings.

---

## 5. The tabs in detail

### Source & Output

The table at the top, a preview with a built-in player in the middle, and the
live log at the bottom. You can hide the log; Textspur remembers that setting.
When something goes wrong, the log is the first place to look, because it also
shows which settings the run was started with.

You can change the order of the rows with the arrow buttons. When merging, the
order determines the sequence in which the recordings are joined.

### Transcript

The finished text, organized by speaker, with search. Double-click a line to
jump to that point in the player.

**📂 Open transcript** reopens finished transcripts, one or many at once. You
select a **folder**, not a file: either one or more job folders (several with
Ctrl-click or ⌘-click) or the folder that contains the job folders. Afterwards,
everything looks as it does after a batch run: one green row per recording in
the table, and in the Speakers tab a switcher between the transcripts. Folders
without a transcript are listed in the log.

### Speakers

This is where the detected voices get their names. Details in section 8.

### Slides

The screen content captured from the video, as a grid of thumbnails to check
off. Details in section 10.

### Vocabulary

Technical terms and abbreviations that Textspur should know in the next run.
Details in section 9.

### Trim file

Shortens a recording at the beginning and end, for example when someone forgot
to stop the recording, or splits it into two files. You can choose from the
files in the table; with **Add file…** you can also trim another recording. The
waveform only loads when you open the tab, because that takes a while for long
recordings.

Textspur suggests a start and end based on the audio level: speech is anything
that is audible for several seconds within a minute. A single system sound in an
otherwise silent half hour therefore doesn't push the end back. You can drag the
two yellow markers in the waveform or type in a time. The mouse wheel zooms,
Shift+drag pans the view, and a double-click shows everything again.
**▶ Listen** plays the seconds right after the start or right before the end.

- **✂ Trim** cuts out what lies between the markers, which is what you keep.
- **Split at playhead** turns the recording into two files, "… (part 1)" and
  "… (part 2)". First click in the waveform where you want to split. Textspur
  deliberately doesn't cut anything out of the middle of a file: to do that,
  split it and trim the parts one by one.

Cutting is **lossless**, without re-encoding, so it only takes seconds even for
large files. Because of that, a video starts at the last keyframe before the
marker, which may be a few seconds earlier. The confirmation dialog before the
cut is applied shows the actual start. Lossless audio formats (FLAC, WAV) are
cut to the exact sample.

**Keep audio only** (videos only) turns the result into an audio file (M4A)
instead of a video. This also works without trimming. A 41-minute screen
recording of 151 MB came out at just under 20 MB this way.

**Replace original** decides what happens to the source file:

- **Off** (default): The result is created as a copy, "… (trimmed)", next to the
  original. The original and its transcripts stay unchanged.
- **On**: The result overwrites the original, but only after Textspur has
  checked it. The file's transcripts are adjusted to match: times, words,
  translations and slides are shifted by the amount removed from the start, and
  anything outside the kept range is dropped. With **Keep audio only**, the video
  is deleted afterwards and the transcripts point to the audio file. **The
  removed part is gone for good.**

The default for "Replace original" is set in Settings. If the file belongs to a
merged transcript made from several recordings, Textspur refuses to replace it.
A transcribed file can only be split as a copy.

---

## 6. Settings

Open them with **⚙ Settings** in the top right corner. Everything here is
global, meaning it applies to all recordings. Anything that can differ from one
recording to the next is in the table.

**Language** — German, English, Spanish or Polish for the interface and the
exported documents. **Automatic (system language)** uses the operating system's
language if Textspur supports it, and English otherwise. The new language takes
effect the next time you start Textspur. The log (live log, `session.log`) is in
German when the interface is German and in English otherwise, so you can pass it
on for troubleshooting. This guide is available in the same four languages; the
**❓ Help** button opens the version in your interface language.

**Output** — the output folder, where the job folders are created.

**Model quality** — from `tiny` to `large-v3`. `large-v3` is much more accurate
and much slower. For serious work it's the right choice; the small models are
fine for trying things out.

**Source language** — the default for new rows in the table; you can change it
per recording in the "Language" column. A fixed language is faster and more
reliable than `auto`. With `auto`, Whisper detects the language once from the
first 30 seconds, which takes time and goes wrong for recordings that start in a
different language. For recordings in several languages, there's **Mixed**
(section 4, "Recordings in several languages").

**Batch size** — how many audio chunks are processed at the same time. On the
CPU, a higher value barely improves speed but costs memory. Measured on two
minutes of audio with `large-v3`:

| Batch size | Peak memory | Duration |
|---|---|---|
| 8 (default) | 4837 MB | 115 s |
| 4 | 4357 MB | 119 s |
| 1 | 3562 MB | 123 s |

On a machine with little memory, it's worth going lower. If a run aborts with an
out-of-memory message, Textspur automatically retries the file once with batch
size 1 anyway.

**Recognize on the GPU (mlx-whisper)** — only visible on Macs with Apple silicon,
where it's on by default. Speech recognition, the search for speech sections and
speaker diarization then run on the GPU instead of the CPU, with practically the
same result. Turning it off only makes sense for comparison.

**Pass vocabulary to speech recognition** — off by default, see section 9.

**Formats** — which files are written: subtitles as SRT and the document as HTML
can be turned off; JSON and TXT are always created.

**Diarization** — speaker diarization on or off, plus the Hugging Face token.

**Translation** — see section 11.

**Samples per speaker** — how many samples the Speakers tab offers for each
voice.

**Known people** — the remembered voices and faces (section 8). You can expand
each person: faces appear with a thumbnail, source and date, voices with source
and speaking time. You can remove any individual sample, such as a face that was
saved under the wrong name, or the whole person. Above the list is the
checkbox **Name speakers automatically during transcription** (off by default).

**Trim file** — whether trimming replaces the original by default (section 5,
"Trim file"). Off by default, in which case a copy is created.

**External tools** — paths to Python, ffmpeg and Tesseract if they aren't on the
`PATH`. Next to them is the button Textspur uses to set up its own WhisperX
environment.

**Word alignment** is no longer a setting. It always runs, because in our
measurements it costs no time, doesn't change the recognized text, and is the
basis for word timestamps, clean sentence boundaries and the speaker
correction.

---

## 7. What you end up with

For each recording, a folder is created, named after the export name plus a
timestamp:

```
<output folder>\
  Teammeeting_20260904_105034\
    Teammeeting.normalized.json     <- the transcript, the authoritative file
    Teammeeting.txt                 <- running text by speaker
    Teammeeting.srt                 <- subtitles
    Teammeeting.html                <- readable document with slides
    screens\                        <- the captured screen content
    01-of-01_Aufnahme_20260904_105034\
      Aufnahme.mkv                  <- the source file
      Aufnahme.json                 <- the raw WhisperX output
```

**The JSON file is the original.** It contains everything: text, per-word
timestamps, speakers, slides, translations. All other files are derived from it
and can be regenerated at any time.

**The HTML document** comes with its own print styles. If you need a PDF, open it
in your browser and print to PDF. A dedicated PDF export would mean another
third-party library for a result every browser already delivers.

**The folder is self-contained and can be moved.** The references to the source
file are relative. Older transcripts with absolute paths also find their
recording again, as long as it's in the same folder.

### Re-export

The **⤴ Re-export** button in the toolbar, also available with Ctrl+S, writes
TXT, SRT and HTML again from the current state. If you've changed the export
name, the re-export also renames the files and the job folder. Afterwards, a
green note with the time, name and folder appears next to the button for a few
seconds. Re-export also works during a batch run, for every file that's already
finished.

---

## 8. Detecting and naming speakers

When diarization is on, Textspur separates the voices and initially calls them
`Speaker 1`, `Speaker 2` and so on. The Speakers tab is where you turn those into
names.

For each voice, Textspur offers a few samples. They're chosen to be useful: at
least two seconds of actual speech, half a second away from other voices, and at
least thirty seconds apart. Passages where two speakers share the time are only
used when there aren't enough clear ones.

**The fastest way:** listen to the first sample, type the name into the field,
move on to the next voice. The name is saved immediately; there's no Save
button.

### Detecting names automatically

The **👤 Detect names from video** button fills in names in fields that are
still empty. It uses three sources:

- **Name tags in the Teams video.** Teams shows the name in the bottom left
  corner of every tile, even when the camera is off. Whoever is speaking gets a
  purple frame, and that's how Textspur matches names to voices. In a one-on-one
  call, Teams doesn't frame anyone; then the voice helps out (see below). Name
  tags require Tesseract.
- **Remembered voices.** Once someone has been remembered, they're recognized by
  their voice in later recordings, even without any video.
- **Remembered faces.** They show who is in the picture. A face can't be matched
  to a speaker, but a hard-to-read name tag under a known face gets the right
  name this way. Very small faces, such as your own camera tile in the bottom
  right corner, are skipped: they're too small for reliable recognition.

If exactly one speaker without a name and exactly one name in the video are left
over at the end, they belong together ("by elimination"). That's the typical
one-on-one call: the voice recognizes you, and the name tag names the other
person.

A name you entered by hand is never overwritten.

If the video yields no match, the log says why: a name was never framed, it was
framed while nobody was speaking, or the best candidate fell just short of the
thresholds, with the measured values. On-screen text that Textspur mistook for a
name tag (menus, file dialogs, placeholders such as „Teilnehmer“, German Teams
for "Participant") is discarded. In webinars, where the presentation fills the
screen and the speaker is rarely framed, fewer framed frames are enough, as long
as they almost always coincide with the same voice.

### Remembering people

**🎙 Remember people** saves the voices of all named speakers and, where a name
tag confirms it, their faces. First, a dialog shows line by line what will be
saved under which name; new people are marked. If a name is wrong, cancel and
correct the field. If you remember the same transcript a second time, the
earlier samples from it are replaced.

This is biometric data. It stays exclusively on this computer, and you can
review it and delete it item by item in Settings under **Known people**. Please
only do this with the consent of the people concerned.

**Automatically during transcription:** With the checkbox **Name speakers
automatically during transcription** (Settings, Known people), Textspur looks
for name tags and faces while WhisperX is still running, and matches the voices
after speaker diarization. The finished transcript then already carries the
names. Nothing is remembered in the process; that's left to the button.

### When an assignment is wrong

Double-click a sample card to open the boundary editor. There you can drag the
start and end of a segment; hold down Ctrl to snap the marker to tenths of a
second.

Textspur already corrects the speaker assignment itself when loading. WhisperX
assigns the speaker label by time overlap, so a single badly measured word can
tip an entire segment over to the wrong voice. Textspur instead takes the label
from the majority of the words. On a real transcript with 287 segments, this
fixed eleven assignments.

### Several transcripts at once

In a batch, each result appears in the switcher at the top of the Speakers tab
as soon as the file is finished, not only at the end of the run. So you can
start naming the first speakers while the next recordings are still being
transcribed. Next to the switcher is the export name field. That's the only
place where you can change the name of a transcript that has already been
created. The same switcher appears when you open several finished transcripts
with **📂 Open transcript** (section 5).

**👥 Recognize voices in all transcripts** appears as soon as more than one
transcript is open. The button matches unnamed speakers in all transcripts
against the remembered voices and fills in the names it recognizes. JSON, TXT,
SRT and HTML are updated in place, without renaming and without touching the
source file. The video isn't analyzed in this step. Each transcript takes about
15 seconds, and you can cancel the run. At the end, Textspur lists where speakers
are still unnamed. Very short voices under 1 % of the speaking time don't count
as unnamed; those are fragments left over from speaker diarization.

---

## 9. Improving recognition: the vocabulary

Technical terms, abbreviations, names and English jargon are the typical
stumbling blocks. The vocabulary on the **Vocabulary** tab makes sure they're
spelled correctly in the transcript.

The approach works backwards, and that's intentional. Maintaining a list in
advance isn't feasible, because you don't know beforehand where the model will
fail. When you proofread, on the other hand, you spot it right away.

**The steps:**

1. Open the transcript in Textspur.
2. Open the matching TXT file in a text editor, proofread it, and save it.
3. On the Vocabulary tab, click **📄 Compare corrected text file…** and select
   the file.

Textspur compares the file with the open transcript, collects the useful words
into the list, and offers to apply the corrected sentences to the transcript.

**Everyday words are filtered out.** If someone said „aber" ("but") and the
model heard „oder" ("or"), that's a hearing error, not a vocabulary term. Such
corrections don't go into the list; they appear on the right in the overview of
rejected suggestions, each with a reason. Conversely, abbreviations, words with
capital letters in the middle, and anything containing digits always get
through.

**Known misrecognitions are replaced after every run.** If a term has the wrong
spelling in the "Recognized as" column, Textspur replaces it throughout the
transcript after the run, before the files are written. Only whole words are
replaced, regardless of upper and lower case; the live log lists every
replacement. If the wrong spelling is an everyday word or shorter than three
letters, Textspur doesn't replace it, because correct occurrences would be
overwritten too. That's noted in the log as well.

**Be careful with terms that sound alike.** If there are two real terms that
sound the same (two company names, for example), a rule replaces every
occurrence the same way and is wrong wherever the other one was meant. It's
better to listen to such passages in the Speakers tab and correct them by hand.

You can uncheck any entry; it then stays saved but isn't applied. Or you can
delete it.

**By default, the terms are not passed to speech recognition.** Whisper used to
receive the list as a prompt. That turned out to do harm: Whisper treats the
prompt as text that has already been spoken. On a three-hour meeting, the run
with the list swallowed about 40 passages and, in four places, wrote nothing but
terms from the list in a loop, while the run
without the list had the real text there. Under **⚙ Settings → Pass vocabulary
to speech recognition**, you can turn the old behavior back on. In that case,
space in the model is limited, and the terms with the most hits go first.
Textspur counts after each run which terms actually occurred.

---

## 10. Screen content from videos

In recorded video conferences, whatever was shown on screen gets lost in the
text. The **Slides** column in the file list brings it back: Textspur finds the
passages where something is being presented and takes screenshots of them.

The detection looks for **stillness**, not for scene changes. A slide stands
still; a person never does. Within a presentation phase, spikes in the image
then mark the slide changes.

**Detection is designed for completeness and accepts false positives.** Blank
screens, camera views and background images are normal. You make the selection:
on the **Slides** tab, all finds are laid out as thumbnails to check off.
Double-click one to open that point in the video in a separate window. Only
checked images end up in the HTML document.

If Tesseract is installed, Textspur also reads the text in the images. That
helps with sorting: real slides produce coherent sentences, false positives only
gibberish, and a text preview appears in the thumbnail.

Capturing runs in parallel with transcription, so it adds hardly any time. The
**🔍 Capture screen content now** button adds it to a transcript that's already
finished, without repeating speech recognition.

---

## 11. Translation

Textspur can have the finished transcript translated. This is the only step in
which data leaves your computer, and it's off by default.

You need an OpenAI-compatible endpoint for chat completions, a model name and an
API key. This can be an online service or a server you run locally. You can
select several target languages at once; each language gets its own set of
output files.

---

## 12. Where Textspur stores its data

Everything is under `%LocalAppData%\Textspur`, on the Mac under
`~/Library/Application Support/Textspur` (in Finder: ⌘ + ⇧ + G and enter the
path):

| Path | Contents |
|---|---|
| `settings.json` | the settings |
| `vocabulary.json` | the vocabulary |
| `people.json`, `people-faces\` | remembered voices and faces with thumbnails (biometric, local only) |
| `session.log` | the log of the current session, started fresh on every launch |
| `crash.log` | in case Textspur ever crashes |
| `runtime\` | the WhisperX environment Textspur set up and the models, on the Mac also ffmpeg |
| `tessdata\` | your own language files for Tesseract |

The `runtime` folder gets large, usually several gigabytes. That's where the
speech models live. You can safely delete it; Textspur downloads whatever it
needs again on the next run.

The transcripts themselves are **not** stored here, but in the output folder you
set.

---

## 13. Troubleshooting

**The first place to look is the live log** at the bottom of the Source &
Output tab. Before each file, it shows a line with the settings used. The same
lines are in `%LocalAppData%\Textspur\session.log`, but only for the current
session; restarting Textspur overwrites the file.

### Common problems

**"ffmpeg was not found"** — ffmpeg is missing or not on the `PATH`. On Windows,
run `winget install Gyan.FFmpeg`; on the Mac, click **Set up WhisperX
environment** in Settings (this downloads ffmpeg too); or enter the full path in
Settings. Textspur deliberately stops right away instead of failing only after a
model download that takes several minutes.

**"No working WhisperX environment"** — use the setup button in Settings, or
enter the path to a suitable Python installation.

**"Error 448, untrusted mount point"** — Windows denies the running program
access to its own Python environment. This used to happen when Textspur was
launched directly at the end of the installation; Textspur now briefly restarts
itself in that case, and the error no longer occurs. If the message still
appears: the environment is fine and won't be touched. Close Textspur and start
it again from the Start menu or the desktop shortcut.

**The file has no audio track** — Textspur checks this beforehand and refuses
the file. Without this check, WhisperX would run through and produce an empty
transcript.

**The transcript ends with „Untertitelung des ZDF, 2020“** (German for
"Subtitles by ZDF, 2020") — a typical Whisper invention in silence or on system
sounds. Textspur removes segments that consist only of such known phrases
(„Untertitel im Auftrag des ZDF“, „Vielen Dank fürs Zuschauen“ — "Thanks for
watching" — and similar ones) right after the run. A segment in which the phrase
is only part of the sentence is kept. If a lot of silence is left at the end
afterwards, the **Trim file** tab helps.

**A run aborts with an out-of-memory message** — Textspur automatically retries
the file once with batch size 1. If it happens often, set the batch size to 4 or
1 permanently.

**All speakers have the same name** — diarization was off, or the Hugging Face
token has no access to the pyannote model. The terms on the model page must be
accepted.

**The videos can't be found in the Speakers tab** — this happens when the source
file was moved somewhere else by hand after the run. As long as it's still in
the job folder, Textspur finds it even after the whole folder has been moved.

**No text on the slides** — Tesseract is missing. Without Tesseract, the images
are still created, just without recognized text. For German, you also need
`deu.traineddata`; the Windows installer only includes English. You can put the
file in `%LocalAppData%\Textspur\tessdata\` without administrator rights.

### Reporting bugs

As an [issue](https://github.com/Montinew/textspur/issues), please with the
Textspur version from the About window, the Windows or macOS version, and the
relevant part of the log. The log contains no Hugging Face token, so it's safe
to share.

---

Textspur is freeware by [David Bachmann](https://david-bachmann.de).
