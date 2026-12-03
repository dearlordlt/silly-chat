# Changelog

Feature-level history. The topmost version heading is the app's current version —
the UI, the API (`/api/meta`), and the assistant's own self-knowledge all derive
from this file.

## v1.28.2 — 2026-12-03

- Fixes: bracketed template slots used as image prompts ("[image of X]",
  "<portrait here>") are also refused before the paid call.

## v1.28.1 — 2026-12-03

- Fixes: placeholder image prompts ("No image", "none", "n/a", one-word stubs) are
  refused before the paid call, so a model filling out a form can no longer spend an
  image from your weekly allowance on a blank picture.

## v1.28.0 — 2026-09-05

- **Privacy-safe logging.** Server logs now carry only shape — lengths, counts,
  durations, error types — never content: no message text, search queries, geocoded
  places, uploaded filenames, usernames, or client IP addresses (uvicorn and nginx
  access logs scrubbed/off; health-check noise dropped). Failed turns log the code
  path, not the provider's error body. In exchange, every turn now logs its duration
  and token usage. A dev-only `LOGGING__CONTENT=true` flag restores verbatim text
  for local debugging.

## v1.27.2 — 2026-08-27

- Fixes: editing a message and resending no longer drops its images. A question
  whose answer got lost (leaving the chat mid-turn, a crash, a reload) now shows
  "No answer arrived" with a visible Retry instead of a dead end.

## v1.27.1 — 2026-08-27

- Fixes: collapsed Reasoning and agents cards no longer leak a cropped strip of
  their first line (the clipped element's own padding couldn't shrink to zero).
  While thinking streams with the card closed, the newest thought now shows as a
  deliberate one-line ticker instead.

## v1.27.0 — 2026-08-27

- **Retry on every answer.** Hover any answer and a Retry appears next to its
  timestamp — stopped turns, looped turns, broken connections, or an answer that's
  just not it. It re-asks the same question with the same attachments; retrying an
  older answer drops it and everything after (a different reply changes the context
  of every later turn — the same contract as editing a message). The Retry on error
  rows now works on older errors too, not only the last one.

## v1.26.2 — 2026-08-27

- Fixes: a reasoning loop now stops the turn within seconds. When a model degenerates
  into repeating itself while thinking ("locklocklock…" — glm-5.3-flash does this for
  real), a repetition detector on the thinking stream aborts the run with a clear
  error instead of burning tokens until someone hits Stop. Normal reasoning is
  untouched — the detector only fires on a short pattern repeated unbroken across
  thousands of characters.

## v1.26.1 — 2026-08-27

- Fixes: runaway reasoning is capped at ~120k characters — a model stuck repeating
  itself in its thinking ("locklocklock…") no longer grows the chat without bound or
  makes every streamed fragment re-render an ever-larger card.

## v1.26.0 — 2026-08-27

- **The reasoning dial moved into the composer, for everyone.** A small brain chip
  next to the mode pills shows the current effort (the global default until you
  change it); click it to pick none/low/medium/high/max for this chat — it applies
  from your next message and sticks with the chat. Admins keep the global default in
  Admin → Models; model pinning stays admin-only.

## v1.25.0 — 2026-08-27

- **Reasoning, visible and tunable.** Thinking models' reasoning now streams into a
  collapsed "Reasoning" card under the answer — expand it to watch the model think,
  live or later (it's saved with the chat, and never fed back into the model's
  context). Admin → Models gains a Reasoning setting (default **low** — thinking
  models stay fast but still think; also none/medium/high/max or "default" to let
  the model decide), and the per-chat flask dialog can pin a different effort for
  one chat. Not every model honors every value — some can't stop thinking even on
  none, and some ignore the dial entirely.

## v1.24.0 — 2026-08-27

- **Only the main model is mandatory now.** Research, Vision and Coding can be set to
  "Same as main model" in Admin → Models — a specialization you opt into, not a form
  you must fill. With a vision-capable main and Vision on "same as main", images go
  straight to the main model for everyone. (Embeddings still needs a real embedding
  model.)
- **Per-chat pins cover every role.** The flask dialog now pins the chat, research,
  vision and coding models individually — and roles you leave on Default follow the
  pinned chat model, so one pin moves the whole chat onto one brain. Exception with
  its own safety: pin a chat model that can't see, and images keep going through the
  globally configured vision model instead of a blind one.

