# Worth knowing

True, checked, and useful — but not a change to the Claude Code setup.
Real tools that don't fit the stack, platform news, techniques, reference
material. Each entry says what was verified and how.

Grouped by who it's most relevant to; an entry can appear more than once.

## Social

### 2. A 55-agent map of a faceless channel — a structure, not a tool
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** @skilltreeos, https://www.instagram.com/p/DhIjEw2CcfV/.
One page showing a single channel as seven departments — Topics (8 agents),
Writing (9), Narration (7), Footage (10), Packaging (6), Release (7), Audience
(8) — over one shared knowledge base holding channel voice, style guide, fact
sources and past winners. The frames add three things the caption does not: each
card is backed by a **named markdown workflow file** (`outlier-finder.md`,
`watch-time-reader.md`, `topic-shortlist.md` are legible), there is a running
**agent log** with per-task states including "waiting for you", and the "Waits
for you" panel says uploads and sponsor deals need an explicit yes.
**Verified:** there is **nothing to verify** — no repo, no product link, no
pricing. It is a lead magnet gated behind a comment. The counters on screen
(24 ideas found, 5 scripts, 312 clips matched, 148 comments answered) are
labelled *illustrative numbers* on the slide itself, so they are not even
presented as real.
**Takeaway.** The diagram is better than its evidence, and its one genuinely
good idea is already the pattern here: a shared knowledge layer under
single-purpose agents, each with its instructions written down in a file rather
than in a prompt. That is what the vendored skills plus the global rules already
are. Nothing to do. It is useful as a picture to show someone who asks what an
agent setup looks like, and as a reminder that "one job per agent, one written
workflow per job" is the part worth copying from any of these maps — not the
agent count, which is the part being sold.
**Relevant to:** social, video, leadership.
---

### Meta's Muse Video 2 is real; the $1.30 and the reference-matching are not what they look like
_From the [2026-12-18](reviews/2026-12-18.md) review._
**Source:** @sanji.chien, https://www.instagram.com/p/DhBxpXURBL5/
**What it actually is.** Muse Video 2 is a real Meta video model and it did land
on Higgsfield in the days before this post. The post's framing around it is
wrong in three specific, checkable ways:
- *"Just an hour ago, Meta dropped its first AI video model."* Meta introduced
  Muse Video alongside Muse Image on **7 July 2026**, as an early preview in
  closed beta. This is version two of a model that is five months old, not a
  first release.
- *"30 credits, which is just $1.30 … per full 30-second video."* Higgsfield's
  own launch post prices Muse Video 2.0 at **1 credit per second as a promotion
  that ends 22 December 2026**; the standard rate in Higgsfield's own access
  guide is **2.75 credits per second**. So the 30-credits-per-30-seconds figure
  is true for four more days and roughly triples after that. Anyone quoting
  $1.30 in January will be wrong by about 3×.
- *"Someone gave it one viral reel as a reference and told it to match that exact
  edit on raw footage."* This is the claim the whole post rests on and it is
  **unverified**. Nothing found describes reference-driven *re-editing of your
  own footage*; the model is described as multi-shot generation with native
  audio and 30-second clips. The post's own screen recording shows a References
  panel beside a prompt box reading "Describe the scene in natural language" —
  that is generation conditioned on a reference, which is not the same job as
  editing footage you shot. The comparison against a $300 human editor therefore
  compares two different jobs.
The Higgsfield MCP connector is real (`mcp.higgsfield.ai/mcp`, OAuth, no API
key). Two caveats worth knowing before anyone costs it out: it requires an
active paid Higgsfield plan, and generations run through the connector **deduct
credits even on plans whose on-site generations are unlimited**. The "connect it
to Claude and it's $1.30" arithmetic quietly assumes neither of those.
**Verified:** Meta's July 2026 Muse Image/Muse Video announcement and the
Higgsfield launch and pricing pages were checked via search; higgsfield.ai
itself could not be opened from this environment (blocked by the session's
network policy), so the credit figures come from Higgsfield's own quoted launch
and access-guide text rather than from a page this run loaded. Flagged as such.
**Takeaway:** the model is real and worth knowing by name when a client asks.
The economics in this post are a four-day promotional window presented as a
permanent price, and the capability that would actually matter to a production
team — hand it a reference edit, get your own rushes cut to match — is the one
part nobody has demonstrated. Don't repeat the $1.30 figure after 22 December.
Re-priced on the revisit queue.
The post also runs a growth stunt alongside it: a brand-new undisclosed account
posting five AI-generated reels a day for seven days, pitched as a "UGC content
factory". That part is not worth copying on a client account. Volume AI
posting with no disclosure is the same authenticity exposure this queue has
rejected before, and it is a worse trade when the account carries a client's
name rather than a creator's.
**Relevant to:** video, social, leadership.
---

### Claude video-editing repo roundups: the useful parts
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Sources:** @getintoai, https://www.instagram.com/p/DgLSyhCE52l/;
@aiagently, https://www.instagram.com/p/DgFuOf9oEWI/
- **What it actually is:** two carousels listing 10 and 15 repos for "turning
  Claude into a video editor". The repo names appear only on screen. About half
  the list is plumbing the harvester and `video-use` already rely on (yt-dlp,
  Whisper, ffmpeg). The rest are agent skills.
- **Verified (GitHub API):**
  - `heygen-com/hyperframes`: **94,151**, Apache-2.0. Already in the manifest.
  - `kajisho5/ffmpeg-skill`: **13,395**, MIT, created 2026-09-03, pushed
    yesterday. 42 FFmpeg tools plus an MCP server.
  - `zhuyansen/awesome-claude-video-skills`: **3,197**, no clear licence. A
    curated list that says it tested 16 tools end to end.
  - `iart-ai/motion-skills`: **2,507**, MIT. 56 motion-graphics skills.
  - `Barty-Bart/motion-graphics`: **1,637**, licence unclear.
  - `kurbaitaev/ghost-editor`: **1,014**, MIT, created 2026-09-24. Turns a
    talking-head take into a reel, with 19 styles.
  - `AgriciDaniel/claude-shorts`: **660**, MIT, last push 2026-07-11 (stale).
    Covered 2026-10-21.
  - `CloudAI-X/threejs-skills`: **4,646**, MIT.
  - `LPengYang/MotionClone`: **652**. An ICLR 2025 research repo, not an agent
    skill. `Bujiazi/MotionClone` redirects to it.
  - `mattypark/Motion-graphics-skill`: 187, no licence.
  - `ychol-kr/claude-ffmpeg-skill` and `impertio-studio/threejs-claude-skill-package`:
    **404**. The second carousel lists repos that do not exist.
- **Takeaway:** `video-use` (installed) and `hyperframes` (manifest) already
  cover editing and HTML-to-video. If the video team wants one more skill to
  try, `ghost-editor` is the most targeted one, built for talking-head reels.
  The awesome list is the better place to browse than either carousel. Nothing
  here earns a manifest slot without a reason `video-use` can't meet.
- **Relevant to:** video, social.

### Outlier scoring: rank a reel against its own account's baseline
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Source:** @paulaimarketing, https://www.instagram.com/p/DgQ7sh0BZVN/
- **What it actually is:** a "Content Format Radar" skill, gated behind a
  comment. It reads a niche's top accounts through a tool called "Pozy", scores
  each reel against that account's usual views (2× = winner, 5× = breakout), and
  maps unused formats. The post also gives the same tip it carries on screen:
  copy the small account's breakout, not the famous one's.
- **Verified:** **No** for the tool. Neither the skill nor "Pozy" turned up on
  GitHub or the web. Instagram trial reels are real, and several posting MCPs
  (Postiz, Zernio, ReelDrop) expose them. The scoring method is just arithmetic
  and is sound.
- **Takeaway:** the idea is worth stealing, the tool is not: score views
  relative to the account's own median, not in absolute terms. Any social
  analytics export can do it. Don't chase the gated skill.
- **Relevant to:** social, editorial.

### Hypit: the repo exists now (correcting 2026-09-30)
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Source:** @haneefbuilds.ai, https://www.instagram.com/p/De0xibcTMkE/
- **What it actually is:** a Claude Code / Codex skill plus CLI. It describes a
  video as "SVML", a markup where captions, B-roll and effects are anchored to
  words instead of timestamps, and renders it. The post leads with "clone any
  viral reel and swap the host". The README makes the same pitch, but it also
  says you can start from templates or a plain description instead.
- **Verified:** `hypit-ai/hypit` has 25,370 stars, created 2026-07-29, last push
  2026-10-24. Its licence is "Apache-2.0 with conditions", which GitHub can't
  classify (NOASSERTION). The 2026-09-30 review called it unverifiable because
  no matching repo turned up at the time. That was wrong, or the repo was renamed
  since then. It is real. Not scanned, because it isn't a candidate.
- **Takeaway:** don't install it yet. `hyperframes` is already in the manifest
  and covers code-rendered video. Cloning another creator's working reel and
  swapping in a new face or host carries copyright and likeness risk for client
  work. The word-anchored timing idea is the interesting part. Look again if the
  licence becomes standard and someone has a template-first use for it.
- **Relevant to:** video, social.

### "Free twin of your paid software" listicles (four posts)
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Sources:** @lukegarvai, https://www.instagram.com/p/De29OvIID8C/;
@think_macro_, https://www.instagram.com/p/DezCrecDDSm/;
@sahni.ai, https://www.instagram.com/p/DesPQv5Ao2_/;
@replace.so, https://www.tiktok.com/@replace.so/video/7698835284540116257
- **What it actually is:** four self-hosted SaaS-replacement lists. The repos
  are real, but most were already listed on 2026-10-16 and 2026-10-21. "Paste
  any link into Claude and it will set it up for you" skips over the hosting,
  backups and security patching you then own.
- **Verified (GitHub API):** Documenso 15,546 (AGPL-3.0); Stirling-PDF 94,889;
  Umami 39,643 (MIT); Ghost 55,598 (MIT); AppFlowy 77,718 (AGPL-3.0); listmonk
  23,951 (AGPL-3.0); Formbricks 13,143; WeKnora (Tencent) 35,308; OpenWhispr
  9,892 (MIT); OpenProject 16,623 (GPL-3.0); Chatwoot 38,184; Cap 23,688;
  Coolify 63,731 (Apache-2.0); FluidVoice 12,442 (GPL-3.0); Omnara 3,233
  (Apache-2.0); `marclou/mailcheap` 1,396; `oneglanse/oneglanse` 231;
  `ansvisor/ansvisor` 161. `calcom/cal.com` now redirects to `calcom/cal.diy`
  (49,305). Several licences are non-standard (NOASSERTION), so read them before
  self-hosting for a client. The @sahni.ai list also includes Supabase (already
  the stack), Maxun (judged 2026-08-19), OpenHands, Langflow, Dify, Open WebUI,
  Browser Use and Crawl4AI. The built-in browser and `playwright-cli` already
  cover browser automation.
- **Takeaway:** nothing to install. Oneglanse and Ansvisor track how a brand
  appears in ChatGPT, Perplexity and Google AI Overviews. That fits AEO
  reporting, but both are under 250 stars, so watch them rather than adopt.
  Umami is the light cookie-free analytics option if a client site wants to drop
  the consent banner (Plausible was noted earlier for the same reason).
- **Relevant to:** editorial, social, leadership.

### Claude Shorts: long-form to short-form clip skill
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @brennanwells__, https://www.instagram.com/p/Deidr7QOet0/
- **What it actually is:** a Claude Code skill with a 10-step pipeline. It
  transcribes the video with faster-whisper, scores 8–12 candidate segments on
  hook, coherence, emotion, value density and payoff, then renders them in
  Remotion with three caption styles. It handles cursor-tracked crops for
  screen recordings and snaps cuts to sentence boundaries. The post describes
  it accurately.
- **Verified:** `AgriciDaniel/claude-shorts` has 233 stars, MIT, created
  2026-02-16, last push 2026-07-11. Its README is on screen in every frame.
- **Takeaway:** `video-use` already cuts, captions and grades by conversation,
  and `video-analyse` handles review. The new part is automatic clip *scoring*
  across a long recording. That is worth a look if the video team starts
  repurposing podcasts or webinars at volume. It's a low-star project from the
  same author whose ads skill failed the scan today, so scan it before anyone
  tries it.
- **Relevant to:** video, social.

### Self-hosted replacements for paid SaaS: three listicles, mostly old news
_From the [2026-10-16](reviews/2026-10-16.md) review._
@sahni.ai, https://www.instagram.com/p/DefPF6EgRwL/ ·
@cooper.simson, https://www.instagram.com/p/DedgBMVMtQS/ ·
@replace.so, https://www.tiktok.com/@replace.so/video/7690206094936902944
- **What it actually is:** three lists of open-source tools, each pitched as
  "kills a paid app". All the names appear only on screen.
  - **List 1:** Cobalt, SearXNG, Reactive Resume, changedetection.io,
    Suwayomi, LibreTranslate, gallery-dl, ArchiveBox, LocalSend and
    Vaultwarden.
  - **List 2:** Penpot, Plane, Twenty, Voicebox, Chatwoot, Cap, Documenso,
    Listmonk and InvokeAI.
  - **List 3:** Anydoc, OpenWorker, img2threejs, an agent CRM, HydraDB, Graft,
    an agent video editor, open-kritt and Echo-Music.
- **Verified (most of them):** LocalSend **94,476**, Vaultwarden **69,111**,
  cobalt **45,009** (last push 2026-04-06), SearXNG **38,445**,
  changedetection.io **35,038**, ArchiveBox **28,787**, gallery-dl **20,106**,
  LibreTranslate **17,085**, Suwayomi-Server **7,883**,
  `andrewyng/openworker` **18,537**, `img2threejs/img2threejs` **18,192**,
  `hydra-db/hydradb` **13,031** (AGPL-3.0), `trycompai/crm` **11,335**,
  `Kritt-ai/open-kritt` **2,292**. I couldn't find an original Graft repo, only
  forks that name `trailhq/Graft`. Echo-Music and the agent video editor
  couldn't be matched to a repo. Penpot, Plane, Twenty, Voicebox and Cap were
  judged in earlier reviews. Anydoc was judged on 2026-10-14.
- **Takeaway:**
  - changedetection.io is the practical one for agency use: competitor-page and
    pricing-page monitoring without a paid tool.
  - LocalSend is a useful AirDrop substitute across Windows and Android.
  - **Avoid** the downloaders (Cobalt, gallery-dl) and Echo-Music. Pulling other
    creators' content without watermarks, or running an ad-free YouTube Music
    client, breaches platform terms and risks copyright problems for client
    work.
  - Vaultwarden means self-hosting a password vault, which is a security job,
    not a weekend install.
