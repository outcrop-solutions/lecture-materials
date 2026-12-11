> Jokeioke’s product brief. In Jokeioke’s repository it is `docs/build-plan.md`, the name the other documents use for it, copied exactly as it was on 10 December 2026. Source: Jokeioke’s `docs/build-plan.md`.

# What are we building first, and how?

This is the plan for the first version of Jokeioke: a set of tools for headlining comics to
catch ideas, turn them into bits, and put bits into sets. It records what is in the first
version and what waits, the tools we chose and why, how data is stored and kept in sync, what
we test before building, and the order we build in. The designs live in Penpot (the "Logo"
file in the jokeioke project); a 15-page walkthrough of them is in
`Jokeioke - a first look.pdf`.

## 1. Scope

### The problem

Ideas arrive anywhere — at a club while someone else is on stage, around a fire, in the car —
and today they go into a notebook or a text message to yourself. Turning those scraps into a
5–10 minute bit, and bits into a set, happens in your head and on paper. The first version
replaces the notebook, the texts to yourself, and the handwritten card in your pocket.

### In the first version

- **Sticky notes.** A pad that is always on screen: type, record a voice memo, snap a photo
  of a notebook page, or add a short video. Anything shared into the app from another app
  (text, a link, a photo, a recording, a video) becomes a note too. Notes land on a wall, keep the order you put them in, can be coloured
  with your own colour key, and can be stacked (dropped on each other — still separate notes,
  kept together). Notes can be dropped onto a bit.
- **Bits.** An index card holding an outline of the jokes: sections that fold away, loose
  lines (talking points you riff around) and exact lines (punchlines said word for word), bold,
  italic, underline, lists, and delivery notes ("these words as Donald Trump").
- **Versions.** The app quietly keeps a copy of a bit each day it changes, so a rewrite never
  loses the version that worked. Comparing versions side by side comes later.
- **Sets.** A board of cards in order with the running time added up; drag to reorder; clip
  one-liners together (an intro of three openers moves as one).
- **The pocket card.** The set in order with a few cue words, printable as a 5 × 3 card or
  kept on the phone.
- **Your own devices, kept in sync.** Each person signs in with Google. Phone and desktop
  show the same notes, bits and sets.
- **Works offline.** Anything you do with no signal is kept on the device and sent when the
  connection comes back. Losing an idea is the one thing the app must never do.
- **Export.** Download all your material as plain documents. "Your material stays yours" has
  to be true in practice, not just a promise.
- **The capture widget** (a separate small Android app, section 5): a sticky pad on the phone's
  home screen. Tap to talk or tap to type; the note shows up in Jokeioke.
- **Two walls:** warm black (the dark-mode default) and whiteboard (the light-mode default).
- **A public site, and a pilot others can ask to join** (issue 96, added after the first plan).
  `jokeioke`'s root is a public site saying what Jokeioke is, with a privacy page in plain
  words; the app itself lives under `/app`. Signing in was first limited to the people JP added
  as test users in Google's console; since issues 103 and 111, Jokeioke keeps its own list of who
  may sign in. Anyone else leaves their email on the site's form, and JP lets people in from
  those requests in Settings (`docs/site.md`). There is still no sharing.

### Not in the first version

Sharing and the writing group, the group calendar and Google Meet, AI tagging and word help,
recording sets and the laugh chart, turning recordings or notebook photos into text inside
the web app, merging stacked notes into one, comparing versions, and the extra walls (green
room, chalkboard). The designs for all of these exist; they wait until the core is solid,
because every one of them builds on notes, bits and sets. The next phase, the writing group
and sharing, is planned in `docs/writing-group.md`. Three things after that are designed, not
built: boards of notes on every bit and set (`docs/boards.md`), projects, which hold everything
for one piece of work such as a special (`docs/projects.md`), and plain documents that hang off
a bit or a set (`docs/documents.md`).

### How we will know it works

For two weeks of real gigs, JP, Rob and Brian stop texting themselves ideas and stop writing
the pocket card by hand. Each of them uses their own account; there is no sharing yet.

## 2. Tools, and why

| Piece | Choice | Why |
|---|---|---|
| App | **Next.js (React)**, built as an installable web app (a "PWA") | Most of the work is fiddly, touch-heavy interface that must work offline. React has mature, widely used parts for exactly that (below); the Rust/Leptos stack Azam Health uses would mean building them ourselves. JP also wants to brush up on React. |
| Outline editor | **TipTap** (built on ProseMirror) | Handles the outline, exact/loose lines and delivery notes as custom line types. ProseMirror is also what Azam Health's code editor uses. |
| Drag and drop | **dnd-kit** | Works with fingers as well as a mouse — notes on the wall, cards on the board. |
| On-device storage | **Dexie** (a friendly layer over the browser's built-in database) | The app reads and writes the device copy first, so it is instant and works offline. |
| Offline loading | **Serwist** | Lets the installed app open with no signal. |
| Hosting | **Vercel** | JP already pays $20 a month for Vercel Pro, so hosting adds nothing. |
| Database | **MongoDB Atlas, free tier** | 512 MB is plenty for three people's text. Atlas may switch off a free cluster that sits idle, so the pilot must keep it in use or we move to the smallest paid tier. |
| Voice memos, photos and videos | **Vercel Blob** | Kept out of the database. On Pro it draws from the monthly credit, then costs about $0.023 per GB — pennies for memos and photos. Video is far larger, so a length limit is to be settled when notes are built. |
| Sign-in | **Auth.js with Google** | Free; everyone in the pilot has a Google account. |
| Capture widget | **Kotlin, Android** | The same setup as BurfBot in the Azam Health monorepo. |

**Why an installable web app and not a native one.** On desktop and Android an installed web
app can do everything the first version needs: an icon, full screen, offline, "share to
Jokeioke" from other apps, a long-press "New note" shortcut, the mic and the camera — and no
app store, so no store fees or review waits. What it cannot do is a home-screen widget, which
is why the widget is its own small Android app. iPhone support is weaker for web apps
(no share target, no background sync, stored data can be cleared), which matters later.

**Keeping the door open to a native wrapper.** Everything that touches the device — local
storage, the mic, the camera, incoming shares — lives in one small layer of the code. If we
ever wrap the app with Capacitor for the app stores, only that layer changes.

## 3. How data is stored and kept in sync

### What gets stored

Each person's material is a handful of record types: **notes**, **bits**, **bit versions**,
**sets**, and their **colour key**. Every record has:

- an ID made on the device that created it, so a note typed offline already has its final ID;
- the owner;
- when it last changed, and which device changed it;
- a "deleted" mark instead of being removed outright, so a deletion made offline still
  reaches the other devices.

A bit's outline is stored as a structured document (TipTap's own format), not as plain text,
so exact lines, loose lines and delivery notes survive the round trip.

