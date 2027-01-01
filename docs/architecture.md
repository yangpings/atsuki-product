# Architecture

## The system

```mermaid
flowchart LR
    U([You])

    subgraph FRONT["Front ends"]
        WIN["Her window<br/>pywebview + WebView2, React"]
        CALL["Video call<br/>her 2D layers on WebGL: faces, gaze, lip-sync, nod"]
        DESK["Her on your desktop<br/>see-through window"]
        TERM["Terminal chat"]
        PHONE["Phone<br/>home-screen web app, through Tailscale"]
    end

    subgraph SERVER["Local server: 127.0.0.1, a new key each run"]
        SESS["Session<br/>one reply at a time, the app's actions"]
        WATCH["Watcher<br/>reminders, events, check-ins"]
        BEAT["Beat listener<br/>speaker loopback, tempo + beat grid"]
    end

    subgraph AGENT["Agent"]
        LOOP["Agent loop<br/>up to 12 tool rounds"]
        RULES["Persona + fixed rules<br/>safety always last"]
        VOICE["Voice note<br/>register, shape, callbacks, learned lean"]
        MEM[("SQLite memory<br/>facts, goals, history, reminders, traces")]
        RECALL["Recall<br/>BM25 over old chats + her folder"]
    end

    subgraph TOOLS["Toolbox"]
        TOOL["Tools + argument checks"]
        GATE{"Changes something?"}
        ASK["Asks you: Yes or No"]
    end

    subgraph WORLD["Your data and outside services"]
        GOOG["Google Calendar, Gmail, Tasks, Drive<br/>or demo data"]
        SHOP["Her folder<br/>Word, slides, sheets, code, pictures"]
        RES["Research folders, read-only"]
        YT["YouTube Data API<br/>search, playlists"]
        LRC["LRCLIB lyrics"]
        WX["Open-Meteo weather"]
        ROUTES["Google Routes<br/>travel time"]
        OSM["OpenStreetMap<br/>streets behind a route"]
        MEDIA["Windows media session<br/>what other apps play"]
        DIS["Discord presence"]
        GAME["Games with a Neuro mod<br/>ws://127.0.0.1:8000"]
        WIND["The window you share<br/>captured, and clicked when she does it"]
    end

    CLAUDE["Claude API<br/>prompt caching, adaptive thinking"]

    U <--> WIN
    U <--> TERM
    U <--> PHONE
    PHONE <-->|"wss, paired token"| SESS
    WIN --- CALL
    CALL -.-> DESK
    WIN <-->|"chat socket"| SESS
    TERM <--> SESS
    WATCH --> SESS
    SESS <--> LOOP
    RULES --> LOOP
    VOICE --> LOOP
    LOOP <--> MEM
    TOOL --> RECALL
    RECALL --> MEM
    LOOP <--> CLAUDE
    LOOP --> TOOL
    TOOL --> GATE
    GATE -- "no: read" --> GOOG
    GATE -- "no: read" --> RES
    GATE -- "no: read" --> WX
    GATE -- "no: read" --> ROUTES
    GATE -- yes --> ASK
    ASK -- "you said yes" --> GOOG
    ASK -- "you said yes" --> SHOP
    SESS <--> YT
    SESS -->|"Routes tab, Leave by"| ROUTES
    SESS -->|"streets for the map"| OSM
    SESS -->|"Accounts tab: sign in"| GOOG
    SESS <--> LRC
    SESS <--> MEDIA
    SESS --> DIS
    GAME <-->|"moves and what happened"| SESS
    SESS <-->|"screenshots, computer use"| WIND
    SESS -->|"reply + its register"| CALL
    BEAT -->|"bpm + a beat's time"| CALL
    MEDIA -.->|"music on"| BEAT
```

Five layers. **Front ends** show her: the window (with the video call and her desktop
self) and the terminal. The **local server** owns one session: one reply at a time, the
watcher that fires reminders and check-ins, and the beat listener. The **agent** builds one
prompt per reply from the persona, the fixed rules, a fresh voice note and memory, and
loops with Claude through tools. The **toolbox** checks every argument and stops anything
that changes your data until you say yes. **Your data and outside services** are reached
only through the workspace, the workshop, research folders and the music modules.