- **Relevant to:** leadership, social.

### Instagram trial reels — post variants privately, promote the winner
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@molllieeloise, https://www.instagram.com/p/DcgJcxlmTkM/
- **What it actually is:** a 5-step method using Instagram's trial-reels
  feature, which shows a reel only to non-followers first.
- **Verified:** the feature is real and the post's own analytics screenshots
  back the method. Not a tool, so there was nothing to check on GitHub.
- **Takeaway:** this is a free A/B test for hooks on an account you don't want
  to clutter. Run variants as trials, read the non-follower retention, then
  publish the winner properly.
- **Relevant to:** social.

### Landing-page swipe file, by funnel type
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@gurnoorsinghofficial, https://www.instagram.com/p/DeBasJgT4Qc/
- **What it actually is:** a table of brands worth studying per page type —
  quiz funnels, advertorials, subscription.
- **Verified:** the brands are all real and their pages are public. No claim to check.
- **Takeaway:** keep it as reference next to the `cro` skill. It's a shortcut to
  "show me a good version of this page type" when starting client work.
- **Relevant to:** design, social.

### Recordly — screen recordings that look professionally edited
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@jessautomates_, https://www.instagram.com/p/DeU-fc7jbk3/
- **What it actually is:** a desktop app (macOS/Windows/Linux) in the same
  category as Screen Studio, which is ~$29/mo.
- **Verified:** `webadderallorg/Recordly` — **33,584 stars**, pushed
  2026-10-10. GitHub API reports the licence as `NOASSERTION` while the
  README badge in-frame says AGPL-3.0, so the licence is unclear.
- **Takeaway:** worth a look for tutorial and product-demo recordings. It's a
  desktop app, so it doesn't belong in `skills.json` and isn't a Claude change.
  Resolve the licence before using it on client deliverables.
- **Relevant to:** video, social.

### MatrAIx — simulated-persona product testing
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@chatgptricks, https://www.instagram.com/p/DcrWGiNnTNK/
- **What it actually is:** research on 8.3 billion simulated user personas for
  testing products.
- **Verified:** research news; no repo to check.
- **Takeaway:** interesting as research, but simulated reactions are not
  audience evidence — the same reason the MiroFish posts stay Rejected. Useful
  mainly as a thing to be able to argue against when a client raises it.
- **Relevant to:** social, leadership.

## Video

### `aj47/motion-js` — a 13-day-old renderer benchmarked against one that is installed here
_From the [2027-01-02](reviews/2027-01-02.md) review._
**Source:** @techfren, https://www.instagram.com/p/DhlyF5wh9jV/
(48,032 views / 886 likes at harvest)
**What it actually is.** Motion graphics written as plain JavaScript on a
canvas, rendered to MP4 by headless Chrome, with each frame going from the
canvas straight into Chrome's hardware H.264 encoder via WebCodecs — no
per-frame screenshots and no ffmpeg in the render loop. The repository slug was
on screen and nowhere in the audio: `github.com/aj47/motion-js`.
**Verified.** GitHub search API, 2027-01-02: **46 stars, 2 forks, 4 open issues,
MIT, created 2026-12-20, pushed 2026-12-20**. README read first-party. Its own
benchmark table — three 1080×1920 explainer scenes, 668 frames, median of five
runs on an M1 Pro — gives motion-js **6.9 s (97 fps)**, fframes **8.3 s (81
fps)**, raw JS in Node plus Skia then ffmpeg **12.9 s (52 fps)**, Remotion tuned
**15.5 s (43 fps)** and Remotion at defaults **18.2 s (37 fps)**. The repository
describes itself as *"~2x faster than Remotion"*, which is the tuned comparison
and is the honest version of the reel's "I deleted Remotion".
**The number that matters here is the one not in the table.** The on-screen
chart adds a **HyperFrames = 15.4 s** row. The README's benchmark table has no
HyperFrames row at all. HyperFrames is the only one of these that is actually
installed on Luke's Macs, so the single figure bearing on his stack is the
creator's own, unpublished and unreplicated. It is not repeated here as fact.
**Takeaway.** Nothing to do. Render speed has never been a recorded bottleneck
for the video work, and "faster at the same job" is not a gap. Worth a look
again in a month if the repository is still being pushed to — on the same test
item 31 is being held to. Revisit **2027-02-02**.
**Relevant to:** video, leadership.

