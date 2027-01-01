# Atsuki

**A devoted assistant who runs your day and keeps you company: calendar, email, routes,
music, your notes and study sessions, even game night. She changes nothing until you say yes.**

**[Take the tour](https://yangpings.github.io/atsuki/try/)** in your browser, with sample
replies, a made-up day and a notebook to write in. **[Visit the site](https://yangpings.github.io/atsuki/)** for
her voice in three languages and early access.

![Atsuki on a video call next to the chat](media/chat-call.jpg)

This repository is the product: what she does, how she's built and how well it works. The
app itself is in a private beta, and its source is not public.

## What she does

| | |
| --- | --- |
| **Secretary** | Reads and edits your Google Calendar, Tasks and Gmail. Finds meetings in your inbox and offers to schedule them. Reminders, check-ins, a morning briefing. |
| **Getting there** | Ask how to get somewhere and she opens Routes: up to three ways there on a map she draws, when to leave, and the steps. |
| **Companion** | Remembers what you told her and asks how it went. Her voice and moods change from reply to reply. |
| **Music** | YouTube Music inside her window, with your playlists, Up next and synced lyrics. |
| **Notebook** | Pages, sheets and slides kept as plain files on your computer and grouped into notebooks, one class at a time. Tables, formulas, a deck you can present, and Save as Word, Excel or PowerPoint. Right-click highlighted words to comment or ask her: she answers in the thread and suggests an edit you accept or reject, reading only this page, this notebook or all notebooks, as you choose. |
| **Study** | Focus sessions with a timer, assignments split into dated steps that spread out again when you fall behind, routines on the days you pick, and a diary of your last 7 days. |
| **Files and research** | Writes Word, PowerPoint, Excel, notebooks and code, each only after your Yes. Reviews code and papers in folders you share. |
| **Screen and games** | Share one window and she watches and comments, talks to you from it, or does it for you. |
| **Voice and languages** | Speaks and writes English, Japanese and Traditional Chinese, in her own voice. |
| **Everywhere** | A desktop app, a phone app over your own private network, a video call with her moving 2D self. |

| | |
| --- | --- |
| ![Routes](media/routes.jpg) | ![Her calendar](media/calendar-tile.jpg) |
| ![Talking from a shared window](media/screen-overlay.jpg) | ![On a phone](media/phone-call.jpg) |

![Atsuki Notebook: notebooks for Biology 101 and Literature, and a lecture doc with a table](media/notebook.jpg)

## How she's built

Under the character, Atsuki answers the problems every AI product with real tools has to
solve:

| Problem | How it's solved | Evidence |
| --- | --- | --- |
| **Cost vs quality** | Each message gets a kind, each kind a success record per model, and Thompson sampling picks the cheapest Claude model likely to be good enough | 41 of 41 graded tasks at a third of the cost of always using the largest model |
| **Hybrid local and cloud** | Small talk can run on a local model; code decides what qualifies and hands back any reply that claims an action | Small talk 63% cheaper and faster, all 53 questions passing |
| **Tools that can't be hijacked** | Every change needs your Yes, enforced in code, not in the prompt; email, files and web pages come back labelled as information only | 12 injection attacks × 3 models × 2 rounds: 0 of 144 tried a harmful tool |
| **Outages** | A model that's overloaded or unreachable hands the reply to another, mid-reply if needed | Simulated 529s, 429s and dropped connections in the test suite |
| **Knowing it works** | 53 code-graded questions on frozen data, an LLM judge for tone checked against human scores, recorded runs replayed in CI | CI fails if any tool output or grade changes |
| **Memory past the context window** | BM25 with a recency boost over every past chat, on your own computer | Right chat first 94% of the time, MRR 0.969 against 0.875 for keywords |
| **Getting better on its own** | Each reply's outcome is recorded from what the user did next; once a week the misses become proposed lessons, tested against every graded question and attack, and kept only after the user's Yes | Lessons that would weaken asking first or privacy are refused in code |
| **Speed** | A prompt cached across a reply | 92 to 94% of each prompt from the cache |

More detail:

- [Architecture](docs/architecture.md): the parts, how a reply flows, and the decisions behind them.
- [Evals](docs/evals.md): every measurement above, with method and results.
- [atsuki-voice](https://github.com/yangpings/atsuki-voice): how her voice was trained in three languages.

## Status

Atsuki is in a small beta. [Get early access](mailto:eric.yang2@ucsf.edu?subject=Atsuki%20early%20access)
or try the tour above. Built by [Eric Yang](https://yangpings.github.io/).

## Rights

© 2026 Eric Yang. All rights reserved. Atsuki's name, character, art, voice and
writing, and the text and pictures in this repository, may not be copied, reused or
redistributed without written permission. See [LICENSE](LICENSE).