## v1.23.1 — 2026-08-27

- Fixes: native vision no longer offers the look tool — a vision-capable chat model
  was reading the image itself and then redundantly calling the vision model anyway,
  which showed as an agent row and a second model in the header. Failed capability
  probes are no longer cached, so a transient hiccup can't silently disable native
  vision until the next restart. Image turns log their routing decision.

## v1.23.0 — 2026-08-27

- **Per-chat models (admin).** A flask button in the chat header pins a different
  chat and/or vision model to that one chat — a test bench for new models without
  touching the global configuration. The choice is saved with the chat, survives
  local↔server moves, and shows as a small flask badge in the chats list. Admin-only:
  the server ignores the setting from anyone else.
- **Native vision.** When the chat's model can see images itself (per Ollama's own
  capability metadata), attachments now ride inside the message and the model reads
  them directly — no more relaying every picture through the separate vision model.
  Chat models without vision keep the look-tool path, and explicitly pinning a vision
  model on a chat keeps the tool path too (that's how you A/B a vision model).

## v1.22.0 — 2026-08-26

- **Jump to the latest message.** Scroll up in a long chat and a round button appears
  above the composer; it glides you back down and hides itself once you arrive.
- A chat now opens at its newest message however long it is. It always meant to, but
  answers keep growing after their first layout — images decode, diagrams draw, code
  gets highlighted — so the one scroll happened too early and a long chat opened
  somewhere in the middle. It now holds the bottom until the content stops moving.
- The Starfield background is now still. v1.21.10 moved its drift onto the compositor,
  which stopped the repainting but not the deeper cost: any animation on a full-screen
  layer asks for a fresh frame of the whole window sixty times a second, forever, and
  on a machine drawing those frames on the CPU one frame cost ~88 ms. The drift moved
  1.7 px per second — invisible — and it was costing the app its frame rate. Aurora
  and Mesh are unchanged for machines that can afford them.

## v1.21.10 — 2026-08-26

- The Starfield background no longer costs the app its frame rate. Its drift was
  animated through `background-position`, which the browser cannot hand to the
  compositor — so both full-screen star layers were repainted on every frame, for as
  long as the tab stayed open. A profile of a laggy typing session: the renderer
  pinned at 100% for the whole recording, the page down to 7.8 frames per second
  while typing at 13.8 characters per second — characters landing two at a time.
  The layers now drift by `transform`, which repaints nothing. Same starfield.
  (Glow, Gradient and Grid never animated; Aurora and Mesh already used `transform`.)

## v1.21.9 — 2026-08-26

- Typing is now equally fast in a fresh chat and a long one. v1.21.7 stopped every
  keystroke from re-parsing the answers, but the draft still lived at the top of the
  chat view, so each letter re-rendered the sidebar's rows and every answer's frame
  around them. The composer now owns its own draft. Measured in a 48-turn chat:
  6.4 ms per keystroke before, 0.9 ms after — the same 0.7 ms an empty chat costs.

## v1.21.8 — 2026-08-14

- A project's standing instruction now reaches the research agents, not just the
  assistant. Each agent only ever saw the one subtask it was handed, so a project
  pinned to a specific version could still be researched as whatever the web writes
  about most — a WotLK-only server answered with TBC and current-retail sources.
  Given the same vague subtask, searches went from 0/5 carrying the project's version
  to 5/5.
- A new chat appears in the sidebar as soon as you send the first message, instead of
  only once the answer finishes — no more wondering where the chat went mid-answer.

## v1.21.7 — 2026-08-14

- Typing in a long chat no longer lags behind the keyboard. Every keystroke was
  re-rendering every answer in the conversation — markdown, tables and all — because
  each block was handed a freshly-built props object on every render. Measured in a
  25-answer chat: 69 ms per keystroke before, ~11 ms after.

## v1.21.6 — 2026-08-14

- Search failover now falls through on *usable* results, not merely on any results.
  A search instance whose engines answered with off-topic filler ended the failover
  chain, and v1.21.4's relevance filter then removed every one of those results —
  so the question came back empty while a healthy fallback sat unasked. Each
  instance is now judged on what survives filtering.

## v1.21.5 — 2026-08-14

- Fixed ⋯ menus losing their bottom entries on shorter screens: the sidebar's chat
  list is a scrolling area, and menus opened inside it were cut off at its edge, so
  the same chat offered **Delete** on a tall monitor and not on a laptop. Menus now
  sit above the page and open upwards when there isn't room below.
- The same fix reaches Admin → Users, whose ⋯ menu could lose **Delete** the same way.

## v1.21.4 — 2026-08-14

- Search results that have nothing to do with the question are now dropped instead of
  being cited and fed to the assistant. When an engine won't answer a server properly
  it returns filler — a question about the Grand Duchy of Lithuania came back with
  porn-site search pages, and one about Mažvydas's 1547 catechism with Chrome help
  pages in eight languages. A result must now share some of the question's distinctive
  words to be used at all.
- Admin → Search says when the Brave key has stopped working ("the monthly free credit
  is spent", "the key looks invalid") instead of quietly falling back to SearXNG and
  letting the answers get worse for no visible reason.

## v1.21.3 — 2026-08-14

- Fixed answers that appeared for a second and then vanished, leaving only the sources.
  An answer is delivered twice — streamed as it's written, then re-sent in final form —
  and the two are matched by position; when the model revised its reply the positions
  no longer lined up and the sources block overwrote the answer. Text you have already
  read is now never discarded, whatever arrives after it.

## v1.21.2 — 2026-08-12

- Every project row in the sidebar now has a **+** button that starts a new chat there.
  It used to be buried in the hover-only ⋯ menu, which made the most common thing you
  do with a project the hardest one to find.

## v1.21.1 — 2026-08-12

- Deleting a project now deletes what's in it — its chats and its files — instead of
  leaving the chats behind. The confirmation says exactly how many of each will go, so
  nothing disappears unannounced.
- Project files: the remove button next to each file is always visible (it used to
  appear only on hover), so clearing out a file you no longer need — and getting the
  space back — is one click.

## v1.21.0 — 2026-08-12

- Projects: folders in the sidebar that group chats and carry a standing instruction.
  Give a project a master prompt ("in this project you help me craft image prompts")
  and every chat in it follows that without you retyping it. Each project also sets
  what new chats there start as: where they're saved (off / local / server) and which
  mode pills they offer.
- Project files: upload documents to a project — campaign rules, character sheets,
  product docs — and every chat in it can consult them, no re-attaching. Each person
  gets 100 MB for project files (admins unlimited, and can change anyone's allowance
  in Admin → Users → ⋯ → File quota); unlike chat attachments these are never swept.
- Project memory (off by default): switch it on and a new chat in the project already
  knows what the other chats there settled — a short auto-summary of each, refreshed
  as they change. Ask for "the warlock" in a fresh chat and he's still a half-orc.
- Each project has a home page (its name in the sidebar → Open project) with the
  master prompt, the defaults, its files with a storage meter, and all its chats with
  their own search. Chats move in and out of projects from the ⋯ menu, and deleting a
  project keeps its chats — they simply return to the plain list.
- Fixes: the ⋯ menu on sidebar chats was hover-only, so it could not be reached on a
  phone or tablet at all; it is now always visible on touch screens.

## v1.20.1 — 2026-07-26

- Fixes: the assistant could delegate writing its own reply to the coding agent,
  dumping its internal answer-JSON on the user as a bogus code artifact — the
  coding tool is now fenced to code the user actually asked for.

## v1.20.0 — 2026-07-26

- Brave Search API as the primary web-search provider: paste a key in
  Admin → Search (or `BRAVE_API_KEY` in `.env`) and all research and image
  searches use Brave's machine-grade API — no more CAPTCHA'd metasearch engines
  returning keyword sludge. SearXNG stays as the automatic fallback whenever no
  key is set, Brave errors, or the monthly spend cap pauses the subscription.

## v1.19.5 — 2026-07-26

- Fixes: when image generation or editing fails (e.g. the provider declines the
  content), the assistant now says so plainly instead of describing a picture
  that was never made.

## v1.19.4 — 2026-07-25

- Fixes: Grok direct edits now use xAI's real image-edit endpoint — the source
  photo is preserved and only the asked change applied. Before, the photo was
  sent as loose "inspiration" to the generation endpoint, which reinvented the
  person instead of editing them.

## v1.19.3 — 2026-07-25

- Fixes: asking to edit an attached photo ("edit image: …", restyle, relight,
  new setting, full-height reframe) now actually uses the image-edit model on
  the photo itself — before, it wasted a vision look and generated a brand-new
  picture instead of editing yours.

## v1.19.2 — 2026-07-25

- Fixes: the Admin → Images model pickers now group "Direct — your own API keys"
  (the Grok direct models) above the OpenRouter catalog, so the direct models
  are findable instead of drowning in a 40-entry list with lookalike names.

## v1.19.1 — 2026-07-25

- Fixes: image uploads over 1 MB were rejected by the app's own web server no
  matter how the host proxy was configured — the shipped nginx now allows 15 MB,
  matching the deploy docs.

## v1.19.0 — 2026-07-25

- **Grok, direct from xAI** — a second image provider next to OpenRouter: paste an
  xAI API key in Admin → Images (or set `XAI_API_KEY` in `.env`) and "Grok
  direct" models appear in the model pickers — faster and cheaper than the same
  models through a middleman, with reference images and portrait/landscape
  ratios fully supported. Saying "use grok" in a request routes that generation
  to it explicitly, whatever the default models are. Built on a general xAI API
  wrapper, so future Grok abilities (video generation is already in their
  catalog) are a small step away.

## v1.18.1 — 2026-07-25

- Fixes: interrupted answers can no longer masquerade as finished ones — a stream
  that dies mid-answer now shows a clear error with Retry ("the connection closed
  before the answer finished") instead of a silently truncated reply, a connection
  that goes fully quiet is cut after 60s instead of hanging the turn forever, and
  a failed image turn reminds you that finished images are saved in your Gallery.
  Deploy docs now warn nginx-fronted setups about the 1 MB upload default.

## v1.18.0 — 2026-07-22

- **Vision memory** — everything the vision model reports about your images now
  stays in the conversation permanently. Follow-up questions that the earlier
  answers already cover are answered instantly from memory (no vision call at
  all); the image itself is examined again only when you ask about a detail
  nobody has looked at yet. The models chip now also only lists the vision model
  on turns where it actually looked.

## v1.17.1 — 2026-07-22

- Fixes: "make me two images to choose from — fast AND quality" now actually
  produces two — the duplicate-image guard wrongly refused the second model's run
  of the same prompt. And when you ask for a picture matching an image you
  attached ("same uniform as in my photo"), your actual image is now sent to the
  image model as a visual reference instead of being paraphrased into a text
  description (which is how blue №11 kept turning into purple №24). The chat also
  remembers images you attached earlier: follow-up questions and edits use your
  most recent image automatically — no more "please re-attach the photo".

## v1.17.0 — 2026-07-22

- **Pin & rename chats** — a saved chat's ⋯ menu now has Pin (pinned chats live in
  their own group at the top of the sidebar, wherever they're stored) and Rename
  (edit the name right in the list — Enter saves, Esc cancels). Custom names are
  permanent: they survive new messages, moves between local and server, and —
  for server chats — stay encrypted under your key like the rest of the chat.

## v1.16.0 — 2026-07-21

- **Chat mode asks before using tools** — Chat mode is now genuinely
  conversation-first: the assistant answers from its own knowledge and no longer
  jumps into web searches or image generation uninvited (asking for help *writing*
  an image prompt no longer generates the image). When it truly believes a tool
  would help, it says so with a "silly-chat wants to…" card — **Allow** runs it,
  **Not now** gets the best tool-free answer instead, and both choices stay
  visible in the conversation. The card also hints which mode pill (Search,
  Images, Code) uses that tool freely. Asking for the tool directly still just
  works.

## v1.15.1 — 2026-07-21

- Fixes: the conversation now scrolls from anywhere in the window — the scrollbar
  sits at the window's right edge instead of hugging the chat column, and the
  mouse wheel no longer needs the pointer parked over the messages (where
  scrollable components like timelines would swallow it).

## v1.15.0 — 2026-07-21

- **Timelines** — ask for a chronology ("major inventions of the ancient world")
  and get an interactive timeline: an overview strip plotting every event in
  time, clickable era chips, and collapsible era sections with dated, described
  events. Exports expand the whole thing into a clean document.
- **Change over time** — "how did different age groups adopt AI in the last 3
  years?" renders as a change display: flip through periods with tabs and see
  each group as a proportion bar with a colored change-vs-last-period marker, or
  switch to the Trend view for lines across all periods. Works for opinions
  (Support/Neutral/Oppose), plain metrics, incomes — any value by segment over
  time.

## v1.14.1 — 2026-07-16

- Fixes: count-like simulations ("as I connect 1 to 8 units") now sample whole
  units — points land on the integers and readouts never say "3.06 units" — and
  the rightmost axis label no longer gets cut off. Research anti-loop hardened:
  barely-reworded repeat searches were dodging the duplicate guard, so each
  agent is now hard-capped at 5 searches and an answer gets at most 2 research
  rounds. The assistant no longer decorates data answers with unrequested (paid)
  generated images. On phones the chat title no longer collides with the app
  name in the header; auto-generated chat titles end in a proper "…" at a word
  boundary instead of a mid-word hard cut.

## v1.14.0 — 2026-07-16

- **Interactive simulations** — ask a "what if" question ("how does an investment
  grow depending on rate and monthly contribution?", "how does launch angle affect
  range?") and the answer comes back as a live graph with controls: sliders for
  ranges, − / + steppers for amounts, choice buttons for options like monthly vs
  yearly, and on/off switches. Move a control and the curves morph instantly;
  hovering the graph reads off exact values. Works on phones, prints in exports
  as a snapshot at the shown settings.
- Fixes: a research agent could burn its whole search budget re-running the same
  query over and over (looked like an infinite loop) — repeated identical searches
  are now refused so it answers from what it already found.

## v1.13.1 — 2026-07-12

- Fixes: data visualizations no longer route to (paid) image generation — charts,
  graphs, and diagrams always render as the app's own chart/diagram blocks; a
  generated picture of a chart now requires an explicit ask.

## v1.13.0 — 2026-07-12

- **Image editing (image-to-image)** — change pictures instead of regenerating:
  "remove the hat" edits the image the assistant just made (edits chain, each
  refining the last), or attach your own photo and ask "remove the people from the
  background". Edited images land in your gallery like generated ones and count
  against the same weekly allowance. Admins pick the editing model in
  Admin → Images (only image-input-capable models are offered; Gemini Flash Image
  by default).

## v1.12.0 — 2026-07-12

- **Image gallery** — your generated images now have a home: Gallery (in the user
  menu) shows every image the assistant made for you with the prompt that made it
  and the model used, fullscreen view + download, and delete. Prompts are stored
  sealed under your key like everything else. Generated images no longer expire
  after a week — they stay until you delete them.
- **The assistant can see its own creations** — ask about a generated image
  ("does she actually hold a sword?", "make the next one match this style") and it
  examines the real picture with its vision model, prompt in hand, instead of
  guessing from memory.

## v1.11.1 — 2026-07-12

- Fixes: multi-subject image requests ("portraits for my 4 party members") now
  reliably generate one image per subject into a single gallery — previously the
  assistant sometimes generated one and only pretended to do the rest.

## v1.11.0 — 2026-07-12

- **Weekly image quotas** — admins can give each person a weekly image allowance
  (Users → ⋯ → Image quota; a server default covers everyone else, admins are
  unlimited). Deliberately invisible until it matters: when ≤10% remains, each
  generation shows a small dismissable notice ("X generated this week, Y left,
  resets Monday"), and when it's used up the assistant says so and when it resets.
- Fixed: the assistant sometimes invented broken image frames next to real
  generated pictures (hallucinated image URLs) — image galleries it writes are now
  verified against what its tools actually returned, so only real images render.

## v1.10.0 — 2026-07-12

- **Fast & quality image models** — Admin → Images now configures a model pair: a
  fast default (Grok) and an optional top-quality one (GPT Image). The assistant
  routes each request itself — "a cat in a hat" comes back in seconds from the fast
  model, "super realistic 1900 London" goes to the quality one; statistics and the
  models chip show whichever actually ran.

## v1.9.1 — 2026-07-12

- Fixes: Admin → Images — the API key and the model now save with separate buttons,
  and browser autofill can no longer silently overwrite the stored key when saving
  an unrelated change; the model picker shows friendly names sorted alphabetically
  (it always listed only image-capable models — OpenRouter's image catalog is just
  that big).

## v1.9.0 — 2026-07-12

- **Images mode** — people with image generation get a fourth pill next to
  Search/Chat/Code: in Images mode the assistant treats any describable idea as a
  picture request and generates it straight away, elaborating your words into a
  proper image prompt.
- **Image lightbox** — click any image in an answer (generated or found) to view it
  fullscreen; a download button saves it, and found images keep a link to their
  source page.
- Image requests are no longer pre-moderated by the assistant's own taste — the
  image provider's content policy is the arbiter, and its refusals are relayed
  plainly instead of second-guessed.
- Fixes: research agents were broken by v1.8.0's usage accounting (all research
  returned "could not research"); the assistant no longer replies about internal
  "invalid JSON" validator messages as if the user had sent an error.

## v1.8.0 — 2026-07-12

- **Image generation** — ask the assistant to draw or design something ("draw me…",
  "make an image of…") and it creates the picture with an AI image model via
  OpenRouter (Grok by default). Per-user switch: admins have it on by default and
  can enable or disable it for anyone in Admin → Users; the OpenRouter API key and
  the image model are picked in Admin → Images. Generated images are sealed under
  your key like any attachment.
- **Usage statistics** — new Admin → Statistics: tokens used per person and per
  model, plus images generated, with time filters (today, 2/3 days, week, month,
  all time). Counts only — message contents are never stored or shown.

## v1.7.0 — 2026-07-11

- **Attachments encrypted too** — uploaded images, documents (including the text
  snippets used to answer questions about them), and generated PDFs are now sealed
  under your personal key, same as chats: the database and disk alone reveal nothing.
- **Recovery key as a file** — the recovery-key window now offers "Download file"
  alongside copy, so the key lands somewhere more durable than a clipboard.
- **Admin password reset** — admins can issue a temporary password when someone is
  locked out. By design it can't unlock their encrypted chats (those are lost
  without the recovery key — that's the privacy guarantee); fresh keys are issued
  at their next login.
- Security hardening: the encryption key inside your session cookie is itself
  sealed now. Everyone gets logged out once by this release.

## v1.6.0 — 2026-07-11

- **Export answers and chats** — hover any answer for PDF / MD buttons (the header
  has the same pair for the whole chat): PDF opens your browser's save-as-PDF with
  a clean paper layout (charts included), MD downloads faithful Markdown. Slide
  decks export as a handout — one slide per page, straight from the deck's own
  PDF button.
- **"Make me a PDF"** — the assistant can now produce real documents: ask for a
  PDF ("make me a PDF with the packing list") and a nicely typeset file appears
  as a download chip in the answer.
- **Private chats (encryption at rest)** — server-saved chats are now encrypted
  with a key only you hold: whoever gets the database — the admin included —
  sees ciphertext. You get a one-time **recovery key** at your next login: it's
  the only way back in if you forget your password (changing your password
  normally keeps everything). Password change and recovery live in Settings →
  Account and "Forgot your password?" on the login screen.

## v1.5.0 — 2026-07-10

- **Presentations** — ask for "a presentation about X in 7 slides" and the assistant
  builds a real slide deck: prev/next navigation, slide dots, and a fullscreen
  present mode with arrow-key control. It researches first when the topic needs
  facts, and picks slides on its own when they explain something better.
- **Link chats as context** — type `@` in the message box to pick another chat
  (arrow keys or click); its content becomes background context for the current
  chat until you unlink it. Linked chats show as small chips above the input.
- **Status line** — the header now shows which model(s) worked the last turn and
  how much of the context window this chat is using (used/total and %).
- **Message timestamps** — every message carries a subtle time (date shown when
  it isn't from today).
- **Live code** — while the coding agent works, you watch the code being written
  line by line instead of staring at a spinner; the finished, downloadable code
  block replaces it when the turn completes.
- **Code artifacts** — code is now a persistent object in the chat, edited in
  place: "make the ball red" updates the same program instead of spawning a new
  variant, the assistant sends the coder only the changes (the current code is
  attached automatically), and old versions no longer bloat the context.
- **Targeted edits with diffs** — small changes no longer rewrite the whole file:
  the coder patches just the affected lines, you watch the changes stream in as
  red/green diffs, and an "Edited — N changes" card stays in the chat next to the
  updated code. Sweeping changes still regenerate the full file automatically.
- **Full chat memory with auto-compaction** — chats no longer forget beyond the
  last 20 messages: the whole history rides along, and when a chat approaches the
  model's context limit (admin-tunable %, default 90) older messages are folded
  into a rolling summary automatically — recent messages stay verbatim.

## v1.4.0 — 2026-07-10

- **Live answers** — the assistant's text now streams onto the screen as it is
  written, instead of appearing all at once at the end.
- **Stop button** — a running answer can be stopped mid-flight; whatever has
  already arrived stays in the chat, and the work is cancelled server-side too.
- **Auto theme** — a new "Auto" option (now the default) follows your device:
  light mode gets Frigg, dark mode gets Bifröst, switching live when the OS does.
- **Chat list paging** — the sidebar shows the 15 most recent chats and a
  "Load more" button, so a long history stays fast; search still scans everything.

## v1.3.0 — 2026-07-10

- **Install as an app (PWA)** — silly-chat can be added to your phone's home screen
  (or desktop) and opens in its own window like a native app: Android/Chrome offer
  "Install app", iOS Safari uses Share → Add to Home Screen.

## v1.2.0 — 2026-07-10

- **One-command VPS deployment** — `./start.sh` now takes silly-chat to a public
  domain: automatic HTTPS (Caddy + Let's Encrypt), a local CPU embedding appliance
  (Ollama Cloud serves chat/vision/coding; embeddings run beside the app), an
  auto-generated session secret, secure cookies, capped log sizes, and a
  `backup.sh` for consistent snapshots of accounts, chats, and uploads.
  See `DEPLOY.md` for the 10-minute runbook.

## v1.1.0 — 2026-07-10

- **Diagrams** — the assistant can draw Mermaid diagrams: architectures, network
  setups, flows, sequences, and entity relationships, themed to match your look.
  Diagrams expand to fullscreen and the Mermaid source can be copied; if a diagram
  fails to render, its source is shown instead.

## v1.0.0 — 2026-07-10

The first complete release: an agentic, casual-friendly chat for friends & family.

- **Agentic answers with full transparency** — the assistant plans its own research,
  runs parallel worker agents, and shows every agent live (what it's doing, done/failed),
  with the sources it used cited under grounded answers.
- **Three chat modes** — Search (grounded, web-first), Chat (conversational), and Code
  (builds the artifact first).
- **Rich answers** — text, tables, image galleries with attribution, and a full chart
  family (bar, line, area, pie, donut) with real axes and legends; the assistant picks
  the right form, or none when prose is clearer.
- **Maps** — "where is X" and "how do I get from A to B" render an interactive map with
  real navigation by car, bike, foot, or public transport; real region boundaries
  (districts, countries) can be outlined, and historical/approximate regions sketched
  (drawn dashed). Powered by the free OpenStreetMap ecosystem.
- **Code canvas** — generated code renders with syntax highlighting and line numbers;
  HTML previews inline and can open in a sandboxed tab; multi-file results appear as
  separate downloadable files. Niche/versioned tech is researched in official docs
  before coding, with the docs cited.
- **Attachments** — paste, drag-drop, or upload images (the assistant sees them) and
  documents (PDF, Word, Excel, PowerPoint, text formats) for question-answering over
  their contents. Uploads are size/quota-capped and expire automatically.
- **Chat memory & history** — multi-turn context, editable last message, retry on
  errors, and three storage modes per chat: Off (private), Local (this browser), or
  Server (synced to your account), with per-chat move and delete.
- **Personalization** — 17 Norse-named themes (7 light goddesses, 7 dark gods, 3 mixed),
  separate animated background effects, font choice, and border roundness — all synced
  to your account.
- **Privacy-respecting timezone** — Off, Automatic, or Manual; nothing is sent unless
  you opt in.
- **Accounts & admin** — self-registration with admin approval, roles
  (promote/demote/delete with safety guards), and per-role model configuration
  (main/research/vision/coding/embeddings) applied live.
- **Design system** — the whole UI follows the canonical design document
  (`design/silly-chat-design.html`), light and dark, desktop and mobile.
