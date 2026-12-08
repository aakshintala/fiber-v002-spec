# Design on paper: a generative show for one family, and for millions

Status: an ambition check for fiber #5738, "What an app is". It is not a v0.0.2 target. Nothing here is built. It tests the decisions in `chapters/app.md` (decisions 1 to 8 and the pressure-test amendments 1 to 9) against continuous media made on demand, then against the same app hosted for millions of households. Section 8 says, decision by decision, where each one holds, bends or breaks.

## 1. Who it serves

- A and B, two adults, who sometimes watch a show they steer together after the child is asleep.
- C, aged 7, whose bedtime series continues each night. C can ask for things ("can the dog find a cave?") but approves nothing.
- D, a friend in another household, who gets an episode A shares.
- Later: the same app run by a company for millions of households (section 7).

## 2. What it does, by example

- At 18:30 the writer role drafts tonight's episode of C's bedtime series, "Pip and the lighthouse". It reads the series bible (characters, places, what happened in the last 40 episodes) and what C asked for at breakfast: "the dog finds a cave". It is a 6-minute episode.
- The storyboard role breaks the script into 14 shots. The art role generates key frames for each shot from an image model, in the series' style, keeping Pip and the dog the same from night to night.
- The animation role turns the key frames into short clips with a video model: 14 clips of 4 to 8 seconds. The voice role reads the lines with two voices from a speech model. The music role makes a calm 6-minute score.
- The editor role assembles the cut. A check runs before C can see it: rated for age 7, no frightening imagery above the series' limit, no real person's face or voice, nothing from a named film or character.
- At 19:20 the episode is ready. A sees a card: "Tonight's episode is ready, 6 minutes, cost 1.40". A watches the first 30 seconds and approves it. At 19:45 C watches it on the tablet.
- At 21:30 A and B start their own show, a mystery they steer. B says "make it scarier" and "bring back the woman from episode 3". The next scene takes about 40 seconds to arrive. While they wait, they see a storyboard of it.
- On Saturday A shares the episode where Pip meets the whale with D, whose child likes whales. D's deployment receives a read-only link to the finished file, under A's sharing rules.
- The adults' show runs at 8 per evening. The cap is 10. A fourth "redo that scene" would pass the cap, so it asks A first.

### A player-made game

The same roles can write a game that three children play together. As they play, agents write the next level, a quest, and what each character says, from what the players did. A game engine draws every frame and runs the physics. The agents never touch a frame: they write data the engine loads (a level layout, a quest script, lines of dialogue), a few seconds to a few minutes ahead of the players. A character answering a player in real time is not a run. It is a model call the engine makes, inside limits the agents wrote down: its personality, what it knows, and words it must not say.

## 3. The app in six parts

### 3.1 Kinds of work

| Kind | States | Done when |
|---|---|---|
| Series | running, paused, ended | A person ends it |
| Episode | requested, written, storyboarded, generated, cut, checked, approved, watched | Watched, or dropped |
| Scene (steered shows) | requested, generated, shown | Shown, or replaced |
| Series bible | a record with no states | Never: it grows with each episode |
| Share | offered, accepted, revoked | Revoked or expired |

### 3.2 Connectors

- Model services for each kind: image, video, speech, music, text, and a small fast model (section 3.4).
- A media store for large files: key frames, clips, voice tracks, the final cut.
- A player: the tablet, the TV, a phone. Ready episodes are streamed from the media store.
- For the game: a game engine that loads level and quest data, and makes its own real-time model calls under limits the agents set.

### 3.3 Roles

| Role | Does | Model kinds |
|---|---|---|
| Showrunner | Holds the series bible, takes requests, plans the episode | Text |
| Writer | Writes the script | Text |
| Storyboard | Breaks the script into shots | Text, image |
| Art | Key frames, consistent characters | Image |
| Animation | Clips from key frames | Video |
| Voice | Reads the lines | Speech |
| Music | The score | Music |
| Editor | Assembles the cut | Video editing (a tool, not a model) |
| Checker | Age rating, likeness and copyright checks | Small fast model, vision model |