### 1. Two different arguments for deleting your scaffolding landed on the same day
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What they actually are.** @agentic.james,
https://www.instagram.com/p/DhJFoKoqr4z/, says he deleted his entire AI video
editing skill pack — naming the editor plugin, Remotion and his templates — fed
one short-form video to a new frontier model with a one-sentence prompt ("edit
this video to extremely high quality"), and got his best output ever on the first
try. His general rule, stated flatly: *when a frontier model comes out, delete
your instructions, delete your skills, just use the raw model.* He attributes it
to the model being post-trained for video and able to sample individual frames
between two timestamps, plus native audio tokens.
Independently, a repo in this run's other listicle makes the same argument in a
serious register: `microsoft/FreeHand`, whose own description is "the bitter
lesson, applied to agent harnesses: preset workflows help weaker models but hold
frontier ones back". It keeps one bash tool and a ~200-word prompt.
**Verified:** the reel, **not at all** — and the frame sheet is why that is a
finding rather than a gap. Twenty frames of a man talking outdoors with a
"DELETE YOUR VIDEO EDITING SKILLS" sticker on every one. No before, no after, no
output, no settings. The claim rests entirely on his say-so. The frame-sampling
and audio-token capabilities he describes belong to a non-Anthropic model and
were not verified from here.
The repo **is** real: `microsoft/FreeHand`, **13,853 stars**, 1,152 forks, 561
open issues, MIT, created 2026-11-17, pushed 2026-12-20 (GitHub search API,
2026-12-21) — note the listicle's on-screen card said 10,230, which was already
stale. The on-screen claim that it beat other coding agents "at 45% lower cost
in Microsoft's paper" is **unverified**: the paper was not opened from this run.
**Takeaway.** The honest position is that this is a real debate with one serious
artefact and one unsupported reel, and that neither is a reason to delete
anything here. The standing rule in the global config already answers it: do not
accept a deletion on "newer models don't need it" grounds, because every rule in
there exists because something broke once. Worth adding: the editing style
sheets were not written to help a weak model edit — they were written because
nothing recorded the approved look, and a better model does not know a client's
typeface. A frontier model with no style sheet produces a competent edit in the
wrong brand, which is the specific failure the style-sheet work was for.
Revisit added for the FreeHand paper, since that is the version of the argument
worth taking seriously.
**Relevant to:** video, leadership.
---

### 2. A 55-agent map of a faceless channel — a structure, not a tool
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** @skilltreeos, https://www.instagram.com/p/DhIjEw2CcfV/.
One page showing a single channel as seven departments — Topics (8 agents),
Writing (9), Narration (7), Footage (10), Packaging (6), Release (7), Audience
(8) — over one shared knowledge base holding channel voice, style guide, fact
sources and past winners. The frames add three things the caption does not: each
card is backed by a **named markdown workflow file** (`outlier-finder.md`,
`watch-time-reader.md`, `topic-shortlist.md` are legible), there is a running
**agent log** with per-task states including "waiting for you", and the "Waits
for you" panel says uploads and sponsor deals need an explicit yes.
**Verified:** there is **nothing to verify** — no repo, no product link, no
pricing. It is a lead magnet gated behind a comment. The counters on screen
(24 ideas found, 5 scripts, 312 clips matched, 148 comments answered) are
labelled *illustrative numbers* on the slide itself, so they are not even
presented as real.
**Takeaway.** The diagram is better than its evidence, and its one genuinely
good idea is already the pattern here: a shared knowledge layer under
single-purpose agents, each with its instructions written down in a file rather
than in a prompt. That is what the vendored skills plus the global rules already
are. Nothing to do. It is useful as a picture to show someone who asks what an
agent setup looks like, and as a reminder that "one job per agent, one written
workflow per job" is the part worth copying from any of these maps — not the
agent count, which is the part being sold.
**Relevant to:** social, video, leadership.
---

### 3. A 3D modelling engine built for agents is growing very fast
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** `wrong-nebula/sculta`, from
https://www.tiktok.com/@your.aimentor/video/7718826843071155487 — a pure-Rust
B-rep 3D modelling engine pitched as an independent alternative to headless
Blender, driven by an agent writing a short script and getting back a model plus
a preview image. Exports GLB, STL and STEP; runs as a CLI or an MCP server.
**Verified:** **34,024 stars**, 2,596 forks, GPL-3.0, created **2026-12-02**,
pushed 2026-12-14 (GitHub search API, 2026-12-21). The post's on-screen card said
18,079 — the real count has roughly doubled in the ten days since. Three weeks
old.
**Takeaway.** Not the stack and no current use: nobody here is producing 3D
assets. Worth knowing for one reason only — "agent writes a few lines, gets a
real asset back" is the pattern that would matter if 3D product renders ever
became a request, and GPL-3.0 plus three weeks of age is a reason to wait
regardless. No action.
**Relevant to:** design, video.
---

### Meta's Muse Video 2 is real; the $1.30 and the reference-matching are not what they look like
_From the [2026-12-18](reviews/2026-12-18.md) review._
**Source:** @sanji.chien, https://www.instagram.com/p/DhBxpXURBL5/
**What it actually is.** Muse Video 2 is a real Meta video model and it did land
on Higgsfield in the days before this post. The post's framing around it is
wrong in three specific, checkable ways:
- *"Just an hour ago, Meta dropped its first AI video model."* Meta introduced
  Muse Video alongside Muse Image on **7 July 2026**, as an early preview in
  closed beta. This is version two of a model that is five months old, not a
  first release.
- *"30 credits, which is just $1.30 … per full 30-second video."* Higgsfield's
  own launch post prices Muse Video 2.0 at **1 credit per second as a promotion
  that ends 22 December 2026**; the standard rate in Higgsfield's own access
  guide is **2.75 credits per second**. So the 30-credits-per-30-seconds figure
  is true for four more days and roughly triples after that. Anyone quoting
  $1.30 in January will be wrong by about 3×.
- *"Someone gave it one viral reel as a reference and told it to match that exact
  edit on raw footage."* This is the claim the whole post rests on and it is
  **unverified**. Nothing found describes reference-driven *re-editing of your
  own footage*; the model is described as multi-shot generation with native
  audio and 30-second clips. The post's own screen recording shows a References
  panel beside a prompt box reading "Describe the scene in natural language" —
  that is generation conditioned on a reference, which is not the same job as
  editing footage you shot. The comparison against a $300 human editor therefore
  compares two different jobs.
The Higgsfield MCP connector is real (`mcp.higgsfield.ai/mcp`, OAuth, no API
key). Two caveats worth knowing before anyone costs it out: it requires an
active paid Higgsfield plan, and generations run through the connector **deduct
credits even on plans whose on-site generations are unlimited**. The "connect it
to Claude and it's $1.30" arithmetic quietly assumes neither of those.
**Verified:** Meta's July 2026 Muse Image/Muse Video announcement and the
Higgsfield launch and pricing pages were checked via search; higgsfield.ai
itself could not be opened from this environment (blocked by the session's
network policy), so the credit figures come from Higgsfield's own quoted launch
and access-guide text rather than from a page this run loaded. Flagged as such.
**Takeaway:** the model is real and worth knowing by name when a client asks.
The economics in this post are a four-day promotional window presented as a
permanent price, and the capability that would actually matter to a production
team — hand it a reference edit, get your own rushes cut to match — is the one
part nobody has demonstrated. Don't repeat the $1.30 figure after 22 December.
Re-priced on the revisit queue.
The post also runs a growth stunt alongside it: a brand-new undisclosed account
posting five AI-generated reels a day for seven days, pitched as a "UGC content
factory". That part is not worth copying on a client account. Volume AI
posting with no disclosure is the same authenticity exposure this queue has
rejected before, and it is a worse trade when the account carries a client's
name rather than a creator's.
**Relevant to:** video, social, leadership.
---

### Claude video-editing repo roundups: the useful parts
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Sources:** @getintoai, https://www.instagram.com/p/DgLSyhCE52l/;
@aiagently, https://www.instagram.com/p/DgFuOf9oEWI/
- **What it actually is:** two carousels listing 10 and 15 repos for "turning
  Claude into a video editor". The repo names appear only on screen. About half
  the list is plumbing the harvester and `video-use` already rely on (yt-dlp,
  Whisper, ffmpeg). The rest are agent skills.
- **Verified (GitHub API):**
  - `heygen-com/hyperframes`: **94,151**, Apache-2.0. Already in the manifest.
  - `kajisho5/ffmpeg-skill`: **13,395**, MIT, created 2026-09-03, pushed
    yesterday. 42 FFmpeg tools plus an MCP server.
  - `zhuyansen/awesome-claude-video-skills`: **3,197**, no clear licence. A
    curated list that says it tested 16 tools end to end.
  - `iart-ai/motion-skills`: **2,507**, MIT. 56 motion-graphics skills.
  - `Barty-Bart/motion-graphics`: **1,637**, licence unclear.
  - `kurbaitaev/ghost-editor`: **1,014**, MIT, created 2026-09-24. Turns a
    talking-head take into a reel, with 19 styles.
  - `AgriciDaniel/claude-shorts`: **660**, MIT, last push 2026-07-11 (stale).
    Covered 2026-10-21.
  - `CloudAI-X/threejs-skills`: **4,646**, MIT.
  - `LPengYang/MotionClone`: **652**. An ICLR 2025 research repo, not an agent
    skill. `Bujiazi/MotionClone` redirects to it.
  - `mattypark/Motion-graphics-skill`: 187, no licence.
  - `ychol-kr/claude-ffmpeg-skill` and `impertio-studio/threejs-claude-skill-package`:
    **404**. The second carousel lists repos that do not exist.
- **Takeaway:** `video-use` (installed) and `hyperframes` (manifest) already
  cover editing and HTML-to-video. If the video team wants one more skill to
  try, `ghost-editor` is the most targeted one, built for talking-head reels.
  The awesome list is the better place to browse than either carousel. Nothing
  here earns a manifest slot without a reason `video-use` can't meet.
- **Relevant to:** video, social.

### Hypit: the repo exists now (correcting 2026-09-30)
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Source:** @haneefbuilds.ai, https://www.instagram.com/p/De0xibcTMkE/
- **What it actually is:** a Claude Code / Codex skill plus CLI. It describes a
  video as "SVML", a markup where captions, B-roll and effects are anchored to
  words instead of timestamps, and renders it. The post leads with "clone any
  viral reel and swap the host". The README makes the same pitch, but it also
  says you can start from templates or a plain description instead.
- **Verified:** `hypit-ai/hypit` has 25,370 stars, created 2026-07-29, last push
  2026-10-24. Its licence is "Apache-2.0 with conditions", which GitHub can't
  classify (NOASSERTION). The 2026-09-30 review called it unverifiable because
  no matching repo turned up at the time. That was wrong, or the repo was renamed
  since then. It is real. Not scanned, because it isn't a candidate.
- **Takeaway:** don't install it yet. `hyperframes` is already in the manifest
  and covers code-rendered video. Cloning another creator's working reel and
  swapping in a new face or host carries copyright and likeness risk for client
  work. The word-anchored timing idea is the interesting part. Look again if the
  licence becomes standard and someone has a template-first use for it.
- **Relevant to:** video, social.

### Claude Shorts: long-form to short-form clip skill
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @brennanwells__, https://www.instagram.com/p/Deidr7QOet0/
- **What it actually is:** a Claude Code skill with a 10-step pipeline. It
  transcribes the video with faster-whisper, scores 8–12 candidate segments on
  hook, coherence, emotion, value density and payoff, then renders them in
  Remotion with three caption styles. It handles cursor-tracked crops for
  screen recordings and snaps cuts to sentence boundaries. The post describes
  it accurately.
- **Verified:** `AgriciDaniel/claude-shorts` has 233 stars, MIT, created
  2026-02-16, last push 2026-07-11. Its README is on screen in every frame.
- **Takeaway:** `video-use` already cuts, captions and grades by conversation,
  and `video-analyse` handles review. The new part is automatic clip *scoring*
  across a long recording. That is worth a look if the video team starts
  repurposing podcasts or webinars at volume. It's a low-star project from the
  same author whose ads skill failed the scan today, so scan it before anyone
  tries it.
- **Relevant to:** video, social.

### CLI-Anything: gives agents a text interface to desktop apps
_From the [2026-10-16](reviews/2026-10-16.md) review._
@buildwithneej, https://www.instagram.com/p/Dd9NdbFxJLo/
- **What it actually is:** `HKUDS/CLI-Anything` generates a command-line wrapper
  for a desktop app, so an agent can drive it. It includes a hub of ready-made
  wrappers such as OBS, GIMP, Blender, LibreOffice and Audacity. The real app
  still has to be installed, and generating a new wrapper works best on
  open-source apps.
- **Verified:** **53,064 stars**, Apache-2.0, created 2026-03-08, pushed
  2026-09-22. The post's claim of "79 ready-made CLIs" was not counted.
- **Takeaway:** it's not for the web stack, so it doesn't go in the manifest.
  It's the right shape if someone wants an agent to batch-process in Blender,
  GIMP or Audacity. Scan any wrapper before running it, because the wrappers
  execute app commands.
- **Relevant to:** video, design.

### Recordly — screen recordings that look professionally edited
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@jessautomates_, https://www.instagram.com/p/DeU-fc7jbk3/
- **What it actually is:** a desktop app (macOS/Windows/Linux) in the same
  category as Screen Studio, which is ~$29/mo.
- **Verified:** `webadderallorg/Recordly` — **33,584 stars**, pushed
  2026-10-10. GitHub API reports the licence as `NOASSERTION` while the
  README badge in-frame says AGPL-3.0, so the licence is unclear.
- **Takeaway:** worth a look for tutorial and product-demo recordings. It's a
  desktop app, so it doesn't belong in `skills.json` and isn't a Claude change.
  Resolve the licence before using it on client deliverables.
- **Relevant to:** video, social.

### GPU-bound video generation: DiffSynth-Studio and EchoMimic
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@ty.prompts.ai, https://www.tiktok.com/@ty.prompts.ai/video/7671695716271557902/
- **What it actually is:** `modelscope/DiffSynth-Studio` (reference image +
  driving video → character animation) and `antgroup/echomimic` (portrait +
  audio → talking face).
- **Verified:** DiffSynth-Studio **13,230 stars**, Apache-2.0, pushed
  2026-10-13 — very active. EchoMimic **4,316 stars**, Apache-2.0, last pushed
  **2026-04-07** — six months stale.
- **Takeaway:** both need a real GPU and multi-GB downloads, so neither is a
  drop-in. DiffSynth is the one to watch; EchoMimic looks abandoned. Worth
  knowing the open-weight versions of these exist before paying for an avatar
  tool.
- **Relevant to:** video.

### OpenMontage — agent-driven video editing, overlapping what's installed
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@valeridoesai, https://www.instagram.com/p/Dct6Op3n6Zd/
- **What it actually is:** `calesthio/OpenMontage`, pitched as letting any
  coding agent shoot, cut and export video.
- **Verified:** reported at 59,333 stars and AGPL-3.0 when reviewed 2026-09-16.
  Not re-checked today.
- **Takeaway:** overlaps `video-use`, which is already installed, and AGPL plus
  a ~700-skill footprint is a lot of surface. Worth knowing as the fallback if
  `video-use` ever falls short — not worth running both.
- **Relevant to:** video.

### anything2explainer — topic to narrated explainer video
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@kevbuildsapps, https://www.instagram.com/p/DdP6PGOCSQj/
- **What it actually is:** `Vincentwei1021/anything2explainer`, from the same
  author as `video-shotcraft` (which is in the manifest).
- **Verified:** 1,418 stars, created 2026-09-08, licence `NOASSERTION` at review
  time. Not re-checked today.
- **Takeaway:** it was eight days old when reviewed, which is why it wasn't
  recommended. Same author has shipped something that held up before, so it's
  worth re-checking now that a month has passed.
- **Relevant to:** video.

## Editorial

### Broken-link building through a Claude SEO connector
_From the [2026-12-06](reviews/2026-12-06.md) review._
**Source:** @paulaimarketing, https://www.instagram.com/p/DgbOqyOs_Z5/
- **What it actually is:** broken-link building, a long-standing SEO tactic,
  packaged as "Claude can hack your competitor's backlinks". You find the
  roundup pages that link to a competitor, look for dead links, rebuild the
  dead page's content from the Internet Archive, and pitch the author. The
  third "hunt" also works: a company on a list has shut down but its domain
  still resolves, so link checkers report it as fine. The "SEO connector" sits
  behind a comment gate. The frames show the claude.ai connector directory
  filtered by "SEO", listing **Ahrefs** (Connector) and **Distribb** (Skill and
  Connector). The video never says which one it uses.
- **Verified:** partially. The connector screen is real UI. The Pew link-rot
  figure ("1 in 4 news pages") is shown as a 2024 study, and that matches Pew's
  published link-rot research. I did not test either connector, and the
  on-screen numbers are marked "Values illustrative".
- **Takeaway:** a reasonable workflow for client SEO or for the agency's own
  site. The installed `seo-audit` and `ai-seo` skills cover auditing, not
  backlink prospecting, so the connector would be the missing data source.
  Ahrefs needs a paid Ahrefs account. The post's "never ask for the link" line
  is outreach etiquette, not a trick. The email still has to come from a real
  person with the replacement content ready. Bulk automated outreach would
  fall under the Spam Act.
- **Relevant to:** editorial, sales.
- **Side note:** the `openseo` plugin, recorded as installed on 2026-10-13, no
  longer appears in the plugin registry or cache. It may have been removed on
  purpose.

### Outlier scoring: rank a reel against its own account's baseline
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Source:** @paulaimarketing, https://www.instagram.com/p/DgQ7sh0BZVN/
- **What it actually is:** a "Content Format Radar" skill, gated behind a
  comment. It reads a niche's top accounts through a tool called "Pozy", scores
  each reel against that account's usual views (2× = winner, 5× = breakout), and
  maps unused formats. The post also gives the same tip it carries on screen:
  copy the small account's breakout, not the famous one's.
- **Verified:** **No** for the tool. Neither the skill nor "Pozy" turned up on
  GitHub or the web. Instagram trial reels are real, and several posting MCPs
  (Postiz, Zernio, ReelDrop) expose them. The scoring method is just arithmetic
  and is sound.
- **Takeaway:** the idea is worth stealing, the tool is not: score views
  relative to the account's own median, not in absolute terms. Any social
  analytics export can do it. Don't chase the gated skill.
- **Relevant to:** social, editorial.

### "Free twin of your paid software" listicles (four posts)
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Sources:** @lukegarvai, https://www.instagram.com/p/De29OvIID8C/;
@think_macro_, https://www.instagram.com/p/DezCrecDDSm/;
@sahni.ai, https://www.instagram.com/p/DesPQv5Ao2_/;
@replace.so, https://www.tiktok.com/@replace.so/video/7698835284540116257
- **What it actually is:** four self-hosted SaaS-replacement lists. The repos
  are real, but most were already listed on 2026-10-16 and 2026-10-21. "Paste
  any link into Claude and it will set it up for you" skips over the hosting,
  backups and security patching you then own.
- **Verified (GitHub API):** Documenso 15,546 (AGPL-3.0); Stirling-PDF 94,889;
  Umami 39,643 (MIT); Ghost 55,598 (MIT); AppFlowy 77,718 (AGPL-3.0); listmonk
  23,951 (AGPL-3.0); Formbricks 13,143; WeKnora (Tencent) 35,308; OpenWhispr
  9,892 (MIT); OpenProject 16,623 (GPL-3.0); Chatwoot 38,184; Cap 23,688;
  Coolify 63,731 (Apache-2.0); FluidVoice 12,442 (GPL-3.0); Omnara 3,233
  (Apache-2.0); `marclou/mailcheap` 1,396; `oneglanse/oneglanse` 231;
  `ansvisor/ansvisor` 161. `calcom/cal.com` now redirects to `calcom/cal.diy`
  (49,305). Several licences are non-standard (NOASSERTION), so read them before
  self-hosting for a client. The @sahni.ai list also includes Supabase (already
  the stack), Maxun (judged 2026-08-19), OpenHands, Langflow, Dify, Open WebUI,
  Browser Use and Crawl4AI. The built-in browser and `playwright-cli` already
  cover browser automation.
- **Takeaway:** nothing to install. Oneglanse and Ansvisor track how a brand
  appears in ChatGPT, Perplexity and Google AI Overviews. That fits AEO
  reporting, but both are under 250 stars, so watch them rather than adopt.
  Umami is the light cookie-free analytics option if a client site wants to drop
  the consent banner (Plausible was noted earlier for the same reason).
- **Relevant to:** editorial, social, leadership.

### Local inference is genuinely viable on consumer hardware
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@mattrwolfe, https://www.tiktok.com/@mattrwolfe/video/7678329956136520973/
- **What it actually is:** LM Studio running Qwen3-8B/27B, with LM Studio
  warning before download whether a model fits your machine.
- **Verified:** both are well known and real; the transcript names them
  explicitly, so no frame-reading was needed.
- **Takeaway:** the "will this run?" check removes most of the pain of trying
  local models. Relevant if anything ever needs to run without sending content
  to an API — otherwise there's no reason to move off the hosted models.
- **Relevant to:** editorial, leadership.

### Running an LLM locally with Ollama
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@codecraftman_, https://www.instagram.com/p/DcDCPatMLz5/
- **What it actually is:** an explainer on Ollama for running open-weight models
  on your own machine.
- **Verified:** Ollama is real and well known. The post's audio is unrelated
  song lyrics, so the caption is the only content.
- **Takeaway:** no specifics worth acting on, but it pairs with the LM Studio
  post above as the two standard entry points to local inference. Keep one, not
  both.
- **Relevant to:** editorial.

## Design

### 3. A 3D modelling engine built for agents is growing very fast
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** `wrong-nebula/sculta`, from
https://www.tiktok.com/@your.aimentor/video/7718826843071155487 — a pure-Rust
B-rep 3D modelling engine pitched as an independent alternative to headless
Blender, driven by an agent writing a short script and getting back a model plus
a preview image. Exports GLB, STL and STEP; runs as a CLI or an MCP server.
**Verified:** **34,024 stars**, 2,596 forks, GPL-3.0, created **2026-12-02**,
pushed 2026-12-14 (GitHub search API, 2026-12-21). The post's on-screen card said
18,079 — the real count has roughly doubled in the ten days since. Three weeks
old.
**Takeaway.** Not the stack and no current use: nobody here is producing 3D
assets. Worth knowing for one reason only — "agent writes a few lines, gets a
real asset back" is the pattern that would matter if 3D product renders ever
became a request, and GPL-3.0 plus three weeks of age is a reason to wait
regardless. No action.
**Relevant to:** design, video.
---

### Gemini 4 Neon is real, but "beats Opus 5.5" is anecdote
_From the [2026-12-07](reviews/2026-12-07.md) review._
**Source:** @chatgptricks, https://www.instagram.com/p/Dgm2TRrm3C-/
- **What it actually is:** a carousel with no audio ("swipe for 14 examples")
  showing demos people built with Google's Gemini 4 Neon: an ASCII voxel game,
  a Three.js papercraft scroll, a globe showing undersea-cable rerouting, a
  Blender scene. The caption says developers claim it outperforms Claude Opus
  5.5 at coding, citing "OpenRouter, developer reports".
- **Verified (OpenRouter API):** `google/gemini-4-neon` is listed, added
  2026-11-18, with a 1,048,576-token context, $3 per million input tokens and
  $15 per million output. Siblings `gemini-4-hydrogen`, `-carbon` and `-argon`
  are listed too.
  **Not verified:** the claim that it outperforms Opus 5.5. The post gives no
  benchmark, only cherry-picked single-prompt demos. Demos like these show how
  well a model makes visual one-shots, not how it handles multi-file work in an
  existing codebase.
- **Takeaway:** this needs no change. If you want to compare, run one real task
  from an internal tool through it on OpenRouter and judge the diff. Don't
  switch on the strength of a carousel.
- **Relevant to:** leadership, design.

### xtool: build and install iOS apps without Xcode
_From the [2026-10-22](reviews/2026-10-22.md) review._
**Source:** @leo.synthes, https://www.instagram.com/p/DesTTFqNgkm/
- **What it actually is:** a cross-platform Xcode replacement. It builds a
  SwiftPM package into an iOS app, signs it, and installs it on a device from
  the command line, on Linux, Windows (WSL) or macOS. The post frames it as
  "Claude Code can now build entire iPhone apps", which is wrong. Nothing
  changed in Claude Code. xtool is just a CLI, and Claude Code can drive any
  CLI. On a Mac, Claude Code can already drive `xcodebuild` and the iOS
  Simulator the same way, so xtool adds nothing there.
- **Verified:** `xtool-org/xtool` has 13,299 stars, licence MIT, created
  2024-11-17, last push 2026-10-21, not archived. The post's own caveat holds:
  it needs Apple's SDK and an Apple developer account sign-in before it works.
- **Takeaway:** only useful when you want to build iOS apps on a machine
  without Xcode (Linux or Windows). If you're on a Mac, use Xcode or the
  simulator tooling you already have. Nothing to install here, because this
  setup is web-first (Next.js on Vercel) with no native iOS project.
- **Relevant to:** design (quick native prototypes), leadership.

### Self-hostable open-source swaps for paid tools
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Sources:** @aitechorigin, https://www.instagram.com/p/DesBIZHIC8S/;
@sebastianhardy_, https://www.instagram.com/p/DeowQQujtBn/
- **What it actually is:** two "replace your subscriptions" carousels. The
  first lists Langflow, Browser Use, Open WebUI, Supabase, Stirling PDF, Dify,
  Coolify, Crawl4AI, Maxun and OpenHands. The second lists "clones" of paid
  apps: Inbox Zero (Superhuman), Open Design / "Claude Motion", FigCraft,
  WordCraft/GridCraft/DeckCraft, Helpin (Intercom) and MailCheap (a paid newsletter platform).
  Two slides are news items (Epic's AI-rebuilt launcher), not tools.
- **Verified:** `langflow-ai/langflow` 155,870 (MIT; post said 194K);
  `browser-use/browser-use` 118,669 (MIT; post said 83.5K);
  `elie222/inbox-zero` 12,711 (custom licence); `nexu-io/open-design` 102,811
  (Apache-2.0, already covered by the `design` skill). The rest weren't checked
  one by one because they are general SaaS swaps, not setup changes.
- **Takeaway:** Supabase is already the stack. Stirling PDF is a sensible
  local option when a client PDF shouldn't go to a random web converter. None
  of the others are setup changes.
- **Relevant to:** leadership, design.

### CLI-Anything: gives agents a text interface to desktop apps
_From the [2026-10-16](reviews/2026-10-16.md) review._
@buildwithneej, https://www.instagram.com/p/Dd9NdbFxJLo/
- **What it actually is:** `HKUDS/CLI-Anything` generates a command-line wrapper
  for a desktop app, so an agent can drive it. It includes a hub of ready-made
  wrappers such as OBS, GIMP, Blender, LibreOffice and Audacity. The real app
  still has to be installed, and generating a new wrapper works best on
  open-source apps.
- **Verified:** **53,064 stars**, Apache-2.0, created 2026-03-08, pushed
  2026-09-22. The post's claim of "79 ready-made CLIs" was not counted.
- **Takeaway:** it's not for the web stack, so it doesn't go in the manifest.
  It's the right shape if someone wants an agent to batch-process in Blender,
  GIMP or Audacity. Scan any wrapper before running it, because the wrappers
  execute app commands.
- **Relevant to:** video, design.

### Landing-page swipe file, by funnel type
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@gurnoorsinghofficial, https://www.instagram.com/p/DeBasJgT4Qc/
- **What it actually is:** a table of brands worth studying per page type —
  quiz funnels, advertorials, subscription.
- **Verified:** the brands are all real and their pages are public. No claim to check.
- **Takeaway:** keep it as reference next to the `cro` skill. It's a shortcut to
  "show me a good version of this page type" when starting client work.
- **Relevant to:** design, social.

### Duolingo's churn instrumentation, from a decompiled APK
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@ayoships, https://www.instagram.com/p/DeUlQTQxv5O/
- **What it actually is:** a teardown showing a `churn` package and network
  fingerprinting in the Android app.
- **Verified:** not independently verified — it rests on the creator's own
  decompile. Treat the specifics as unconfirmed.
- **Takeaway:** the interesting part is the design pattern, not the code:
  retention logic keyed on signals the user never sees. Useful framing for
  client app retention work; don't repeat the specific claims as fact.
- **Relevant to:** design, leadership.

### Nine self-hosted apps that replace paid subscriptions
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@evolvingfrontier, https://www.instagram.com/p/DdUoIYfEzfV/
- **What it actually is:** Stirling-PDF, AppFlowy, Penpot, Immich, Handy, Plane,
  Cap, NocoDB, n8n.
- **Verified:** all nine were checked on the GitHub API on 2026-10-06 and every
  one was real and recently pushed. Spot-re-checked 2026-10-13: Immich
  **116,134** (AGPL-3.0), n8n **207,187**.
- **Takeaway:** the honest ones here are Penpot (design handoff), NocoDB
  (spreadsheet-as-database) and n8n (automation, already in the stack
  conversation). Each is a server to run and maintain, so the saving is real
  only if someone owns the ops. Not a Claude change.
- **Relevant to:** design, leadership.

## Sales

### Broken-link building through a Claude SEO connector
_From the [2026-12-06](reviews/2026-12-06.md) review._
**Source:** @paulaimarketing, https://www.instagram.com/p/DgbOqyOs_Z5/
- **What it actually is:** broken-link building, a long-standing SEO tactic,
  packaged as "Claude can hack your competitor's backlinks". You find the
  roundup pages that link to a competitor, look for dead links, rebuild the
  dead page's content from the Internet Archive, and pitch the author. The
  third "hunt" also works: a company on a list has shut down but its domain
  still resolves, so link checkers report it as fine. The "SEO connector" sits
  behind a comment gate. The frames show the claude.ai connector directory
  filtered by "SEO", listing **Ahrefs** (Connector) and **Distribb** (Skill and
  Connector). The video never says which one it uses.
- **Verified:** partially. The connector screen is real UI. The Pew link-rot
  figure ("1 in 4 news pages") is shown as a 2024 study, and that matches Pew's
  published link-rot research. I did not test either connector, and the
  on-screen numbers are marked "Values illustrative".
- **Takeaway:** a reasonable workflow for client SEO or for the agency's own
  site. The installed `seo-audit` and `ai-seo` skills cover auditing, not
  backlink prospecting, so the connector would be the missing data source.
  Ahrefs needs a paid Ahrefs account. The post's "never ask for the link" line
  is outreach etiquette, not a trick. The email still has to come from a real
  person with the replacement content ready. Bulk automated outreach would
  fall under the Spam Act.
- **Relevant to:** editorial, sales.
- **Side note:** the `openseo` plugin, recorded as installed on 2026-10-13, no
  longer appears in the plugin registry or cache. It may have been removed on
  purpose.

### Eight layers around a model
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Source:** @virex.explains, https://www.instagram.com/p/DfCi2s4zNno/
- **What it actually is:** the argument that "our own AI" is prompt, RAG, tools,
  access, guardrails, cache, router and observability — each added after
  something broke.
- **Verified:** no tool, nothing to check. It is a framing.
- **Takeaway:** useful vocabulary for a client conversation about why "just use
  an API" underestimates the work. Pairs with the agentic-marketing-department
  framing logged 2026-10-13.
- **Relevant to:** sales, leadership.

### The "$15k agentic marketing department" architecture
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@structurewebworks, https://www.tiktok.com/@structurewebworks/video/7673353459688574226/
- **What it actually is:** a described pipeline — intelligence finds the angle,
  strategy plans and budgets, production builds assets, distribution pushes to paid.
- **Verified:** no tool named, so nothing to verify. The $15k is a sales anchor.
- **Takeaway:** the framing is the value: it runs the existing stack rather than
  replacing it. Useful vocabulary for explaining agentic workflows to a client
  without promising software that doesn't exist.
- **Relevant to:** sales, leadership.

### Twenty CRM self-hosted, instead of GoHighLevel
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@alexanderaeswan, https://www.instagram.com/p/Dcscr7oTRkI/
- **What it actually is:** a swap from a hosted CRM to self-hosted Twenty on AWS.
- **Verified:** not verified — no repo was checked at review time.
- **Takeaway:** the creator's own conclusion is "probably not worth it for most
  people", which is the useful part. Worth knowing the open CRM option exists;
  the ops cost is the reason it usually loses.
- **Relevant to:** sales, leadership.

## Leadership

### `aj47/motion-js` — a 13-day-old renderer benchmarked against one that is installed here
_From the [2027-01-02](reviews/2027-01-02.md) review._
**Source:** @techfren, https://www.instagram.com/p/DhlyF5wh9jV/
(48,032 views / 886 likes at harvest)
**What it actually is.** Motion graphics written as plain JavaScript on a
canvas, rendered to MP4 by headless Chrome, with each frame going from the
canvas straight into Chrome's hardware H.264 encoder via WebCodecs — no
per-frame screenshots and no ffmpeg in the render loop. The repository slug was
on screen and nowhere in the audio: `github.com/aj47/motion-js`.
**Verified.** GitHub search API, 2027-01-02: **46 stars, 2 forks, 4 open issues,
MIT, created 2026-12-20, pushed 2026-12-20**. README read first-party. Its own
benchmark table — three 1080×1920 explainer scenes, 668 frames, median of five
runs on an M1 Pro — gives motion-js **6.9 s (97 fps)**, fframes **8.3 s (81
fps)**, raw JS in Node plus Skia then ffmpeg **12.9 s (52 fps)**, Remotion tuned
**15.5 s (43 fps)** and Remotion at defaults **18.2 s (37 fps)**. The repository
describes itself as *"~2x faster than Remotion"*, which is the tuned comparison
and is the honest version of the reel's "I deleted Remotion".
**The number that matters here is the one not in the table.** The on-screen
chart adds a **HyperFrames = 15.4 s** row. The README's benchmark table has no
HyperFrames row at all. HyperFrames is the only one of these that is actually
installed on Luke's Macs, so the single figure bearing on his stack is the
creator's own, unpublished and unreplicated. It is not repeated here as fact.
**Takeaway.** Nothing to do. Render speed has never been a recorded bottleneck
for the video work, and "faster at the same job" is not a gap. Worth a look
again in a month if the repository is still being pushed to — on the same test
item 31 is being held to. Revisit **2027-02-02**.
**Relevant to:** video, leadership.

### `simplexai-labs/linger` — real, and not what the post says it is
_From the [2027-01-02](reviews/2027-01-02.md) review._
**Source:** @leonyxai, https://www.instagram.com/p/DgJFeG2xdHc/ — the same post
as item 34 above, recorded here because the corrections are worth having on file
whether or not the rule gets written.
**What it actually is.** A local personal-agent desktop app plus its own MoE
inference engine. No repository slug appears anywhere in the reel — the whole
post is a screen recording of other people's X posts — so it was identified by
name and confirmed against the project's own homepage link.
**Verified.** GitHub search API, 2027-01-02: `simplexai-labs/linger` — **7,652
stars, 644 forks, 162 open issues, created 2026-11-10, pushed 2027-01-01**,
licence reported as **NOASSERTION**, i.e. not a standard OSI licence. Its engine
`simplexai-labs/PolyStrata` — **3,397 stars, created 2026-10-06, pushed
2027-01-01**. README and `LICENSE` read first-party.
**Three corrections, all from the project's own files.**
1. **"Free and open source" is not the whole licence.** `LICENSE` is a
   *modified* Apache 2.0. Commercial use by a company for its own work is
   explicitly allowed. What is not: offering it to third parties as a hosted or
   managed service without a written commercial licence, and removing or
   modifying the logo or copyright in its console. For an agency that might
   otherwise think about running something like this for a client, those are the
   two conditions that matter, and neither is visible from the repository badge.
2. **"125B model on a 12 GB GPU" omits the requirement that decides it.** The
   README's own wording: the 125B model "runs on a **12 GB card with 64 GB of
   RAM**", because the engine keeps the busiest experts on the GPU and the rest
   in RAM or on SSD. The quoted result is 45.5 tokens/second on a 12 GB RTX
   3060. The reel names the 12 GB card and never mentions the 64 GB.
3. **"One of DeepSeek's earliest researchers" is unverified.** The README names
   no such provenance; nothing first-party was found that confirms or denies it.
   It is not repeated here as fact and nothing below depends on it.
**On the performance tables.** The README carries a large set of tokens/second
figures and a "SimplexAI score" scale placing some local configurations near
named cloud models. Every one of those is the vendor's own benchmark of its own
product, unreplicated by anyone. None is repeated here as a number to rely on.
**Takeaway.** Nothing to install, and not only because a cloud run cannot scan
it. It is a desktop agent that reads mail, calendar and chat, drives desktop
applications, and by its own description borrows a signed-in browser — the same
privilege question as the three tools already held until **2027-01-18**. It has
been added to that row as a fourth instance and will be judged with them.
`scan: pending — cloud run, needs skillspector on Luke's Mac`.
**Relevant to:** leadership, leadership.
---

### 1. A local model becomes an agent through a harness, and the harness in this post is a 130,000-star one with a first-party Ollama command
_From the [2027-01-01](reviews/2027-01-01.md) review._
**Source:** @mar_antaya, https://www.instagram.com/p/DhlWn-vBCL0/
**Genre rule 3** (local-model explainers — now eight instances, zero yield)
covers the local-model half of this post: nothing here runs a local model, no
requirement has appeared that content must not leave the machine, and the
creator's own result is the best argument against it — a 9-billion-parameter
Qwen build, about **7.6 GB**, produced a buggy race-strategy dashboard she
described on camera as "not very usable" and "like the early versions" of a
frontier model. The rule's escape hatch did not fire.
**What the rule does not cover, and what the frame sheets gave up.** The
transcript never names the thing the post is actually about. Both sheets were
read and the command was recovered from the terminal:
```
ollama list
ollama pull qwen3.5:9b          # ~7.6 GB
mkdir ~/<project>/local-ai-demo
cd    ~/<project>/local-ai-demo
ollama launch pi --model qwen3.5:9b
```
**Verified.** `ollama launch pi` is real and documented first-party at
`docs.ollama.com/integrations/pi`: it installs Pi if it is missing, configures
Ollama as a provider *including web tools* (`@ollama/pi-web-search`, whose
install and updates Ollama then manages), and drops you into an interactive
session. Flags: `--model <name>`, and `--config` to configure without launching.
The docs describe Pi as a "minimal and extensible coding agent" with four core
tools — `read`, `write`, `edit`, `bash` — and everything else arriving as
extensions.
Pi is `earendil-works/pi`, npm `@earendil-works/pi-coding-agent`. GitHub search
API, 2027-01-01: **130,907 stars, 17,078 forks, 333 open issues, MIT, created
2025-08-09, pushed 2026-12-31** — pushed the day it was checked. Its own
description is "AI agent toolkit: unified LLM API, agent loop, TUI, coding agent
CLI". The same organisation publishes 25 repositories, and one of them is worth
naming: **`earendil-works/pi-claude-code`** — "a provider to access a Claude
code subscription via code-code in pi" — 522 stars, 114 forks, MIT, pushed
2026-12-22.
*Not verified:* a third-party article dates built-in Pi support to Ollama 0.17;
the vendor's own X announcement (seen only as a search snippet) describes Pi as
"the coding agent that powers OpenClaw". Neither is repeated as fact.
**Two failures in the reel that are the useful part of it.** The first launch
failed on an out-of-date Node — Pi arrives through npm, so Node is a real
prerequisite the post never states. The second failed with the response
truncated, and the fix was raising Ollama's context length to **32k** and
starting a fresh session. A 4k-default context is a standing trap for any
agent harness driven by Ollama, and this review has logged it once before
(2026-12-21, the rip-gpt post, which contrasted 64k against "Ollama's 4K
default").
**Takeaway.** No change to the setup, and nothing installed — Pi is unscanned
and this run cannot scan. But **Adopt item 4** ("decide whether to standardise
on one coding harness", open since 2026-10-14) has been sitting without a
candidate list, and this supplies the biggest one: a 130k-star MIT harness,
model-agnostic by design, with a one-command path onto Ollama *and* a provider
that drives it from a Claude Code subscription. Item 4 has been updated with
these figures rather than a new item being opened. Item 29 (route the mechanical
half of a task to cheaper models) is the same argument from the other end: Pi
plus a cheap model is one concrete way to do that without a second subscription.
**Relevant to:** leadership.
---

### Five inference engines beating llama.cpp, and the one number the post is honest about
_From the [2026-12-29](reviews/2026-12-29.md) review._
| | |
|---|---|
| Post | https://www.instagram.com/p/DhdnLmcydsa/ (@nazary.ai) |
| Claim | `qwen4_fast`, Basalt, vLLM, SGLang and Strata run the same open-weights 35B MoE model up to 13x faster than llama.cpp, each by changing one thing: speculative drafting, 4-bit math into Blackwell tensor cores, paged chat memory, a shared prompt-prefix tree, and a 11.5 GB repack that fits a 12 GB card |
| Verdict | **Genre rule 3.** True, well-made, and nothing here runs a local model |
**Verified 2026-12-29, GitHub search API.** The engines are real and are not
vapour, which is the only check this genre earns: `Niko1221/Strata` **71,062
stars, 7,978 forks, 2,681 open issues, MIT, created 2026-09-24, pushed
2026-12-25**; `jesdga95/basalt` **10,829 stars, 1,883 forks, 503 open issues,
MIT, created 2026-10-06, pushed 2026-12-29**; `chenwainuo/qwen4_fast` **192
stars, 33 forks, 66 open issues, Apache-2.0, created 2026-12-06, pushed
2026-12-14**. vLLM and SGLang are long-established and vLLM was verified in full
on 2026-12-28 (99,709 stars, Apache-2.0, v0.36.0 on 2026-12-25).
**The throughput figures are NOT verified and are not repeated as fact.** Every
tok/s number in the post is the creator's own benchmark on his own hardware,
published to a personal site; no independent run was found and none was
attempted. They are recorded in the catalogue as the post's claims, not as
measurements.
**The reason it is Worth knowing rather than Rejected** is the caveat the post
volunteers against its own argument: Strata's compact 11.5 GB pack is **not
lossless — its answers match full precision 89% of the time, so roughly one in
ten can differ.** A post in this genre that prices its own trade-off, and closes
on "match the engine to your bottleneck, not a leaderboard", is a better artefact
than the genre's norm. That is a fact about the engine landscape, not an action.
**Where it is filed.** The 2027-01-15 `laya` revisit row is the one place this
could ever matter — it asks what would have to be true before a self-hosted
model is worth testing here, and the answer is still a written-down reason that
content must not leave the machine. Yesterday's run logged that vLLM 0.36.0
removed a technical obstacle (native `/v1/messages`). This adds a second line to
the same row: *if* that reason ever appears, the choice of engine is a
bottleneck question — concurrency, VRAM ceiling, or shared prompt prefixes — and
the compact-pack options buy their speed with accuracy. No requirement, no
action, no first step, so it is not an Adopt.
**Relevant to:** leadership.
---

### A Mac mini answering with the internet unplugged, and the one part of it that is not a local-model post
_From the [2026-12-27](reviews/2026-12-27.md) review._
| | |
|---|---|
| Post | https://www.instagram.com/p/DhYVhwDgpax/ (@samoj97) |
| Claim | "A whole AI can now live inside one Mac mini. Unplug the internet and it keeps on answering... 16 gigs is enough for Gemma 4; 32 gigs is enough for Qwen 4... install an app called Bionic from LM Studio... put Bionic on your iPhone and sign in to the same account on both... a Mac mini uses about four watts." |
| Verdict | **Worth knowing** — genre rule 3. The escape hatch has not fired. |
Genre rule 3 settles the body of this post in one line: local-model explainers
have produced zero actions across six prior sightings, nothing here runs a local
model, and the only thing that would change the maths is a client contract or a
data-handling rule saying content must not leave the machine. No such
requirement exists. The sizing advice, the download sizes and the wattage claim
are therefore not re-verified and are not repeated as fact.
Three corrections are worth recording anyway, because the names are mangled in
the audio and the frame sheet settles them:
- **"Bionic" is real and is LM Studio's own app** — the frames show the name and
  the `lmstudio.ai` link. The iPhone and iPad version shipped **2026-12-22**,
  three days before this reel. It is an agentic app, not just a chat client.
- The models are **Gemma 4 12B** and **Qwen 4 35B**, legible on the slides and
  rendered "Gemma4"/"Quen4" in the transcript. Qwen4-35B-A3B was already
  verified in this queue on 2026-12-23 (35B MoE, 3B active, Apache 2.0), which
  makes the post's otherwise odd "36 GB file, only about 22 GB in memory"
  internally consistent rather than wrong.
- **The phone link is Tailscale.** LM Studio's remote transport, LM Link, is
  built with Tailscale, is end-to-end encrypted and needs no open ports; the
  free tier links up to five devices.
**That last point is the only part of this post rule 3 does not cover**, and it
is deliberately *not* being opened as a new Adopt item. Items 25, 27 and 28 are
all about reaching and using a headless Mac from elsewhere, and this is a third
vendor solving the same transport problem — but Bionic hosts **its own** agent,
not Claude Code, so it is not a substitute for anything in those items. What it
is: independent confirmation that the Tailscale layer item 25 is waiting on is
now table stakes rather than a power-user move, which is an argument for
actioning item 25 and nothing more.
**Relevant to:** leadership.
---

### 1. Two different arguments for deleting your scaffolding landed on the same day
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What they actually are.** @agentic.james,
https://www.instagram.com/p/DhJFoKoqr4z/, says he deleted his entire AI video
editing skill pack — naming the editor plugin, Remotion and his templates — fed
one short-form video to a new frontier model with a one-sentence prompt ("edit
this video to extremely high quality"), and got his best output ever on the first
try. His general rule, stated flatly: *when a frontier model comes out, delete
your instructions, delete your skills, just use the raw model.* He attributes it
to the model being post-trained for video and able to sample individual frames
between two timestamps, plus native audio tokens.
Independently, a repo in this run's other listicle makes the same argument in a
serious register: `microsoft/FreeHand`, whose own description is "the bitter
lesson, applied to agent harnesses: preset workflows help weaker models but hold
frontier ones back". It keeps one bash tool and a ~200-word prompt.
**Verified:** the reel, **not at all** — and the frame sheet is why that is a
finding rather than a gap. Twenty frames of a man talking outdoors with a
"DELETE YOUR VIDEO EDITING SKILLS" sticker on every one. No before, no after, no
output, no settings. The claim rests entirely on his say-so. The frame-sampling
and audio-token capabilities he describes belong to a non-Anthropic model and
were not verified from here.
The repo **is** real: `microsoft/FreeHand`, **13,853 stars**, 1,152 forks, 561
open issues, MIT, created 2026-11-17, pushed 2026-12-20 (GitHub search API,
2026-12-21) — note the listicle's on-screen card said 10,230, which was already
stale. The on-screen claim that it beat other coding agents "at 45% lower cost
in Microsoft's paper" is **unverified**: the paper was not opened from this run.
**Takeaway.** The honest position is that this is a real debate with one serious
artefact and one unsupported reel, and that neither is a reason to delete
anything here. The standing rule in the global config already answers it: do not
accept a deletion on "newer models don't need it" grounds, because every rule in
there exists because something broke once. Worth adding: the editing style
sheets were not written to help a weak model edit — they were written because
nothing recorded the approved look, and a better model does not know a client's
typeface. A frontier model with no style sheet produces a competent edit in the
wrong brand, which is the specific failure the style-sheet work was for.
Revisit added for the FreeHand paper, since that is the version of the argument
worth taking seriously.
**Relevant to:** video, leadership.
---

### 2. A 55-agent map of a faceless channel — a structure, not a tool
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** @skilltreeos, https://www.instagram.com/p/DhIjEw2CcfV/.
One page showing a single channel as seven departments — Topics (8 agents),
Writing (9), Narration (7), Footage (10), Packaging (6), Release (7), Audience
(8) — over one shared knowledge base holding channel voice, style guide, fact
sources and past winners. The frames add three things the caption does not: each
card is backed by a **named markdown workflow file** (`outlier-finder.md`,
`watch-time-reader.md`, `topic-shortlist.md` are legible), there is a running
**agent log** with per-task states including "waiting for you", and the "Waits
for you" panel says uploads and sponsor deals need an explicit yes.
**Verified:** there is **nothing to verify** — no repo, no product link, no
pricing. It is a lead magnet gated behind a comment. The counters on screen
(24 ideas found, 5 scripts, 312 clips matched, 148 comments answered) are
labelled *illustrative numbers* on the slide itself, so they are not even
presented as real.
**Takeaway.** The diagram is better than its evidence, and its one genuinely
good idea is already the pattern here: a shared knowledge layer under
single-purpose agents, each with its instructions written down in a file rather
than in a prompt. That is what the vendored skills plus the global rules already
are. Nothing to do. It is useful as a picture to show someone who asks what an
agent setup looks like, and as a reminder that "one job per agent, one written
workflow per job" is the part worth copying from any of these maps — not the
agent count, which is the part being sold.
**Relevant to:** social, video, leadership.
---

### 4. Agent memory keeps trending, and it is already installed here
_From the [2026-12-21](reviews/2026-12-21.md) review._
**What it actually is.** `hindsightai/hindsight`, from the same listicle — tell
an agent your stack once, it saves what it learns and hands the relevant parts
back next session; works with several coding agents, free to self-host.
**Verified:** **75,368 stars**, 9,275 forks, MIT, created 2025-10-30, pushed
2026-12-19 (GitHub search API, 2026-12-21). The on-screen card said 70,341. It is
genuinely one of the largest repos in this space.
**Takeaway.** A long-term memory plugin is already installed and enabled on the
machine that matters, so the capability exists. Filed here rather than under
"already covered" because the size is the point: when the same category shows up
in three listicles a month, it is worth being able to say *we have this, it is
called something else, and here is what it does* instead of re-assessing it each
time. No action unless the installed one starts failing.
**Relevant to:** leadership.
---

### Magnitude — a local inference engine that spills a model across GPU, RAM and SSD
_From the [2026-12-20](reviews/2026-12-20.md) review._
**Source:** @sneakylarper, https://www.instagram.com/p/DhGgPPeJaXx/
Covered by **genre rule 3** (local-model explainers: judged six times, zero
yield, nothing here runs a local model). One line, per the rule, plus the
identification the rule does not cover: the tool is `magnitudedev/magnitude` —
22,925 stars, Apache-2.0, created 2026-06-12, pushed 2026-12-19 (GitHub search
API, 2026-12-19); the caption's "over 21,000" and the 21.2k on screen are both
behind the current count rather than inflated, which is the unusual direction.
The post is honest about the headline claim it sells: the 552B model on a 32 GB
Mac mini runs at roughly 4 tokens/second and wants about 249 GB of free SSD, and
the on-screen table bears that out — its own numbers fall from 578 tok/s at the
small end to 4 at the large one. The rule's escape hatch is a requirement that
content must not leave the machine, and no such requirement is written down
here, so nothing changes.
One cross-reference rather than a new item: the open revisit on a small free
local model backing a suggest-only feature (due 2027-01-15) is about a *model*;
this is the *runner* that would host it. If that revisit ever lands, this is how
it would run, and the SSD-spill trick is what makes it plausible on hardware
that already exists.
**Relevant to:** leadership.
---

### Meta's Muse Video 2 is real; the $1.30 and the reference-matching are not what they look like
_From the [2026-12-18](reviews/2026-12-18.md) review._
**Source:** @sanji.chien, https://www.instagram.com/p/DhBxpXURBL5/
**What it actually is.** Muse Video 2 is a real Meta video model and it did land
on Higgsfield in the days before this post. The post's framing around it is
wrong in three specific, checkable ways:
- *"Just an hour ago, Meta dropped its first AI video model."* Meta introduced
  Muse Video alongside Muse Image on **7 July 2026**, as an early preview in
  closed beta. This is version two of a model that is five months old, not a
  first release.
- *"30 credits, which is just $1.30 … per full 30-second video."* Higgsfield's
  own launch post prices Muse Video 2.0 at **1 credit per second as a promotion
  that ends 22 December 2026**; the standard rate in Higgsfield's own access
  guide is **2.75 credits per second**. So the 30-credits-per-30-seconds figure
  is true for four more days and roughly triples after that. Anyone quoting
  $1.30 in January will be wrong by about 3×.
- *"Someone gave it one viral reel as a reference and told it to match that exact
  edit on raw footage."* This is the claim the whole post rests on and it is
  **unverified**. Nothing found describes reference-driven *re-editing of your
  own footage*; the model is described as multi-shot generation with native
  audio and 30-second clips. The post's own screen recording shows a References
  panel beside a prompt box reading "Describe the scene in natural language" —
  that is generation conditioned on a reference, which is not the same job as
  editing footage you shot. The comparison against a $300 human editor therefore
  compares two different jobs.
The Higgsfield MCP connector is real (`mcp.higgsfield.ai/mcp`, OAuth, no API
key). Two caveats worth knowing before anyone costs it out: it requires an
active paid Higgsfield plan, and generations run through the connector **deduct
credits even on plans whose on-site generations are unlimited**. The "connect it
to Claude and it's $1.30" arithmetic quietly assumes neither of those.
**Verified:** Meta's July 2026 Muse Image/Muse Video announcement and the
Higgsfield launch and pricing pages were checked via search; higgsfield.ai
itself could not be opened from this environment (blocked by the session's
network policy), so the credit figures come from Higgsfield's own quoted launch
and access-guide text rather than from a page this run loaded. Flagged as such.
**Takeaway:** the model is real and worth knowing by name when a client asks.
The economics in this post are a four-day promotional window presented as a
permanent price, and the capability that would actually matter to a production
team — hand it a reference edit, get your own rushes cut to match — is the one
part nobody has demonstrated. Don't repeat the $1.30 figure after 22 December.
Re-priced on the revisit queue.
The post also runs a growth stunt alongside it: a brand-new undisclosed account
posting five AI-generated reels a day for seven days, pitched as a "UGC content
factory". That part is not worth copying on a client account. Volume AI
posting with no disclosure is the same authenticity exposure this queue has
rejected before, and it is a worse trade when the account carries a client's
name rather than a creator's.
**Relevant to:** video, social, leadership.
---

### Freefall: a two-day-old, unsigned agent that controls your Mac
_From the [2026-12-18](reviews/2026-12-18.md) review._
**Source:** @jk_the_professor, https://www.instagram.com/p/DhBtOyTtL3x/
**What it actually is.** `walidboulanouar/freefall` — "The #1 open-source
alternative to OpenAI Skydive. Talk, it clicks. Voice + screen agent for macOS
that works with any model." You hold a shortcut, speak, and it sees your screen
and operates your apps: opens things, searches, types, drafts email.
**Verified** (GitHub API, 2026-12-18): 25,678 stars, 4,539 forks, MIT,
**created 2026-12-15 — three days old**, pushed today, **1,636 open issues**.
The comparison table in the caption is mostly right and wrong in one place:
- free vs $100/month — consistent with what the repo and the post show; the
  $100 figure for the commercial product was not independently checked.
- open source vs closed — correct, MIT.
- your choice of model vs one vendor — the repo's own description says "works
  with any model".
- *"Works on: Mac, plus Windows and Linux previews"* — **not for this repo.**
  The Windows/Linux client is a **different project by a different author**
  (`colonelpanic8/freefall`, 186 stars). The caption merges them into one
  product. Anyone following the post to a Windows machine is being sent to
  something else.
**Takeaway: do not install this yet, and the reason is not the star count.**
A voice-and-screen agent is the highest-privilege software you can run — it sees
everything on screen, including client accounts and anything in a password
manager, and it generates input events. This one is three days old, carries
1,636 open issues, and the release page shown in the post walks you through
*bypassing macOS Gatekeeper* because the app isn't signed with an Apple
Developer ID. Twenty-five thousand stars in three days is a measure of
attention, not of review. Re-check in a month: by then it either has
notarisation, a release cadence and a triaged issue list, or it doesn't.
On the revisit queue for 2027-01-18.
**Relevant to:** leadership, leadership.
---

### OpenMausBot: the open-source bot-roster pattern, verified
_From the [2026-12-18](reviews/2026-12-18.md) review._
**Source:** @bestapps.ai, https://www.instagram.com/p/DgXWcMfjdam/
**What it actually is.** `milind-soni/OpenMausBot` — "Open-source Grok Bot
alternative with a virtual machine that bots can use". The pitch: your bots live
in a chat app like contacts, you text one a job, it works on its own computer and
asks before anything risky, running on an AI login you already have.
**Verified** (GitHub API, 2026-12-18): **32,688 stars** (the post claims 29K,
which was likely right when it was posted), 4,731 forks, **Apache-2.0** as
claimed, created 2026-08-11, pushed today, 1,545 open issues. So the two hard
claims in the caption — open source, Apache-2.0, ~29K stars — check out, and the
repo is four months old rather than brand new.
The soft claims do **not** check out from here and are not repeated as fact:
"your data stays on your machine", "runs on the Claude, ChatGPT or Grok login
you already have", and the approval gate. This session's GitHub access is scoped
to this repository, so the API answers search queries but refuses to serve the
repo's files — the README could not be read and no scan could be run. The
screenshot in the post that is supposed to show the model picker is a different
product's interface.
**Takeaway:** worth knowing as the reference implementation of a pattern that
keeps appearing in this queue — a roster of named, addressable agents, each with
its own machine and its own approvals, driven from a chat window. That shape is
more interesting than any individual bundle, and it is the same shape as the
adopt item already in the queue about one constraint-bot per business. Not an
install candidate on a machine that holds client access, and not scannable from
here. Folded into the 2027-01-18 revisit with Freefall — same question, same
month.
**Relevant to:** leadership, leadership.
---

### Sharp Search: Claude Code's web fetch struggles on bot-protected pages
_From the [2026-12-08](reviews/2026-12-08.md) review._
**Source:** @aiwithbibek, https://www.instagram.com/p/Dgoy9UGIkK9/
- **What it actually is:** a small MCP server that gives an agent two tools,
  web search (through a bundled SearXNG) and page fetch returning Markdown, in
  one Docker container with no browser and no API keys. The post's "8 of 64
  pages" figure is correct but needs context: the README's 64 pages are a set of
  **bot-protected** pages chosen by the author, not a random sample of the web.
  On that set Claude Code's built-in WebSearch/WebFetch fetched 8 (13%),
  Sharp Search 42 (66%) and hosted Exa 44 (69%). On ordinary pages the built-in
  tools do much better than the headline suggests.
- **Verified (GitHub API + README):** `Belluxx/sharp-search`, **926** stars,
  MIT, created 2026-11-25, pushed 2026-12-06. The README benchmark table matches
  the post (42/64, 235 MB peak memory, 2 tools, 974 characters of tool
  definitions, the smallest in the table). The security notes say fetch only
  connects to public IPs, including after redirects, and the suggested
  `docker run` is locked down (read-only, all capabilities dropped, 512 MB
  limit). This is the author's own benchmark; nobody independent has repeated it.
- **Takeaway:** don't install it now. It needs Docker, which this setup avoids,
  and when a page blocks WebFetch the in-app browser and Chrome already get
  through, at a higher token cost. Worth knowing as the fix if blocked pages
  become a regular pain in an unattended job, where no browser is available.
  The benchmark is also a handy reference for which fetch MCPs are bloated
  (Playwright MCP 22k characters of tool definitions, Scrapling 50k).
- **Relevant to:** leadership.

### Gemini 4 Neon is real, but "beats Opus 5.5" is anecdote
_From the [2026-12-07](reviews/2026-12-07.md) review._
**Source:** @chatgptricks, https://www.instagram.com/p/Dgm2TRrm3C-/
- **What it actually is:** a carousel with no audio ("swipe for 14 examples")
  showing demos people built with Google's Gemini 4 Neon: an ASCII voxel game,
  a Three.js papercraft scroll, a globe showing undersea-cable rerouting, a
  Blender scene. The caption says developers claim it outperforms Claude Opus
  5.5 at coding, citing "OpenRouter, developer reports".
- **Verified (OpenRouter API):** `google/gemini-4-neon` is listed, added
  2026-11-18, with a 1,048,576-token context, $3 per million input tokens and
  $15 per million output. Siblings `gemini-4-hydrogen`, `-carbon` and `-argon`
  are listed too.
  **Not verified:** the claim that it outperforms Opus 5.5. The post gives no
  benchmark, only cherry-picked single-prompt demos. Demos like these show how
  well a model makes visual one-shots, not how it handles multi-file work in an
  existing codebase.
- **Takeaway:** this needs no change. If you want to compare, run one real task
  from an internal tool through it on OpenRouter and judge the diff. Don't
  switch on the strength of a carousel.
- **Relevant to:** leadership, design.

### ARTEX: the AI pentest framework, and why to scan repo history for secrets
_From the [2026-12-06](reviews/2026-12-06.md) review._
**Source:** @remonbiz, https://www.instagram.com/p/DgY7In7uec3/
- **What it actually is:** ARTEX is a self-hosted, multi-agent penetration
  testing system. A planner agent splits a target into steps and worker agents
  run real tools. It has a Go backend, a Next.js UI, Docker and Postgres, and it
  is model-agnostic. The post spells it "Bartex" and "R-text" in the audio, but
  the frames show "ARTEX". It says the author took the repo down in October
  and forks remain, and that much checks out.
- **Verified (GitHub API):**
  - `Autumn-27/ARTEX`, the original: **404**. It is gone.
  - `BaaRai/ARTEX`: **32,812** stars, created 2026-10-08, pushed 2026-12-05.
    It describes itself as a "community continuation" under AGPL-3.0.
  - `ThreatDefence/agentic-attack-detections`: **1,185** stars, created
    2026-11-20. Detection rules and IOCs for ARTEX and about ten similar
    frameworks (KQL, Sigma, Suricata, YARA and others).
  - **Not verified:** the attribution to specific bank breaches, a supply-chain
    compromise and named threat groups. Those appear only as headline
    screenshots in the video. I have not confirmed them and they should not be
    repeated as fact.
  - `gitleaks/gitleaks`, the scanner the post means by "Git links": **31,575**
    stars, MIT, pushed 2026-11-25. It is **not installed** on this machine.
- **Takeaway:** the existing `secret-guard` hook blocks *new* commits that hold
  a key shape. It does not look at history. A one-off
  `gitleaks git <repo>` across the repos you own would catch anything committed
  before the hook existed. This fits the open "revoke PAT" item from the
  October security review. Do not run ARTEX or any of its forks. It is offensive
  tooling, and the fork network is the very thing the post warns about.
- **Relevant to:** leadership, leadership.

### icm-architect: "folder structure as agent architecture"
_From the [2026-12-06](reviews/2026-12-06.md) review._
**Source:** @lostandlucky, https://www.instagram.com/p/DgjOSQ3oj-4/
- **What it actually is:** the post says agents are "a waste of time" and that
  Anthropic now agrees. The talk it cites, visible in the frames as "DON'T
  BUIL…", by Barry Zhang, with an "Agent Skills" slide, argues that agents
  should be given **skills**, meaning folders of procedural knowledge. It does
  not say to stop using agents, so the post overstates it. The repo it plugs
  is visible in every GitHub frame. It is an agent skill that designs a
  process or idea as an "ICM workspace" (a folder layout the agent works
  through), or restructures an existing folder into one.
- **Verified (GitHub API):** `RinDig/icm-architect`: **5,683** stars, MIT,
  created 2026-07-18, last push 2026-10-24. Not scanned with SkillSpector,
  because it is not going in the manifest.
- **Takeaway:** the idea underneath, skills and folders over bespoke agents,
  is already how this setup works (vendored skills, `CLAUDE.md` per repo,
  memory files). The repo adds a structured methodology for laying out a new
  workspace. It might be worth a look before scaffolding the next multi-step
  internal tool, but it changes nothing today. The post is mostly a grievance
  video with a follow ask.
- **Relevant to:** leadership.

### GGUF vs MLX vs NVFP4: which local model format
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Source:** @codrkai, https://www.instagram.com/p/Deu3gIvPcZg/
- **What it actually is:** a clear explainer. GGUF runs anywhere (llama.cpp,
  LM Studio, Ollama). MLX is the faster option on Apple Silicon. NVFP4 suits
  NVIDIA 50-series cards. Download with `hf download`, and 4-bit quants are the
  usual trade-off.
- **Verified:** partially. The format and hardware pairings match the
  llama.cpp, MLX and Hugging Face CLI docs. I did not check the "oMLX" server
  app it recommends.
- **Takeaway:** a reference for if local models ever matter. Nothing in the
  current setup runs one.
- **Relevant to:** leadership.

### Boris Cherny's Claude Code talk
_From the [2026-12-02](reviews/2026-12-02.md) review._
**Source:** @eluna.ai, https://www.instagram.com/p/DgIQV8xksNE/
- **What it actually is:** a promo for a talk by the Claude Code lead on
  prompts, CLAUDE.md, memory, parallel sessions, and plan-then-verify. The
  frames show a conference stage. The link sits behind a comment gate.
- **Verified:** partially. Secondhand write-ups of a "30 minutes to master
  Claude Code" talk exist. I couldn't find the video itself or confirm the
  runtime.
- **Takeaway:** every theme it lists is already in the global rules: CLAUDE.md
  and memory, plan mode, verification. Watch it if it surfaces, but nothing
  here needs changing.
- **Relevant to:** leadership.

### Ponytail — where your own `// ponytail:` convention came from
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Source:** @kumail.si, https://www.instagram.com/p/DfPnd1OKcBB/
- **What it actually is:** a skill that "makes your AI agent think like the
  laziest senior dev in the room. The best code is the code you never write."
- **Verified:** `DietrichGebert/ponytail` — **190,913 stars**, MIT, created
  2026-06-12, pushed 2026-10-29. One of the largest agent-skill repos on GitHub.
- **Takeaway:** your global rules already carry a `// ponytail: <ceiling>,
  <upgrade path>` marker convention for deliberate shortcuts, so the idea is
  adopted. The upstream skill is the enforcement layer you don't have. Not
  recommending an install — the convention is doing the work, and 190k stars is
  not a reason on its own.
- **Relevant to:** leadership.

### Claude 2.0 desktop features
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Source:** @arshman, https://www.instagram.com/p/DfT3OJEOBee/
- **What it actually is:** a walkthrough of six desktop-app features, led by
  "mods" — described as a moderator layer between you and the model.
- **Verified:** not independently. This is vendor product surface, not a repo,
  and I could not check the six features against primary docs from the post
  alone. Treat the feature list as unconfirmed.
- **Takeaway:** worth 90 seconds of your own time in the app rather than taking
  a reel's word for it. If "mods" is what it sounds like, it overlaps the hook
  and permission layers you just audited.
- **Relevant to:** leadership.

### Uncensored / "abliterated" models
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Sources:** @bybetterhuman, https://www.instagram.com/p/DfkvAQFMGI4/;
@tism.maxxing, https://www.instagram.com/p/DfghxaLt3Ey/
- **What it actually is:** "abliterated" open models — an open model with the
  refusal behaviour surgically removed. Named: Qwen3-27B, Gemma 4 12B, Mistral
  Small variants.
- **Verified:** the technique is real and the model families exist. Specific
  sizes in the transcript are garbled by Whisper and I did not check them.
- **Takeaway:** worth knowing this category exists and what the word means,
  because it will come up. Not worth running: guardrail-stripped models produce
  output you cannot put near client work, and this is the same class previously
  rejected twice on reputational grounds.
- **Relevant to:** leadership.

### "Free open-source twin" listicles — four more
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Sources:** @getintoai, https://www.instagram.com/p/DfPV34JmOfE/;
@sahni.ai, https://www.instagram.com/p/De8-9mcCrHf/;
@hugomxnning, https://www.instagram.com/p/De09BIUFJYP/;
@technologybrief, https://www.instagram.com/p/De-P40vmS2H/
- **What they actually are:** the same genre logged on 2026-10-25 — paid SaaS
  replaced by self-hosted repos. @technologybrief's is a $35 Raspberry Pi
  WireGuard VPN.
- **Verified:** not re-checked. The October batch all verified real, so assume
  the repos exist and the saving is real only if someone owns the ops.
- **Takeaway:** this genre now recurs weekly and has produced nothing
  actionable in two months. If it keeps coming, it is a candidate for a
  standing "already judged this genre" rule rather than per-post analysis.
- **Relevant to:** leadership.

### Eight layers around a model
_From the [2026-11-15](reviews/2026-11-15.md) review._
**Source:** @virex.explains, https://www.instagram.com/p/DfCi2s4zNno/
- **What it actually is:** the argument that "our own AI" is prompt, RAG, tools,
  access, guardrails, cache, router and observability — each added after
  something broke.
- **Verified:** no tool, nothing to check. It is a framing.
- **Takeaway:** useful vocabulary for a client conversation about why "just use
  an API" underestimates the work. Pairs with the agentic-marketing-department
  framing logged 2026-10-13.
- **Relevant to:** sales, leadership.

### What a forensic tool pulls off a seized laptop
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Source:** @khanjicyber, https://www.instagram.com/p/DeqVXtaMXXw/
- **What it actually is:** a forensics lab demo of a commercial extraction
  tool run against an unlocked or sleeping Mac and Windows laptop. It recovered
  deleted files, Teams/Slack/iMessage/WhatsApp messages, browser history, saved
  browser passwords and session cookies that log in from another device. Signal
  held because its data is encrypted at rest behind a PIN.
- **Verified:** partially. The defence it names is standard and correct: full
  disk encryption (FileVault on macOS, BitLocker on Windows), and the machine
  powered **off**, not asleep, because a sleeping machine keeps its keys in
  memory. I did not verify the specific Citizen Lab and FBI/BitLocker-recovery-key
  stories it cites, so don't repeat them as fact.
- **Takeaway:** for anyone carrying client logins, keep FileVault on, shut the
  machine down when travelling or crossing a border, and treat browser-saved
  passwords and live session cookies as readable. Use a password manager instead.
  This repo's own `cache/` holds live session cookies for the same reason, and
  is why it is never committed.
- **Relevant to:** leadership, leadership.

### "Free twin of your paid software" listicles (four posts)
_From the [2026-10-25](reviews/2026-10-25.md) review._
**Sources:** @lukegarvai, https://www.instagram.com/p/De29OvIID8C/;
@think_macro_, https://www.instagram.com/p/DezCrecDDSm/;
@sahni.ai, https://www.instagram.com/p/DesPQv5Ao2_/;
@replace.so, https://www.tiktok.com/@replace.so/video/7698835284540116257
- **What it actually is:** four self-hosted SaaS-replacement lists. The repos
  are real, but most were already listed on 2026-10-16 and 2026-10-21. "Paste
  any link into Claude and it will set it up for you" skips over the hosting,
  backups and security patching you then own.
- **Verified (GitHub API):** Documenso 15,546 (AGPL-3.0); Stirling-PDF 94,889;
  Umami 39,643 (MIT); Ghost 55,598 (MIT); AppFlowy 77,718 (AGPL-3.0); listmonk
  23,951 (AGPL-3.0); Formbricks 13,143; WeKnora (Tencent) 35,308; OpenWhispr
  9,892 (MIT); OpenProject 16,623 (GPL-3.0); Chatwoot 38,184; Cap 23,688;
  Coolify 63,731 (Apache-2.0); FluidVoice 12,442 (GPL-3.0); Omnara 3,233
  (Apache-2.0); `marclou/mailcheap` 1,396; `oneglanse/oneglanse` 231;
  `ansvisor/ansvisor` 161. `calcom/cal.com` now redirects to `calcom/cal.diy`
  (49,305). Several licences are non-standard (NOASSERTION), so read them before
  self-hosting for a client. The @sahni.ai list also includes Supabase (already
  the stack), Maxun (judged 2026-08-19), OpenHands, Langflow, Dify, Open WebUI,
  Browser Use and Crawl4AI. The built-in browser and `playwright-cli` already
  cover browser automation.
- **Takeaway:** nothing to install. Oneglanse and Ansvisor track how a brand
  appears in ChatGPT, Perplexity and Google AI Overviews. That fits AEO
  reporting, but both are under 250 stars, so watch them rather than adopt.
  Umami is the light cookie-free analytics option if a client site wants to drop
  the consent banner (Plausible was noted earlier for the same reason).
- **Relevant to:** editorial, social, leadership.

### xtool: build and install iOS apps without Xcode
_From the [2026-10-22](reviews/2026-10-22.md) review._
**Source:** @leo.synthes, https://www.instagram.com/p/DesTTFqNgkm/
- **What it actually is:** a cross-platform Xcode replacement. It builds a
  SwiftPM package into an iOS app, signs it, and installs it on a device from
  the command line, on Linux, Windows (WSL) or macOS. The post frames it as
  "Claude Code can now build entire iPhone apps", which is wrong. Nothing
  changed in Claude Code. xtool is just a CLI, and Claude Code can drive any
  CLI. On a Mac, Claude Code can already drive `xcodebuild` and the iOS
  Simulator the same way, so xtool adds nothing there.
- **Verified:** `xtool-org/xtool` has 13,299 stars, licence MIT, created
  2024-11-17, last push 2026-10-21, not archived. The post's own caveat holds:
  it needs Apple's SDK and an Apple developer account sign-in before it works.
- **Takeaway:** only useful when you want to build iOS apps on a machine
  without Xcode (Linux or Windows). If you're on a Mac, use Xcode or the
  simulator tooling you already have. Nothing to install here, because this
  setup is web-first (Next.js on Vercel) with no native iOS project.
- **Relevant to:** design (quick native prototypes), leadership.

### Shannon: an AI pentester for your own web apps
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @bestapps.ai, https://www.instagram.com/p/DekS6JyFWqd/
- **What it actually is:** an autonomous pentesting agent from Keygraph. It
  reads an app's source, picks an attack path and runs the real exploit (SQLi,
  XSS, auth bypass, SSRF) against a running instance. It is not Claude Code,
  and it is not a skill. The repo's own banner says "Authorized Security
  Testing Only".
- **Verified:** `KeygraphHQ/shannon` has 49,159 stars, licence AGPL-3.0,
  created 2025-09-27, last push 2026-10-15. I did not check the claimed "96% on
  a hint-free benchmark".
- **Takeaway:** the global rules already have a pre-ship security checklist
  (RLS, anon key only, server-side auth, rate limits). Shannon is a way to
  *test* that checklist instead of trusting it. Point it only at a staging copy
  you own, never production and never a client's system without written
  sign-off, because it fires real exploits. AGPL is fine for internal use. Not
  a manifest item.
- **Relevant to:** leadership.

### CUA: computer-use drivers and macOS/Linux sandboxes
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @aiexplained412, https://www.instagram.com/p/Dd3uyXDjk2P/
- **What it actually is:** an open-source computer-use stack. It has drivers
  that click and type in desktop apps (in the background where the OS allows),
  local macOS and Linux VMs as a sandbox, and a benchmark.
- **Verified:** `trycua/cua` has 30,439 stars, MIT, created 2025-01-31, pushed
  2026-10-21. The post said 26.9K.
- **Takeaway:** this setup already has the built-in browser, Claude in Chrome
  and the computer-use skill. The useful part is the **sandbox VM**: if an
  agent ever needs to drive a desktop app unattended, a throwaway VM is the
  safer place to do it than Luke's own Mac. Not needed today.
- **Relevant to:** leadership.

### 0bull: Claude driving a rented real iPhone
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @ashtonv.ai, https://www.instagram.com/p/DepmybBE96N/
- **What it actually is:** a Claude Code plugin for a paid service that rents
  real iPhones in a data centre. The skill (`iphone-control`) screenshots,
  reads text, taps and swipes. Each phone gets a "sticky residential IP" in a
  city you choose. The skill refuses to type passwords or codes.
- **Verified:** `0bull/claude-plugin` has **10 stars**, MIT, created and last
  pushed 2026-09-29. The two install commands on screen match the repo.
- **Takeaway:** a residential IP per rented phone is exactly the setup used
  for phone farms and multi-account work, so don't use it near client social
  accounts. For testing our own iOS builds, the iOS Simulator tooling in the
  desktop app already does this with no rental.
- **Relevant to:** leadership.

### Paperclip and OpenRig: agent "companies" and teams
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Sources:** @sebastianhardy_, https://www.instagram.com/p/DemSWThOuIC/ (Paperclip);
@bestapps.ai, https://www.instagram.com/p/DeCKnW0DAGc/ (OpenRig, Hindsight, Foreman and others)
- **What it actually is:** Paperclip runs agents as an org chart with
  per-agent budgets, and was covered on 2026-10-16. OpenRig turns Claude Code
  and Codex into a persistent team that a lead agent delegates to. The same
  carousel also lists Hindsight (agent memory), Foreman (an agent supervisor),
  HydraDB (shown as "Open Glean") and Repolyze (repo analysis).
- **Verified:** `paperclipai/paperclip` 105,245 stars (MIT, post said 91,000);
  `mvschwarz/openrig` 7,996 (Apache-2.0, created 2026-04-01);
  `vectorize-io/hindsight` 52,026 (MIT); `thruwire/foreman` 779 (MIT, created
  2026-09-17); `MxCorpIn/Repolyze` 242.
- **Takeaway:** GSD already does lead-agent delegation, and the internal tools
  here are small. None of these earn a place yet. OpenRig needs the Codex CLI,
  which is not installed here.
- **Relevant to:** leadership.

### CLI-Anything, Orca and REA: this week's trending agent repos
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @qendresahhoti, https://www.instagram.com/p/DekGZyuBwBl/
- **What it actually is:** five trending repos. REA, an agent that reverse
  engineers apps and binaries (`npx rea-agents setup`). CLI-Anything, covered
  2026-10-16. Orca, which runs several coding agents on one task in separate
  worktrees, covered 2026-10-14. The HeyGen/HyperFrames HTML-to-video engine,
  covered several times since August. And "Orbital", a project-level context
  file shared across agents (about 350 stars, per the post).
- **Verified:** `HKUDS/CLI-Anything` 55,668 (Apache-2.0); `stablyai/orca`
  99,715 (MIT). REA was identified in an earlier report. I couldn't find
  Orbital's repo by search, and its URL is unreadable in the frames.
- **Takeaway:** nothing new to act on. The Orbital idea (one shared state,
  decisions and lessons file that every agent reads) is roughly what
  CLAUDE.md, `.planning/` and memory already do here.
- **Relevant to:** leadership.

### Self-hostable open-source swaps for paid tools
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Sources:** @aitechorigin, https://www.instagram.com/p/DesBIZHIC8S/;
@sebastianhardy_, https://www.instagram.com/p/DeowQQujtBn/
- **What it actually is:** two "replace your subscriptions" carousels. The
  first lists Langflow, Browser Use, Open WebUI, Supabase, Stirling PDF, Dify,
  Coolify, Crawl4AI, Maxun and OpenHands. The second lists "clones" of paid
  apps: Inbox Zero (Superhuman), Open Design / "Claude Motion", FigCraft,
  WordCraft/GridCraft/DeckCraft, Helpin (Intercom) and MailCheap (a paid newsletter platform).
  Two slides are news items (Epic's AI-rebuilt launcher), not tools.
- **Verified:** `langflow-ai/langflow` 155,870 (MIT; post said 194K);
  `browser-use/browser-use` 118,669 (MIT; post said 83.5K);
  `elie222/inbox-zero` 12,711 (custom licence); `nexu-io/open-design` 102,811
  (Apache-2.0, already covered by the `design` skill). The rest weren't checked
  one by one because they are general SaaS swaps, not setup changes.
- **Takeaway:** Supabase is already the stack. Stirling PDF is a sensible
  local option when a client PDF shouldn't go to a random web converter. None
  of the others are setup changes.
- **Relevant to:** leadership, design.

### 111 production-engineering terms for vibe coders
_From the [2026-10-21](reviews/2026-10-21.md) review._
**Source:** @nataindata, https://www.instagram.com/p/DehMUh_jdbK/
- **What it actually is:** a handwritten list of 111 concepts, from rate
  limiting, idempotency and N+1 queries to RLS-adjacent topics (secrets
  management, CSRF, SQL injection, XSS, SSRF), migrations, rollbacks and
  postmortems.
- **Verified:** it's a list of concepts, so there's nothing to verify.
- **Takeaway:** the global pre-ship checklist already covers the ones that
  bite small Supabase/Vercel tools (RLS, rate limits, server-side auth,
  escaping, parameterised queries). Useful as a reading list for someone new
  to shipping, but not a rule to add.
- **Relevant to:** leadership.

### SkillOpt: trains a skill file against a benchmark
_From the [2026-10-17](reviews/2026-10-17.md) review._
**Source:** @marc.kaz, https://www.instagram.com/p/DbEK3bustQ7/
- **What it actually is:** a research optimiser, not a skill to install. You
  give it a task set with a scoring method. A frozen model runs the task, a
  second model edits the skill document, and an edit is kept only if it scores
  better on held-out examples. The output is a `best_skill.md`. The post's
  "skills that improve themselves" makes it sound automatic. It only works if
  you already have a benchmark for the skill.
- **Verified:** `microsoft/SkillOpt` exists (18,485 stars, MIT, created
  2026-05-08, last push 2026-10-06). The repo name and description match the
  on-screen README. I did not check the "beats TextGrad" claim.
- **Takeaway:** not yet. None of the skills here have a scored test set, and
  building one costs more than the gain for small internal skills.
  `skill-creator` already has a lighter test-and-revise loop. Look again if a
  skill runs at volume and its output can be scored automatically.
- **Relevant to:** leadership.

### llmfit: checks which local models fit your hardware
_From the [2026-10-17](reviews/2026-10-17.md) review._
**Source:** @marc.kaz, https://www.instagram.com/p/Da-yYUrutzP/
- **What it actually is:** a command-line tool. It reads your RAM, CPU and GPU,
  then ranks local models by whether they fit and how fast they'll run, with a
  suggested quantisation. The post describes it accurately.
- **Verified:** `AlexsJones/llmfit` exists (37,995 stars, MIT, created
  2026-02-15, last push 2026-10-15), and its README appears in every frame.
- **Takeaway:** useful before downloading a local model, and it saves a
  multi-gigabyte download that won't run. Nothing in this setup runs local
  models today. See the local-models section of review-2026-10-16.
- **Relevant to:** leadership.

### A cheaper rival to Jev for extraction and summaries, not for decisions
_From the [2026-10-16](reviews/2026-10-16.md) review._
@vibe_withkevin, https://www.instagram.com/p/DefW8z3D1xV/
- **What it actually is:** a comparison of Jev (TypeSafe's decision model) with
  ScaleDown's small task-specific models. Jev answers yes/no, pick-one and
  score questions. ScaleDown sells separate models for classify, extract and
  summarise, which take longer inputs and images.
- **Verified — partially.** Pricing for ScaleDown's Extract and Summarise models
  appears only on a third-party aggregator, not on the vendor's own site. I
  found nothing called "CDM". `scaledown-team/scaledown` on GitHub (831 stars,
  GPL-3.0, last push 2026-05-11) may not be the same product. Treat the post's
  figures as unconfirmed.
- **Takeaway:** an internal tool already uses Jev for suggest-only
  classification, which is the job Jev is built for. Don't switch on the
  strength of this post. If a future feature needs extraction from long
  documents rather than a decision, ScaleDown is worth a small evaluation
  against your own data first.
- **Relevant to:** leadership.

### Agent harnesses and orchestrators: real, popular, and not Claude Code add-ons
_From the [2026-10-16](reviews/2026-10-16.md) review._
@buildwithneej, https://www.instagram.com/p/Ddt16ilkRGB/ ·
@git.radar, https://www.instagram.com/p/Dc_cgg-ETAF/
- **What it actually is:** a cluster of separate agent runtimes.
  - `browser-use/jev-ultrafast`: a web agent that picks each click with Jev.
  - `NandhaKishorM/laya`: a free local "System 1" decision model, pitched as the
    open answer to Jev.
  - `google/ax`: agent fleets on Kubernetes.
  - `vectorize-io/hindsight`: agent memory.
  - `paperclipai/paperclip`: manages agents like an org chart with budgets.
  - `bytedance/deer-flow`: a long-horizon research and coding harness.
- **Verified:** jev-ultrafast **23,006** stars (MIT, created 2026-09-16), laya
  **33,045** (Apache-2.0), google/ax **13,679** (Apache-2.0), hindsight
  **50,032** (MIT), paperclip **102,697** (MIT), deer-flow **83,913** (MIT; the
  post said 81,726). The slide's laya figures (24–29 ms per call, offline tests
  passing) are the poster's own and were not re-run.
- **Takeaway:** laya is the one to watch. A free local model that answers
  pick-one and yes/no questions could back a Jev-style feature with no
  per-call cost or data leaving the machine, but it would need a head-to-head
  test on real data first. The rest overlap Claude Code itself, or claude-mem
  for memory. google/ax assumes Kubernetes, which you don't run.
- **Relevant to:** leadership, leadership.

### Self-hosted replacements for paid SaaS: three listicles, mostly old news
_From the [2026-10-16](reviews/2026-10-16.md) review._
@sahni.ai, https://www.instagram.com/p/DefPF6EgRwL/ ·
@cooper.simson, https://www.instagram.com/p/DedgBMVMtQS/ ·
@replace.so, https://www.tiktok.com/@replace.so/video/7690206094936902944
- **What it actually is:** three lists of open-source tools, each pitched as
  "kills a paid app". All the names appear only on screen.
  - **List 1:** Cobalt, SearXNG, Reactive Resume, changedetection.io,
    Suwayomi, LibreTranslate, gallery-dl, ArchiveBox, LocalSend and
    Vaultwarden.
  - **List 2:** Penpot, Plane, Twenty, Voicebox, Chatwoot, Cap, Documenso,
    Listmonk and InvokeAI.
  - **List 3:** Anydoc, OpenWorker, img2threejs, an agent CRM, HydraDB, Graft,
    an agent video editor, open-kritt and Echo-Music.
- **Verified (most of them):** LocalSend **94,476**, Vaultwarden **69,111**,
  cobalt **45,009** (last push 2026-04-06), SearXNG **38,445**,
  changedetection.io **35,038**, ArchiveBox **28,787**, gallery-dl **20,106**,
  LibreTranslate **17,085**, Suwayomi-Server **7,883**,
  `andrewyng/openworker` **18,537**, `img2threejs/img2threejs` **18,192**,
  `hydra-db/hydradb` **13,031** (AGPL-3.0), `trycompai/crm` **11,335**,
  `Kritt-ai/open-kritt` **2,292**. I couldn't find an original Graft repo, only
  forks that name `trailhq/Graft`. Echo-Music and the agent video editor
  couldn't be matched to a repo. Penpot, Plane, Twenty, Voicebox and Cap were
  judged in earlier reviews. Anydoc was judged on 2026-10-14.
- **Takeaway:**
  - changedetection.io is the practical one for agency use: competitor-page and
    pricing-page monitoring without a paid tool.
  - LocalSend is a useful AirDrop substitute across Windows and Android.
  - **Avoid** the downloaders (Cobalt, gallery-dl) and Echo-Music. Pulling other
    creators' content without watermarks, or running an ad-free YouTube Music
    client, breaches platform terms and risks copyright problems for client
    work.
  - Vaultwarden means self-hosting a password vault, which is a security job,
    not a weekend install.
- **Relevant to:** leadership, social.

### Local models: what fits on a GPU, and what AirLLM actually trades away
_From the [2026-10-16](reviews/2026-10-16.md) review._
@lewismenelaws, https://www.instagram.com/p/Dee1FqlRhbo/ ·
@forcceee_, https://www.instagram.com/p/DdjeAf2IA_k/
- **What it actually is:** a list of local models by VRAM tier, and AirLLM,
  which loads a large model one layer at a time from disk so it fits in little
  memory.
- **Verified:** `lyogavin/airllm` has **38,859 stars** (Apache-2.0, pushed
  2026-10-15). The model names in the VRAM list were not checked individually.
  The whisper transcript mangles several of them, so treat them as approximate.
- **Takeaway:** AirLLM makes big models *fit* in memory, but streaming layers
  from disk makes them very slow. That's fine for offline batch jobs, and
  useless for anything interactive. Local models only matter here if client
  data must not leave the machine. Otherwise the hosted models you already use
  are faster and better.
- **Relevant to:** leadership.

### The harness matters about as much as the model — but the post's numbers are wrong
_From the [2026-10-14](reviews/2026-10-14.md) review._
@qendresahhoti, https://www.instagram.com/p/DeZ4sI6hZTZ/
- **What it actually is:** a Hugging Face / Liquid AI release on multi-turn RL
  inside unmodified coding agents. The claim is that one model, unchanged, scores
  very differently depending on which agent harness wraps it — Claude Code,
  Codex, OpenCode and mini-SWE-agent were the four tested.
- **Verified — partially, and the figures don't hold up.** The work is real: the
  primary Liquid AI/HF post for **LFM2.5-2.6B** confirms a "Harness Proxy" that
  treats harnesses as black boxes while capturing token-level trajectories,
  exactly as the post describes. But that post contains **no** cross-harness
  comparison. The post claims **62% vs 33%**; secondary coverage of the
  companion guide reports **52% vs 23%** for the same-model point and
  **42.2% → 54.2%** pass@1 for the RL gain. I could not reach the guide itself,
  so **treat all these numbers as unconfirmed** — including mine.
- **Takeaway:** the direction is the useful part and it is well supported — the
  software around a model changes what it sees and how its actions run, so
  switching coding tools really can feel like the model got worse. It is also a
  point in favour of standardising on one harness rather than mixing. Do not
  repeat the 62/33 figures; they appear to be wrong.
- **Relevant to:** leadership.

### Duolingo's churn instrumentation, from a decompiled APK
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@ayoships, https://www.instagram.com/p/DeUlQTQxv5O/
- **What it actually is:** a teardown showing a `churn` package and network
  fingerprinting in the Android app.
- **Verified:** not independently verified — it rests on the creator's own
  decompile. Treat the specifics as unconfirmed.
- **Takeaway:** the interesting part is the design pattern, not the code:
  retention logic keyed on signals the user never sees. Useful framing for
  client app retention work; don't repeat the specific claims as fact.
- **Relevant to:** design, leadership.

### Local inference is genuinely viable on consumer hardware
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@mattrwolfe, https://www.tiktok.com/@mattrwolfe/video/7678329956136520973/
- **What it actually is:** LM Studio running Qwen3-8B/27B, with LM Studio
  warning before download whether a model fits your machine.
- **Verified:** both are well known and real; the transcript names them
  explicitly, so no frame-reading was needed.
- **Takeaway:** the "will this run?" check removes most of the pain of trying
  local models. Relevant if anything ever needs to run without sending content
  to an API — otherwise there's no reason to move off the hosted models.
- **Relevant to:** editorial, leadership.

### Orca — several coding agents side by side in separate worktrees
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@ty.prompts.ai, https://www.tiktok.com/@ty.prompts.ai/video/7673918918855003406/
- **What it actually is:** `stablyai/orca`, an "agent development environment"
  that runs Codex, Claude Code, OpenCode and Pi in parallel git worktrees.
- **Verified:** **91,067 stars**, MIT, pushed 2026-10-13. It was 56,762 when
  first reviewed on 2026-08-30 — it has grown about 60% in six weeks.
- **Takeaway:** still a full application rather than a Claude Code skill, so
  nothing to install here. But the growth makes it worth a look if parallel
  agent sessions ever become a real need; the worktree-per-agent idea is the
  part to steal.
- **Relevant to:** leadership, leadership.

### Buzz — a Slack-shaped room where agents are participants
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@sebastianhardy_, https://www.instagram.com/p/DcjbBtYO1iM/
- **What it actually is:** `block/buzz`, a team comms platform that Claude Code
  and Codex plug into as members.
- **Verified:** **35,904 stars**, Apache-2.0, pushed 2026-10-13 — actively
  developed and from Block, not an anonymous repo.
- **Takeaway:** a real answer to "how would a team share an agent?" rather than
  everyone running their own. Not a setup change, and adopting it would mean
  moving team comms, which is a much bigger decision than a skill install.
- **Relevant to:** leadership.

### prime-agent — a separate harness, and a lesson about benchmark margins
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@wassimyounes_, https://www.instagram.com/p/DbtJytsumrO/
- **What it actually is:** `PrimeIntellect-ai/prime-agent`, pitched as taking
  Opus 5 from 30% to 95% on ARC-AGI-3.
- **Verified:** **21,978 stars**, pushed 2026-10-13, licence `NOASSERTION`.
  The post's own caption concedes the headline margin is inside noise.
- **Takeaway:** it's an alternative harness, not an add-on — adopting it means
  leaving Claude Code, not extending it. The useful habit: when a post quotes a
  benchmark jump, check whether the margin is bigger than the noise.
- **Relevant to:** leadership.

### Cloudflare Computer — a filesystem for agents, still preview
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@angelotrifanoff.ai, https://www.instagram.com/p/Db2FJERS0N_/
- **What it actually is:** `cloudflare/computer`, a SQLite-backed virtual
  filesystem on Workers/Durable Objects so agents mostly avoid a Linux container.
- **Verified:** **9,573 stars**, MIT, pushed 2026-10-12. Its README is marked
  **PREVIEW ONLY**.
- **Takeaway:** infrastructure for *building* agent products, not for using one.
  Worth knowing it exists if an agent feature ever needs durable per-user state;
  not something to put near client work while it is preview.
- **Relevant to:** leadership.

### Nine self-hosted apps that replace paid subscriptions
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@evolvingfrontier, https://www.instagram.com/p/DdUoIYfEzfV/
- **What it actually is:** Stirling-PDF, AppFlowy, Penpot, Immich, Handy, Plane,
  Cap, NocoDB, n8n.
- **Verified:** all nine were checked on the GitHub API on 2026-10-06 and every
  one was real and recently pushed. Spot-re-checked 2026-10-13: Immich
  **116,134** (AGPL-3.0), n8n **207,187**.
- **Takeaway:** the honest ones here are Penpot (design handoff), NocoDB
  (spreadsheet-as-database) and n8n (automation, already in the stack
  conversation). Each is a server to run and maintain, so the saving is real
  only if someone owns the ops. Not a Claude change.
- **Relevant to:** design, leadership.

### ChatGPT Work can sign into sites without exposing the password
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@chatgptricks, https://www.instagram.com/p/DcjrSMVHbuO/
- **What it actually is:** an OpenAI product capability for agent browsing
  behind a login.
- **Verified:** confirmed from the on-screen product UI. Not verifiable further
  without the product.
- **Takeaway:** nothing to install — it's a competitor's feature. Worth knowing
  as the direction agent browsing is going, and as the shape of the question
  clients will start asking about credential handling.
- **Relevant to:** leadership.

### MatrAIx — simulated-persona product testing
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@chatgptricks, https://www.instagram.com/p/DcrWGiNnTNK/
- **What it actually is:** research on 8.3 billion simulated user personas for
  testing products.
- **Verified:** research news; no repo to check.
- **Takeaway:** interesting as research, but simulated reactions are not
  audience evidence — the same reason the MiroFish posts stay Rejected. Useful
  mainly as a thing to be able to argue against when a client raises it.
- **Relevant to:** social, leadership.

### The "$15k agentic marketing department" architecture
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@structurewebworks, https://www.tiktok.com/@structurewebworks/video/7673353459688574226/
- **What it actually is:** a described pipeline — intelligence finds the angle,
  strategy plans and budgets, production builds assets, distribution pushes to paid.
- **Verified:** no tool named, so nothing to verify. The $15k is a sales anchor.
- **Takeaway:** the framing is the value: it runs the existing stack rather than
  replacing it. Useful vocabulary for explaining agentic workflows to a client
  without promising software that doesn't exist.
- **Relevant to:** sales, leadership.

### Twenty CRM self-hosted, instead of GoHighLevel
_From the [2026-10-13-resort](reviews/2026-10-13-resort.md) review._
@alexanderaeswan, https://www.instagram.com/p/Dcscr7oTRkI/
- **What it actually is:** a swap from a hosted CRM to self-hosted Twenty on AWS.
- **Verified:** not verified — no repo was checked at review time.
- **Takeaway:** the creator's own conclusion is "probably not worth it for most
  people", which is the useful part. Worth knowing the open CRM option exists;
  the ops cost is the reason it usually loses.
- **Relevant to:** sales, leadership.

## Everyone

### One slug never assessed here, per genre rule 2
_From the [2027-01-02](reviews/2027-01-02.md) review._
`dmtrKovalenko/fframes` — "programmatic video rendering framework that is
actually fast", Rust and Skia. GitHub search API, 2027-01-02: **8,878 stars, 366
forks, 83 open issues, MIT, created 2021-11-22, pushed 2027-01-01**. Five years
old and pushed to yesterday, which makes it a far more serious project than the
post's subject; it is listed because rule 2 asks for slugs never assessed, not
because anything here needs it.

### Lightpanda's sibling: an official agent skill
_From the [2026-11-15](reviews/2026-11-15.md) review._
Covered under Recommended above — noted here because `lightpanda-io/agent-skill`
is a separate, much smaller repo (118 stars) from the browser itself, and the
post never mentions it.