## Modules

| File | Job |
| --- | --- |
| `cli.py` | Commands, and the only place where the parts are wired together |
| `session.py` | What every front end shares: commands, one reply at a time, the reminder and check-in watcher |
| `webapp.py` | The chat app's local server: the page, the chat socket, the key and origin checks, the app's own actions (snooze, reminders, to-dos, facts), the Music tab's events, her 2D layers' route, pictures of her, and her desktop self |
| `desktop.py` | Her window: the server on a background thread, the page in a native WebView2 window, the tray, one copy at a time, her see-through desktop window, and her overlay on a shared window (made truly see-through with DWM, kept on the window as it moves, turned around in its left half) |
| `packaging/` | `build_exe.py` and the exe's launcher, which finds her home folder and shows errors in a message box |
| `web/` | The chat app's UI (React + Vite), built into `atsuki/web_dist` |
| `web/src/avatar2d.ts` | Her 2D self, from the owner's layers bent on WebGL: faces from her register, gaze, lip-sync from her voice (or from text, kana too), live captions, breathing, blinking, hair physics, idle actions, the nod to the beat, and which part of her a click lands on |
| `web/src/pokes.ts` | What she says when you click on her, by the part you touched, in her three languages; poke her too often and she turns cold, then stares |
| `web/src/call.tsx` | The video call, her tile on other tabs, and her desktop self's page |
| `web/src/games.tsx` | The Screen tab: the shared window, her overlay, Watch me, Do it for me, and Games with a Neuro mod |
| `web/src/routes.tsx` | The Routes tab: the plan form, the choices, the map drawn in SVG (route, checkpoints, street names, and OpenStreetMap's streets and coast under it), and the directions |
| `web/src/accounts.tsx` | The Accounts tab: each service's state, and Google and YouTube sign-in |
| `web/src/music.tsx` | The Music tab: the YouTube player docked in the page, the queue, lyrics, playlists |
| `agent.py` | One message in, one reply out: prompt, history, tool loop, limits |
| `prompts.py`, `personas/` | Fixed rules, and character voices; a persona's ready-made lines can come in several versions |
| `voice.py` | A fresh voice note before every reply (register, length, decoration, the hour, the gap, example texts, what she said lately, a learned lean), and splitting a reply into separate texts |
| `toolbox.py` | Tool definitions, argument checks and the approval gate |
| `workspace.py` | The `Workspace` interface, event types and date maths |
| `google_workspace.py` | Real accounts: Calendar, Gmail, Tasks, Drive |
| `demo_workspace.py` | Made-up data for demos, tests and evals |
| `workshop.py` | Her folder: the files she writes (Word, PowerPoint, Excel, notebooks, text and code), and the pictures of her the app saves; never outside the folder |
| `notebook.py` | The Notebook: docs, sheets and slides (a kind on each page), notebooks, links, subpages, status, the Trash; kept out of prompts, recall and phone sync |
| `notefiles.py` | Each page as a Markdown file in Documents\Atsuki Notes: writes changes out, takes in edits made in other apps, keeps both sides of a clash |
| `notedb.py` | Databases inside the Notebook: a page's subpages as rows with properties, table and board views |
| `notecomments.py` | Comment threads on highlighted text, her replies, and the edits she suggests, each accepted or rejected by you |
| `notehelp.py` | Atsuki in the Notebook: answering a comment or writing for a page, reading only the doc, notebook or notebooks the request allows |
| `research.py` | Read-only research folders: the folder guard, secret and data-file rules |
| `store.py` | SQLite memory: facts, goals, reminders, timed history, preferences, usage, traces |
| `music.py` | Where music plays (music files, YouTube in her window, media keys) and what's on |
| `youtube.py` | YouTube Data API: search, your playlists (with its own read-only login), retries |
| `lyrics.py` | Lyrics from LRCLIB: title cleaning, the best match, synced lines |
| `system_media.py` | What any app is playing, and its controls, through Windows' media session |
| `beat.py` | The beat of what the speakers play (WASAPI loopback): onset curve, tempo, beat grid, smoothing |
| `discord_presence.py` | "Playing Atsuki" on your Discord profile, with the song if you allow it |
| `weather.py` | Open-Meteo forecast for your area |
| `basemap.py` | Streets, coastline and lakes around a route from OpenStreetMap, kept per area |
| `play.py`, `screen.py` | The Screen tab, for the one window you share (a game, an app, a page): native capture (the game window alone, so her overlay isn't in it), input inside that window only with your own input told apart through low-level hooks, computer use |
| `web/src/overlay.tsx` | Her on a shared window: her 2D self, her words beside her mouth, Help, Analyze, Watch and Do it, a line to type on, and the shape that decides which parts catch clicks |
| `games.py` | The Neuro game API: games connect, register moves and ask for one; her turns use only the game's moves |
| `connections.py` | The Accounts tab: each service's state, and Google and YouTube sign-in |
| `travel.py` | Google Routes: up to three ways somewhere with their steps and map line (the Routes tab), and when to leave to arrive on time |
| `avatar.py` | `atsuki avatar`: a picture rebuilt as pixel art, plus her Windows icon |
| `terminal.py`, `commandbar.py` | The terminal chat and its command line |
| `notify.py`, `startup.py` | Desktop pop-ups; opening her when you log in |
| `evals.py` | Accuracy test and grading, the prompt-injection cases, model comparison, the judge model and its agreement with your scores, the retrieval benchmark |
| `route.py` | Auto: the kind of each message, a success record per kind and model, Thompson sampling, step-ups |
| `improve.py` | Self-improvement: each reply's outcome, weekly lessons from the misses, tested and kept after your Yes |
| `local.py` | Small talk on her local model through Ollama, and the checks that hand a reply back to Haiku |
| `cassette.py` | Recording an eval's model answers and tool outputs, and replaying them in CI |
| `mcp_server.py` | `atsuki mcp`: her calendar, to-do, reminder, email and memory tools for any MCP client |
| `public_demo.py` | `atsuki public-demo`: the demo on the open web, a session per visitor, a daily budget |
| `recall.py` | Her long memory: BM25 search with a recency boost over past chats and her folder |
| `phone.py` | Her on your phone: pairing codes, hashed device tokens, and `tailscale serve` |
| `telemetry.py` | A trace per reply: tokens, cache, cost at published prices, model and tool timings |

`agent.py` doesn't import a front end or Google. A front end subclasses `Session` and
supplies four outputs (her reply, a notice, something she says on her own, a yes/no
question); the terminal and the chat app are the two that exist. Adding Outlook means
writing a new workspace.

## One message

1. The front end passes the text and an `approve` function to `Agent.reply`.
2. The router (`route.py`) picks the model. On Auto it sorts the message into a kind and
   draws from each model's success record for that kind; otherwise it uses the model you
   chose in the chat.
3. The agent builds the prompt once for the whole reply. It holds the persona and fixed
   rules, then the time, facts and goals. The fixed part comes first so the API can cache
   it.
4. The model answers or asks for tools. The toolbox checks the arguments, asks for
   approval if the tool changes something, runs it, and returns the result.
5. This repeats up to 12 times. A reply that started on Haiku moves to Sonnet if a tool
   fails or it runs past the step count its kind usually needs.
6. The agent saves the question and final answer, and the router scores the reply. Your
   next message settles the score, since a correction right after counts as a miss.

## Decisions

**Why a Python approval gate?** Prompts can be talked around. A tool marked `confirm` has
no path to running without a Yes. The message shown is built from stored data, so a wrong
id shows the wrong title before anything happens.

**Why does code find conflicts?** Comparing times is exact work. Code gives the same
answer every time and can be unit tested.

**Why separate history per persona?** Otherwise the coach copies Atsuki's voice from
earlier messages. Facts and goals are shared, since they are about the user.

**Why does story mode have no tools?** Fiction and real data shouldn't mix. Story mode
can't see or change the calendar, facts or goals.

**Why SQLite?** It fits one user, needs no server, and survives crashes mid-write.

**Why fall back to another model instead of failing?** An overloaded or unreachable model
is the provider's problem, not the question's: any of the three could answer it. So after
the SDK's retries, the reply moves to the next model and carries on from the same step,
and Auto doesn't count it as that model's miss. Errors that would fail on any model (a bad
key, no credit, a bad request) are not retried elsewhere; she explains them instead.

**Why does the terminal own reminders?** She lives only in the terminal, so a watcher
there checks every 30 seconds for events and saved reminders. It reads the calendar every
3 minutes, not every check, and remembers which events it reminded you about, so a
restart doesn't repeat them. Reminders also go into Google Calendar itself, so the phone
still alerts you when the terminal is closed.

**Why do check-ins never ask for approval?** They arrive while you may be away. A
question waiting for an answer would take over your next line of typing. So they decline
every change and suggest it in words instead.

**Why refuse to delete meetings with guests?** Deleting with the API and no
notifications removes the meeting from guests' calendars without telling them. Sending
cancellations would mean she emails people, which she never does. Google Calendar's own
cancel flow handles that properly.

**Why is the system prompt built once per reply?** One reply can take several API
calls when tools are used. The model's thinking from an earlier call is bound to the
system prompt it was made with. Rebuilding the prompt between calls changed it whenever
the clock crossed a minute or a tool saved a fact, and the API rejected the request with
a 400. A fact saved mid-reply now appears from the next reply on.

**Why a command bar instead of a pinned header?** An earlier version pinned the commands
to the top with a terminal scroll region. Terminals throw away lines that scroll out of
a region instead of keeping them in history, so the chat couldn't be scrolled back. A
plain line printed above each prompt keeps the commands in view and the history intact.

**Why a local web page for the app, and how is it locked down?** Pictures, buttons and a
pixel-art face need a real window, and a browser page is the lightest one. Because she can
read email and change the calendar, the server listens on 127.0.0.1 only, each run makes
a fresh key that travels in the link's `#fragment` (never sent to servers or logged) and
is required by the chat socket, and requests whose Host or Origin isn't this server are
refused. That last check stops a web page you happen to visit, including one using DNS
rebinding, from talking to her.

**Why a native window around a local page, rather than a browser tab or a GUI toolkit?**
The chat UI already exists as a page with pictures, buttons and pixel art. A native window
(pywebview over WebView2, which Windows includes) gives it a taskbar icon, its own title and
an .exe without a second UI to maintain. The local server stays, with the same key and
origin checks, so the window and `--browser` mode behave identically.

**Why does the exe read settings from the project folder?** `.env`, the Google login and
memory are private and change; baking them into the build would copy secrets into `dist/`
and freeze them. The build writes the project's path next to the exe instead.

**Why do pictures and files only go with one message?** They cost far more to resend than
text, and history is replayed on every reply. She sees them once, answers, and history keeps
a note such as "[1 picture, paper.pdf]". PDFs go to the API as document blocks; the API
doesn't read .docx, so `agent.docx_text` pulls the text (tables as tab-separated rows) out of
the file with the standard library and sends it as a text document.

**Why must repeats end?** A rule with no end date is easy to approve by accident and
hard to see the size of. With an end date the question can say exactly how many events
it makes, and list every clash.

## One message on the call

```mermaid
sequenceDiagram
    participant You
    participant Page as Her window
    participant Server as Session
    participant Agent
    participant Claude
    participant Call as Video call
    You->>Page: a message
    Page->>Server: send (chat socket, with the run's key)
    Server-->>Page: doki, if it made her heart race
    Page->>Call: a hop and a sweet face
    Server->>Agent: reply(text)
    Agent->>Agent: voice note: register drawn, lean applied
    Agent->>Claude: cached rules + persona, memory, voice note, history
    Claude-->>Agent: tool call
    Agent->>Page: a question, if the tool changes something
    You->>Page: Yes
    Agent->>Claude: the tool's result
    Claude-->>Agent: the reply
    Agent-->>Server: reply text
    Server-->>Page: message + its register
    Page->>Call: face for the register, mouth shapes per text, captions
```

While music plays, the page asks the server to listen; the beat listener sends a tempo and
a beat's time every second, and the call nods on that grid until the music stops.

## More decisions

**Why are notes files, with the database as an index?** People keep notes for years and
open them in other apps. A Markdown file per page, in a folder per notebook, outlives the
app, syncs with whatever syncs Documents, and can be edited anywhere. The SQLite index keeps
what Markdown can't hold (status, links, the Trash, comments) in front matter and tables,
and triggers mark each changed page so only those are written out. A file changed in both
places at once keeps both versions instead of picking a winner. Sheets are one Markdown
table, formulas as typed, and slides are split by `---` lines, so both read in any editor and
convert straight to Excel (formulas kept, when they are safe ones) and PowerPoint.

**Why may she read notes only when asked?** Notes are the most private thing in the app.
Putting them in recall would make every chat a possible leak and a larger prompt. Instead each
request from a doc names its reach (this doc, one notebook, or all), the pages go to Claude
with that one request, and nothing of them is kept in memory, recall or usage records beyond
token counts. Her edits arrive as suggestions, because a comment is a place to talk, not
permission to change the page.


**Why does her face come from the register, not from the model?** The voice module
already drew how she would sound before the reply was written. Sending that word with the
reply gives the call a face for free, and it can't disagree with the words, because the
words were written in it. A second call to classify her mood would cost a reply's worth of
time and money for something the system already knew.

**Why find the beat from the speakers?** The YouTube player is a cross-origin frame, so the
page can't read its sound, and other apps (Spotify, a browser) aren't in the page at all.
WASAPI loopback hears what you hear, from any app. It runs only while music plays, keeps
a few seconds of a loudness curve in memory, and sends the page two numbers. Guesses are
noisy (double time, the off-beat), so a smoother holds one tempo and beat grid and moves it
only when a new song keeps disagreeing.

**Why one canvas that moves?** The call, the sidebar tile and their switch would
otherwise load her layers and a WebGL context twice. A canvas can move between
elements without losing its context, so one engine follows you between tabs.

**Why may the app save a PNG when her tools can't?** Her file tool takes text from the
model, so a `.png` from it would be a broken file at best. The app's picture of her comes
from the renderer, is checked for the PNG signature and a size limit, and gets its name
from code, not from the model.

**Why learn the model choice instead of fixing rules?** Fixed rules ("short messages go
to Haiku") are guesses, and they stay wrong for whoever uses her differently. A success
record per kind of message and model, seeded from the evals, lets real outcomes move the
choice. Thompson sampling keeps trying a cheaper model now and then, so a record that
started pessimistic can still improve. The signals cost nothing to collect: tool errors,
step-ups and corrections are already in the reply loop. Moving down a tier never costs
more, even though each model has its own prompt cache, because Haiku reading the whole
prompt uncached costs no more than Sonnet reading it from the cache.

**Why strip thinking blocks when a reply steps up?** They are signed by the model that
wrote them, so a different model can't accept them. History between replies is plain
text, so only the steps inside one reply are affected.

## Learning from mistakes

`improve.py` closes the loop that routing starts. Routing already learns which model each
kind of message needs from your corrections; the self-improvement loop learns what to do
differently. Each reply's outcome is recorded from what happened next (a correction, the
same question again, a No, a failed tool, giving up). Once a week the misses go to Opus,
which proposes short lessons and, at most, a stronger starting model for a kind.

**Why lessons, not new rules in code or a new model?** Claude can't be fine-tuned on one
user's chats, and code changes need a person. Lessons are text in the cached block of her
instructions: cheap per reply, easy to show, easy to undo.

**Why can't a lesson make her riskier?** Three locks. Lessons that would weaken asking
first, privacy or safety are refused by a pattern in code before anything is tested. The
proposal must pass every injection attack with the lessons in place. And you read each
lesson before it's kept. The chats go to the proposer labelled as data, because a quoted
email inside a chat could carry an instruction.

**Why test against past misses too?** The graded questions show nothing got worse; only
the misses asked again show something got better. A proposal must do both.

**The local model** is the one model that can be retrained. Her small talk that nobody
corrected becomes training data (mostly Claude's replies, so it's distillation), a LoRA on
the 4-bit base trains on an 8 GB GPU, and the candidate replaces the old model only after
`atsuki eval --models auto+local` passes with it.

## What would change for many users

- A Postgres database with per-user isolation and encryption
- Per-user Google logins in a secrets manager
- A job queue for daily messages, instead of in-process timers
- Google's review for restricted Gmail and Drive access
- Age checks, crisis protocols and legal review for companion features
