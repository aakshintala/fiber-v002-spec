# Design on paper: a weekly podcast and video from notes

Status: a paper exercise for fiber #5738, "What an app is", and the requirement list for the model-kinds chapter (fiber #5749). Nothing here is built. Most of what this app makes is not text: audio, images and video. Every place it needs something the platform does not give is in "Gaps" at the end, with the chapter it lands in.

## 1. Who it serves

- P, who publishes a weekly 20-minute podcast and a 60-second video cut of it, about local food. P records voice notes and takes photos during the week, and writes a few lines of notes.
- G, a guest on some episodes, who records their part remotely.
- Listeners, who never touch the app. They get the published episode.

## 2. What it does, by example

- During the week P sends eleven voice notes (34 minutes in all), 60 photos and a page of notes. Each voice note is transcribed when it arrives. A small fast model tags each one: usable for the episode, a reminder, or noise.
- On Thursday the producer role drafts an outline and a script from the tagged notes. P reads it on the phone and changes the order of two segments.
- P records the script in one take (25 minutes of audio). The editor role cuts it: it removes long pauses and false starts, levels the volume, and adds the intro music. G's remote recording is matched to P's levels.
- The editor posts a draft cut: a 21-minute audio file, a transcript with timings, and a list of what it cut. P listens to 2 minutes and says "put back the bit about the bakery at 7:40." The editor makes a second cut from the original recording, not from the first cut.
- The video role makes the 60-second cut: picks the best 60 seconds of audio, lays the photos over it with captions from the transcript, and generates two short clips where there are no photos. Generated clips are marked as generated.
- The artist role makes the cover image: three options from an image model. P picks one.
- Before publishing, a check runs: the episode is between 15 and 25 minutes, loudness is within the podcast host's range, captions match the audio, and no generated image shows a real person's face.
- P approves. The publisher uploads the audio to the podcast host and the video to two video sites, with the shownotes.
- Costs: transcription 34 + 25 minutes, one script, two audio cuts, a video cut, three cover images and two generated clips. The episode costs around 6. P set a cap of 10 per episode. A third round of video generation would go over it, and asks P first.

## 3. The app in four parts

### 3.1 Kinds of work

| Kind | States | Done when |
|---|---|---|
| Episode | collecting, scripted, recorded, cut, reviewed, published | It is published, or P drops it |
| Clip (the video cut) | drafted, reviewed, published | It is published |
| Asset (a voice note, a photo, a recording, a generated image) | received, tagged, used or unused | Never: it is kept, then deleted after a set time unless used |

### 3.2 Connectors

| Connector | Brings in | Does |
|---|---|---|
| Phone (voice notes, photos) | Audio and images | Nothing outbound |
| Remote recording | A guest's audio track | Sends the guest a recording link |
| Podcast host | Download counts | Uploads an episode, behind approval |
| Video sites | Views | Uploads a clip, behind approval |
| Music library | Licensed music tracks | Nothing outbound |

### 3.3 Models it uses

| Model kind | Used for | In | Out |
|---|---|---|---|
| Speech to text | Transcribing voice notes and recordings, with timings | Audio | Text with timestamps |
| Small fast decision model | Tagging each asset; is this pause cuttable | Text, short audio features | A label |
| Chat model | Outline, script, shownotes, the cut list | Text | Text |
| Text to speech | A guest's missing line, read in the guest's voice only with their consent; the intro | Text | Audio |
| Audio processing (not a model: tools) | Levelling, cutting, mixing | Audio | Audio |
| Image model | Cover options; touch-up | Text, images | Images |
| Video model | Short generated clips | Text, images | Video |
| Vision model | Picking photos; checking for real faces in generated images | Images | Text, labels |

### 3.4 Roles

| Role | Standing duty | May decide alone | Asks P |
|---|---|---|---|
| Producer | Collects and tags assets, drafts the outline and script | Tags; drafts | Script approval |
| Editor | Cuts audio, levels, mixes | Removing pauses and false starts | Cutting content |
| Video maker | The 60-second cut | Drafts | Publishing |
| Artist | Cover images | Drafts | The pick |
| Publisher | Uploads and shownotes | Nothing | Every upload |

### 3.5 Permission rules

| Action | Who approves | Rule |
|---|---|---|
| Publish anywhere | P | Always |
| Use a guest's voice in text to speech | The guest | A recorded consent, per episode |
| Spend above the per-episode cap | P | The cap is P's setting |
| Generate an image of a real person | Nobody | Refused |
| Keep unused assets | Automatic | Deleted after 60 days unless P keeps them |

## 4. Screens

| Screen | For | Shows |
|---|---|---|
| This week | P | Assets collected, tags, the outline |
| Script | P | The script, editable, with the notes it came from |
| Listen | P | The draft cut with a waveform, the transcript in step with it, the cut list. A comment at a time stamp |
| Clip | P | The 60-second video, playable, with captions |
| Covers | P | The options, side by side |
| Costs | P | This episode's spend by model, against the cap |

## Gaps

1. Large files as first-class content: a 25-minute recording, 60 photos, a video. Where they live, how a run reads them, and how a post refers to them without putting them in the log. (model-kinds, coordination)
2. A catalog that names a model's kind (speech to text, text to speech, image, video, vision, decision) and what it takes and returns, so a role can be given "a speech to text model" and not a model name. (model-kinds)
3. Calling a non-chat model from a run or a tool, with progress for slow jobs (a video takes minutes) and a result that is a file. (model-kinds, run)
4. Cost per piece of work across model kinds, each billed differently (per minute of audio, per image, per second of video, per token), against a cap the person sets. (run, scale)
5. Versions of an output: a second cut made from the original, not from the first cut, and each cut kept so P can compare. (coordination)
6. Review on a non-text output: a comment at a time stamp of an audio file, or on a frame of a video. (reach, coordination)
7. Screens that play media: a player, a waveform, a transcript in step with the audio. Per-app screens again. (reach)
8. Consent recorded per use for voice cloning, and a refusal rule for generating real people's faces, checked by a vision model before publishing. (app, model-kinds)
9. Provenance: every generated image or clip marked as generated, through to what is published. (app, model-kinds)
10. Retention: assets deleted after a set time unless used or kept. (coordination)
11. Checks that are not about text: duration, loudness, captions matching audio. A check on a piece of work that runs tools, not a model. (coordination)
12. Long jobs that outlive a turn: a video model call that takes minutes, which the run waits on without holding a model session open. (run)