### 3.4 Models it uses

A small fast model sorts requests ("can the dog find a cave" goes to tomorrow's episode; "make it scarier" goes to the scene being generated) and does the first checks on each key frame. Larger models write and generate. Video is the cost: about 80% of each episode's cost.

### 3.5 Rules

- Audience. When C is in the audience, the child rules apply: the episode is rated for C's age and below the series' fear limit, and C approves nothing and spends nothing. The platform strips payment and sharing tools by audience (decision 8).
- Content, marked as law: no real person's likeness or voice without that person's recorded consent; nothing from a named film, show or character; generated media is marked as generated.
- Content, the app's: the series' fear limit, no brand names in a children's series.
- Spend: a cap per episode and per evening; a "redo" that passes the cap asks an adult.
- Shares: only an adult can share, only finished episodes, read-only, and nothing from the series bible (it holds C's name and requests).

### 3.6 Settings

C's age, and the age rating it implies (person scope). The series' fear limit (series scope). The caps per episode and per evening (deployment scope). Bedtime, which sets when tonight's episode must be ready (person scope).

## 4. Screens

- The player, with the series' episodes in order and "tonight's episode" at the top.
- Steering, while a steered show plays: say or type a request, and see the storyboard of the next scene while it generates.
- The series bible: characters, places, what happened. Adults can edit it; C can see a picture version.
- Cost, per episode and per evening, against the caps.
- For the game: the engine's own screen. The app only adds a parent's view of what the agents wrote.

## 5. A day

| Time | What happens |
|---|---|
| 07:40 | C says "the dog finds a cave" to the tablet. The small fast model files it as a request for tonight's episode. |
| 18:30 | The showrunner starts tonight's episode. Writer, storyboard and art run in sequence. |
| 18:50 | Animation, voice and music run in parallel: 14 video jobs, each taking 1 to 3 minutes. The runs wait without holding a model session open. |
| 19:15 | The editor assembles the cut. The checker runs. One key frame shows a lighthouse logo from a real company, so art makes it again. |
| 19:20 | A card for A: ready, 6 minutes, 1.40. A approves it after 30 seconds of watching. |
| 19:45 | C watches. |
| 21:30 | A and B steer their mystery. Each scene takes about 40 seconds. Eight scenes, 8.00. |
| 22:40 | B asks for one more redo. It would pass the cap, so it asks A, who says no. |

## 6. Where the line falls: authors on the platform, rendering elsewhere

The platform hosts the authors: the roles that write, generate shots, voice, score and revise. A run is a writer's room, measured in minutes. Rendering is something else: drawing 60 frames a second, streaming video, a game character answering in 300 milliseconds. Those run in an engine or a model service that the authors' output feeds. Fiber is not the renderer.

The line survives the bedtime series easily: everything is made ahead and stored. It survives the steered show, with a cost. Steering is a run with a 40-second turn, which the runtime can do if a run can keep a short-lived session warm between scenes and stream the storyboard as it goes. That is latency the run chapter has not been asked for. It also survives the game, if the real-time model calls inside the engine are not runs. Those calls still need limits, and the agents write those limits as data, but no permission check runs per call. A rule enforced by the engine, not by the runtime, is new: decision 1 says every act passes a run's check, and this is an act outside any run. It is the one place the line bends a decision (section 8, decision 1).

## 7. Hosted for millions of households

The same app, run by a company for millions of households, each one a deployment.

- Multi-tenant hosting. Millions of small deployments on shared machines. Each one has its own data, audiences and keys (amendment 3). The per-deployment connector process (amendment 1) does not scale to millions of households with video connectors; connectors serving many tenants need isolation per call instead of per process.
- Cost. Video dominates. 1.40 per bedtime episode is 500 a year per child. The company needs per-household caps it sets as a floor, under which each household sets its own. That is a rule from the host, a layer above the deployment, which decision 3 does not have.
- Abuse. Someone uses the steered show to generate a real person's likeness, or content that is illegal everywhere. The law-marked content rules hold even when a household turns approvals off (amendment 5). But a household cannot be trusted to keep its own law marks: the host needs rules no deployment owner can remove.
- Moderation. Reports from viewers, review of what generated a reported episode, and removal across every share of it. That needs the host to see a deployment's media, which data policy (decision 7, amendment 7) must allow for this one purpose and record.
- Scale of media. Billions of clips. Most are watched once. Retention defaults to delete-by, with keep-at-least only for what moderation needs.

## 8. The decisions, tested

| Decision | Holds, bends or breaks | Why |
|---|---|---|
| 1. Declarations plus hosted code | Bends | Holds for the authors. The game's real-time model calls are acts outside any run, limited by rules the engine enforces. Either they become a named exception ("an engine acting under limits a run wrote"), or the guarantee is restated as "every act a run takes". |
| 2. Settings | Holds | Age, fear limit, caps and bedtime fit the three scopes, plus a series scope, which is an audience-like scope the decision does not name. |
| 3. Deployment is one owner, policy and key set | Breaks at consumer scale | For one family it holds, and sharing with D's deployment works as a read-only share. Hosted for millions, a layer above the deployment (the host) sets floors (caps, law rules no owner can remove, moderation access). Decision 3 has no such layer; nested deployments (amendment 3) are inside one organisation, not a host over unrelated owners. |
| 4. An app only adds | Holds | Nothing here replaces the platform. Upgrading a series' style is a diff with no new acts. |
| 5. Rules, both ways | Holds, with law marks | Law-marked likeness and copyright rules survive approvals being off. At consumer scale they need a host that can set them, not only the deployment owner. |
| 6. Three layers | Holds | The renderer sits outside all three, reached through a connector. |
| 7. Data, the phone model | Bends | Large media fits as a source with policy. Billions of watch-once files push retention to delete-by. Moderation needs the host to read a household's media for one purpose, which the policy must allow and record. |
| 8. Run profile, filled at start | Holds, with a latency gap | The child rules work by stripping tools by audience. The steered show needs a run that keeps a warm session between scenes and streams partial output; the start record does not say how fast a turn must be. |
| Amendment 1: connectors, one per deployment | Breaks at consumer scale | A process per deployment per connector does not scale to millions. Isolation has to be per call for shared connectors. |
| Amendment 7: retention, erasure | Holds | C's requests and name live in the series bible; erasure removes them and leaves a marker. Shares carry no bible. |
| Amendment 9: channels | Holds | C's spoken requests go through the platform's sorting model. |

## Gaps

1. A host layer above the deployment, for a hosted service: floors on caps, law rules no deployment owner can remove, and moderation access for one recorded purpose. (scale, people, app)
2. Acts outside any run: an engine's real-time model calls under limits a run wrote. Either a named exception to decision 1, or a restated guarantee. (app, run)
3. Interactive turns: a run that keeps a warm session between scenes and streams partial output (a storyboard) within about 40 seconds. (run, model-kinds)
4. Connector isolation per call, not per process, when one connector serves millions of deployments. (machines, scale)
5. Character consistency across episodes as data: the series bible holds reference images and voice settings that each generation reads. (model-kinds)
6. Cost per minute of video as the main cost, with caps per episode and per evening, and a host's floor under the household's own. (run, scale)
7. Long parallel media jobs (14 video clips, 1 to 3 minutes each) that a run waits on without holding a session, and an assembly step that takes their files. (model-kinds, run)
8. Likeness and voice consent as a recorded fact the content check reads, not a judgement. (people, model-kinds)
9. Moderation across shares: a reported episode removed from every deployment it was shared into. (coordination, protocol)
10. A series scope for settings, besides deployment, audience and person. (app)
11. Watch-once media at scale: delete-by retention by default, with keep-at-least only for moderation. (app, scale)