### How syncing works

There is no ready-made sync for MongoDB anymore — MongoDB retired its offline-sync service
(Atlas Device Sync) in 2025 — so we build a small one. It is a well-worn pattern:

1. The app always reads and writes the copy on the device. That is why it is fast and works
   offline.
2. Every change also goes into an outbox on the device.
3. When there is a connection, the app sends the outbox to one endpoint on the server, then
   asks "what changed since I last checked?" and applies the answer.
4. The server stores everything in Atlas and keeps track of what each device has seen.

**When two devices change the same thing while both are offline.** For sets, the later change
wins. For bits and notes, the server keeps both: the newer one becomes the current version and
the other is saved as a kept copy, so nothing written is ever thrown away. A bit's kept copy is
shown as a version marked "from your phone, while offline". A note's is kept out of sight for
now. (Notes were first planned as "the later change wins"; that was changed in issue 15,
because it threw away words the comic never saw go.) `docs/sync.md` describes the sync as
built.

### The "add a note" endpoint

One small, well-defined endpoint accepts a note — text, optional audio, photo or video, colour, where
it came from, when it was made — and an ID chosen by the sender, so a retry never creates a
duplicate. The capture widget uses it; it stores notes through the same code as the web app's
sync, so they reach every device the same way. (The web app itself keeps using the sync, which
does more than add; `docs/add-a-note.md` says why.)

## 4. What we test before building

These are the riskiest pieces; each gets a small, throwaway experiment first, so a surprise
costs a day, not a month.

1. **Offline sync.** Two browser windows and a phone, all offline, editing the same notes and
   the same bit; reconnect them; check nothing is lost and both versions of the bit are kept.
2. **"Share to Jokeioke" on Android.** Install the web app on JP's phone, share text and a
   photo to it from Messages, Chrome and the camera, and check they arrive as notes.
3. **Speech-to-text on the phone.** The widget uses Android's built-in speech recognition, which
   is free and on recent phones works without a connection. We check how it copes with a noisy
   room and comedy delivery (voices, mumbled punchlines). If it is not good enough, a paid
   service is the upgrade — speech-to-text only, never joke-writing.

## 5. The capture widget

A small Android app whose job is a home-screen widget that looks like a yellow sticky pad, with
two big targets:

- **Talk** — tap to record, tap to stop. The phone writes it out, and the note is sent with the
  text and the audio. The writing out is done by the speech recognition built into the phone,
  which works with no signal and never sends the voice anywhere. It was good enough in a noisy
  room, so no paid service is needed (`docs/speech-experiment.md`).
- **Type** — for when someone else is on stage. It opens one plain text box with the keyboard
  already up, dark and dim so it does not light up your face, with no sounds or vibration.
  Type, tap **Stick it**, done. Anything typed is kept as a draft if you are interrupted.

Notes from the widget arrive in **one colour the user picks** in settings (for example "From
the club"); any note can be recoloured in the app later.

With no signal, the widget keeps notes on the phone and sends them when the connection comes
back. It is linked to an account once, by typing a code shown in Jokeioke's settings. For the
pilot it is installed straight from a file; Google Play's internal testing (a one-time $25)
is an option if updates get tedious.

## 6. Build order

Each step ends with something JP can try on his phone.

1. **Groundwork.** Next.js project, Google sign-in, Atlas connection, deployed to Vercel from
   the `dev` branch (staging). `main` (production) comes online when there is something to share.
2. **Notes.** The pad, the wall, the colour key, your own order, stacking — offline first,
   synced through the outbox.
3. **The widget.** The "add a note" endpoint, then the Android app with Talk and Type.
4. **Bits.** The outline editor with exact and loose lines, sections, delivery notes; dropping
   notes onto a bit; daily versions.
5. **Sets and the pocket card.** The board, reordering, clipping one-liners, running time,
   the printable card and the phone version.
6. **Pilot.** Export, the rough edges, then two weeks of real use by JP, Rob and Brian.

## 7. Still to decide

- **The Atlas free tier going idle.** If it is switched off for inactivity during quiet weeks,
  we move to the smallest paid tier.
