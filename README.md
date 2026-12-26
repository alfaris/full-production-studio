<div align="center">

**English** · [العربية](README.ar.md)

<img src="assets/social-preview.png" alt="Full Production Studio: Ideas, Content, Motion, Pro" width="820">

# 🎬 Full Production Studio

### [🌐 Browse all skills →](https://alfaris.github.io/full-production-studio/)

78 open-source **AI skills** for video & content creators, covering every stage from the first idea to the final export.<br>
A **studio director** that runs the whole pipeline, plus the first **Arabic-first** creator skills.<br>
Works with Claude Code, Claude.ai, Codex, Cursor, Gemini CLI, ChatGPT, and any agent that reads `SKILL.md`.

[![Release](https://img.shields.io/github/v/release/alfaris/full-production-studio)](https://github.com/alfaris/full-production-studio/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Contributions welcome](https://img.shields.io/badge/contributions-welcome-f47b20.svg)](CONTRIBUTING.md)
[![skills.sh](https://skills.sh/b/alfaris/full-production-studio)](https://skills.sh/alfaris/full-production-studio)

</div>

---

## What's inside

Without guidance, AI output for scripts and motion graphics tends to be generic. These skills give your AI what it's missing: hook formulas, retention structure, easing and timing taste, Remotion know-how, editing rhythm, and export pipelines.

| | Section | What it covers |
|---|---|---|
| 💡 | **Ideas** | Research, strategy, competitor analysis, finding angles |
| 📄 | **Content** | Scripts, hooks, titles, your own voice, writing for every platform |
| 🎥 | **Motion** | Code-based motion graphics, Remotion, sound design, simulations |
| ✨ | **Pro** | Editing, captions, color grading, reframing, clip extraction |

You don't need to be a programmer. Pick whichever install method below fits the AI you use.

---

## 🔍 See the difference

Same input, without and with the studio. The caption and typography frames are **real renders**, not mockups.

| | Without | With the studio |
|---|---|---|
| **Arabic captions**<br>`arabic-captions` | <img src="docs/proof/caption-before.png" alt="Burned-in caption where Claude Code jumps to the end of the Arabic sentence" width="380"> | <img src="docs/proof/caption-after.png" alt="The same caption rendered correctly" width="380"> |
| **Arabic text animation**<br>`arabic-motion-typography` | <img src="docs/proof/typo-before.png" alt="Arabic title split into letters: disconnected and reversed" width="380"> | <img src="docs/proof/typo-after.png" alt="The same title animated by word: joined and in order" width="380"> |
| **Hook**<br>`arabic-hooks` | «أهلاً بكم في هذا الفيديو، سوف نتحدث اليوم عن أهمية الذكاء الاصطناعي في صناعة المحتوى.» | **«طلبت من الـAI سكريبت وطلعلك كلام ممل؟ المشكلة مش في الـAI… المشكلة في أول ٣ ثواني.»** |

- **Captions:** with ffmpeg's defaults, “Claude Code” jumps to the end of the sentence and the question mark lands in the middle.
- **Typography:** splitting Arabic into letters (the usual tutorial approach) disconnects and reverses it.
- **Hook:** the generic opening reads “Welcome to this video, today we will talk about the importance of AI…”. The studio's version means “Asked AI for a script and got something boring? The problem isn't the AI… it's the first 3 seconds.” Written by Claude following the skill.

## 🎬 Start here: the Studio Director

78 skills is a lot. You don't have to know any of them. Install the studio and tell your AI:

> *"Use studio-director. Make me a 45-second reel about ___."*

[`studio-director`](skills/studio-director/SKILL.md) runs the project like a real production: **idea → script → visual plan → motion → edit → captions → export**. At each stage it picks the right skill, checks the result against a quality gate, and asks you for one decision before moving on. It runs a team of department heads that each report back with a handoff: [`motion-designer`](skills/motion-designer/SKILL.md) for motion graphics, [`colorist`](skills/colorist/SKILL.md) for the grade, [`sound-designer`](skills/sound-designer/SKILL.md) for the mix, [`packaging-lead`](skills/packaging-lead/SKILL.md) for title, thumbnail and captions, and [`distribution-lead`](skills/distribution-lead/SKILL.md) for exports, cut-downs and posting. Want every video in *your* editing style? [`style-trainer`](skills/style-trainer/SKILL.md) learns it from your best edits and saves it as a style skill the team builds with, while you plan what each scene shows.

## 🌍 Arabic-first skills

The first open skills built **for Arabic creators**, not translated. They handle dialects (Egyptian, Khaleeji, Levantine), right-to-left layout, Arabic captions that don't break, Arabic kinetic typography, and Arabic YouTube SEO.

| Skill | What it solves |
|---|---|
| [`arabic-voice`](skills/arabic-voice/SKILL.md) | Turns stiff, AI-sounding Arabic into the creator's real spoken dialect |
| [`arabic-hooks`](skills/arabic-hooks/SKILL.md) | 12 hook formulas with Egyptian and Khaleeji examples |
| [`arabic-script`](skills/arabic-script/SKILL.md) | Full YouTube scripts timed to Arabic speech rate |
| [`arabic-shorts`](skills/arabic-shorts/SKILL.md) | Reels/TikTok/Shorts in one pass, with RTL-safe screen layout |
| [`arabic-titles-thumbnails`](skills/arabic-titles-thumbnails/SKILL.md) | Titles + thumbnail text as a pair, RTL placement, Arabic fonts |
| [`arabic-market-research`](skills/arabic-market-research/SKILL.md) | What's underserved in Arabic, competitors, the Ramadan/season calendar |
| [`arabic-youtube-seo`](skills/arabic-youtube-seo/SKILL.md) | Keywords across dialects, spelling variants, chapters, tags |
| [`arabic-transcript-cleanup`](skills/arabic-transcript-cleanup/SKILL.md) | Fixes Whisper's Arabic mistakes, marks fillers for cutting |
| [`arabic-captions`](skills/arabic-captions/SKILL.md) | Captions with joined letters, correct RTL punctuation, word-by-word highlights |
| [`arabic-motion-typography`](skills/arabic-motion-typography/SKILL.md) | Arabic kinetic text in Remotion/GSAP without broken letters |

## 📦 Starter packs

Don't want all 78? Install a pack:

```bash
# 🎬 Director: one skill that orchestrates everything else you install
npx skills add alfaris/full-production-studio --skill studio-director

# 🌍 Arabic creator
npx skills add alfaris/full-production-studio --skill studio-director --skill packaging-lead --skill distribution-lead --skill arabic-voice --skill arabic-hooks --skill arabic-script --skill arabic-shorts --skill arabic-titles-thumbnails --skill arabic-captions --skill arabic-youtube-seo

# ▶️ YouTuber
npx skills add alfaris/full-production-studio --skill studio-director --skill packaging-lead --skill distribution-lead --skill yt-plan --skill yt-script --skill yt-package --skill yt-retention --skill yt-seo --skill yt-chapters --skill yt-edit

# 📱 Reels / TikTok / Shorts
npx skills add alfaris/full-production-studio --skill studio-director --skill style-trainer --skill packaging-lead --skill distribution-lead --skill short-form-video --skill yt-shorts --skill hook-and-headline-writing --skill video-caption-creation --skill reframe-social

# 🎥 Motion designer
npx skills add alfaris/full-production-studio --skill studio-director --skill style-trainer --skill motion-designer --skill sound-designer --skill motion-design --skill remotion-motion-graphics --skill motion-design-html --skill review-loop --skill sound-design --skill arabic-motion-typography

# ✂️ Video editor: learns how YOU edit, per client (Claude Code)
npx skills add alfaris/full-production-studio --skill studio-director --skill style-trainer --skill editor-apprentice --skill colorist --skill sound-designer --skill arabic-transcript-cleanup --skill cutting-rhythm --skill filler-removal --skill captions --skill audio-edit --skill color-grade
```

---

## ⚡ Install

### 1) Any coding agent (Claude Code, Codex, Cursor, Gemini CLI, Copilot …), one command
Uses the open [`skills`](https://github.com/vercel-labs/skills) CLI, which detects the agents you have installed:
```bash
npx skills add alfaris/full-production-studio
```
Install only some skills:
```bash
npx skills add alfaris/full-production-studio --skill yt-script --skill motion-design
```

### 2) Claude Code plugin
```bash
/plugin marketplace add alfaris/full-production-studio
/plugin install full-production-studio@full-production-studio
```

### 3) Install script (copies into your agents' skills folders)
```bash
git clone https://github.com/alfaris/full-production-studio && cd full-production-studio
./scripts/install.sh            # macOS / Linux / Git Bash, every detected agent
./scripts/install.sh claude     # just Claude Code  (~/.claude/skills)
```
```powershell
.\scripts\install.ps1           # Windows PowerShell
.\scripts\install.ps1 -Agent cursor
```
Targets: `claude` → `~/.claude/skills`, `cursor` → `~/.cursor/skills`, `gemini` → `~/.gemini/skills`, `agents` → `~/.agents/skills` (the shared folder that Codex, Cline, Zed, Warp and others read; `codex` is an alias).

**Your own skills are safe:** if you already have a skill with the same name (e.g. your own `captions`), the installer keeps yours and tells you. Add `--force` (`-Force` on Windows) only if you want to replace it.

### 4) Claude.ai (web / desktop app)
Download a skill `.zip` from the [latest release](https://github.com/alfaris/full-production-studio/releases/latest), then go to **Settings → Capabilities → Skills → Upload skill**.

### 5) ChatGPT, Gemini, Claude Projects, or any chat AI
Download a skill `.md` from the [latest release](https://github.com/alfaris/full-production-studio/releases/latest). Each one is a single file with the skill and its reference docs. Paste it into:
- **ChatGPT** → custom GPT → *Instructions* (or upload it as *Knowledge*)
- **Gemini** → Gem → *Instructions*
- **Claude.ai Project** → *Project instructions* / *Project knowledge*

---

## 📚 Skills

<!-- BEGIN:CATALOG -->
### ⭐ Studio originals (17)

_Written for this repo: the studio director that runs the whole pipeline, plus Arabic-first skills for Arab creators_

| Skill | What it does | Source |
|---|---|---|
| [`arabic-captions`](skills/arabic-captions/SKILL.md) | Creates correct Arabic subtitles and burned-in captions. Covers SRT/ASS files, right-to-left punctuation fixes, Arabic font rendering in ffmpeg, line breaking,… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-hooks`](skills/arabic-hooks/SKILL.md) | Writes scroll-stopping Arabic hooks and video openings (first 1–15 seconds) in the creator's own dialect, using formulas proven on Arabic Reels, TikTok, Shorts and… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-market-research`](skills/arabic-market-research/SKILL.md) | Researches the Arabic content market for a niche (what's working on Arabic YouTube, TikTok and Instagram, competitor channels, audience questions, seasonal moments like… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-motion-typography`](skills/arabic-motion-typography/SKILL.md) | Animates Arabic text correctly and beautifully in Remotion, HTML/CSS/GSAP and After Effects-style workflows. Covers right-to-left layout, word-level (never… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-script`](skills/arabic-script/SKILL.md) | Writes complete Arabic video scripts (YouTube long-form, explainers, tutorials, talking-head, faceless) that keep viewers watching, in the creator's dialect, with… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-shorts`](skills/arabic-shorts/SKILL.md) | Plans and writes Arabic short-form videos (Reels, TikTok, YouTube Shorts, Snapchat Spotlight) end-to-end in one pass, covering hook, 20–60 s script, shot list,… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-titles-thumbnails`](skills/arabic-titles-thumbnails/SKILL.md) | Creates Arabic YouTube titles and thumbnail text as a matched pair, handling right-to-left layout, mixed Arabic/English, digit style, length limits, and readability at… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-transcript-cleanup`](skills/arabic-transcript-cleanup/SKILL.md) | Cleans Arabic speech transcripts from Whisper, YouTube auto-captions or other tools. It fixes dialect words the AI turned into فصحى, restores English terms written in… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-voice`](skills/arabic-voice/SKILL.md) | Captures an Arab creator's real speaking voice (dialect, rhythm, signature phrases, code-switching) into a reusable Voice Card, and rewrites stiff or AI-sounding Arabic… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`arabic-youtube-seo`](skills/arabic-youtube-seo/SKILL.md) | Optimizes Arabic YouTube videos for search (keywords across dialects and فصحى, spelling variants, Arabizi, bilingual descriptions, tags, chapters, and hashtags) so… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`colorist`](skills/colorist/SKILL.md) | The studio's Colorist. Owns the color of a video for the studio-director, covering log/HDR conversion, exposure and white balance correction, shot matching, a creative… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`distribution-lead`](skills/distribution-lead/SKILL.md) | The studio's Distribution Lead. Owns stage 7 for the studio-director, covering platform-correct exports, vertical and square versions, cut-downs and repurposed posts, a… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`motion-designer`](skills/motion-designer/SKILL.md) | The studio's Motion Designer. Owns stage 4 (motion graphics) for the studio-director, taking a Motion Brief and delivering a finished motion package (look, storyboard,… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`packaging-lead`](skills/packaging-lead/SKILL.md) | The studio's Packaging Lead. Owns stage 6 for the studio-director, turning the finished video into everything a viewer sees before and around it, which covers the title… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`sound-designer`](skills/sound-designer/SKILL.md) | The studio's Sound Designer. Owns the sound of a video for the studio-director, covering dialogue cleanup, music bed and ducking, sound effects synced to picture and… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`studio-director`](skills/studio-director/SKILL.md) | The director of Full Production Studio. Takes a raw video idea and runs it through the whole pipeline (idea → script → visual plan → motion → edit → captions → export),… | [alfaris](https://github.com/alfaris/full-production-studio) |
| [`style-trainer`](skills/style-trainer/SKILL.md) | Trains the studio on one editing style (the creator's own edits, or an editor's or client's look they have rights to follow) from a folder of reference videos and a… | [alfaris](https://github.com/alfaris/full-production-studio) |

### 💡 Ideas (8)

_Research, strategy, competitor analysis, finding angles_

| Skill | What it does | Source |
|---|---|---|
| [`find-your-margin`](skills/find-your-margin/SKILL.md) | Help a knowledge worker find where their attention earns the fattest margin when combined with AI. Maps their skill stack against AI capabilities to identify… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`invisible-threads`](skills/invisible-threads/SKILL.md) | Discovers non-obvious thematic connections ("invisible threads") across a corpus of essays, articles, or transcripts. | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`seo-research`](skills/seo-research/SKILL.md) | Strategic keyword research and content planning. Use this skill BEFORE writing to identify opportunities, validate topics, and create a research brief. | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`youtube`](skills/youtube/SKILL.md) | The ultimate YouTube creator skill. Covers channel audits, video SEO, retention-engineered scripts, hook writing, thumbnail briefs, content strategy, content calendars,… _Optional Python scripts in execution/ need a YouTube Data API key._ | [AgriciDaniel](https://github.com/AgriciDaniel/claude-youtube) |
| [`yt-audit`](skills/yt-audit/SKILL.md) | Audit a YouTube channel end to end - packaging, consistency, the first fifteen seconds, and what to fix first. Use for "audit my channel", "why isn't my channel… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-plan`](skills/yt-plan/SKILL.md) | Plan a week or a month of YouTube uploads - what to post, when, and in what order, sized to the creator's actual capacity. Use for "plan my week", "content calendar",… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-retention`](skills/yt-retention/SKILL.md) | Read a YouTube Studio audience-retention export and find where viewers actually leave, then say what to change. Use for "why do people stop watching", "my retention is… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-viral`](skills/yt-viral/SKILL.md) | Find what is actually working in the user's niche on YouTube and rank it by how far each video beat its own channel, then name the formula. Use for "what's working… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |

### 📄 Content (30)

_Scripts, hooks, titles, voice, writing for every platform_

| Skill | What it does | Source |
|---|---|---|
| [`ai-tells`](skills/ai-tells/SKILL.md) | Checklist of patterns that make writing sound AI-generated (filler openers, stacked connectors, rule of three, hedging). Use when reviewing or de-AI-ing a draft… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`anti-ai-writing`](skills/anti-ai-writing/SKILL.md) | Transform AI-assisted drafts into authentic, human-sounding content. This skill provides patterns to detect and eliminate AI tells, frameworks for natural writing, and… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`cold-open-creator`](skills/cold-open-creator/SKILL.md) | Create 25-35 second cold opens that hook listeners by dropping them into a specific moment that encapsulates the episode's themes. Merge Descript's character-driven… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`dude-with-sign-writer`](skills/dude-with-sign-writer/SKILL.md) | Creates punchy, conversational one-liners in "Dude With Sign" style - bold statements that challenge norms, validate feelings, or poke fun at everyday truths. Use when… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`email-writing`](skills/email-writing/SKILL.md) | Write authentic, human-sounding emails that build relationships and drive action. This skill should be used when drafting welcome emails, follow-ups, newsletters,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`ghostwriter`](skills/ghostwriter/SKILL.md) | Turn source material (notes, transcripts, outlines) into authentic, human-sounding writing such as newsletters, articles, social posts and emails, using voice… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`hook-and-headline-writing`](skills/hook-and-headline-writing/SKILL.md) | Create attention-grabbing hooks and headlines using 15 proven formulas, sticky techniques, and the 4 U's test. This skill provides systematic frameworks for generating… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`how-newsletters`](skills/how-newsletters/SKILL.md) | Writing style reference based on case studies of successful newsletters. This skill should be used when the user wants to write in the distinctive voice and style of… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`human-writing`](skills/human-writing/SKILL.md) | Transform AI-assisted drafts into authentic, distinctive prose. Use this skill when (1) reviewing or humanizing AI-generated content, (2) writing content that must not… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`meta-ads-creative`](skills/meta-ads-creative/SKILL.md) | Create high-converting Meta (Facebook/Instagram) ad creative using the 6 Elements framework, proven ad formats, and research-driven copywriting. Optimized for lo-fi,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`podcast-blog-post-creator`](skills/podcast-blog-post-creator/SKILL.md) | Transform podcast episodes into compelling, SEO-optimized blog posts in a conversational voice. Creates narrative-driven explainers (~1,000 words) that weave guest… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`podcast-production`](skills/podcast-production/SKILL.md) | Complete workflow for producing podcast episodes from raw transcript to publishable YouTube and social media assets. Four-checkpoint system for strategic… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`seo-content-writer`](skills/seo-content-writer/SKILL.md) | Write SEO-optimized content that ranks AND reads like a human wrote it. Use this skill AFTER completing research with `seo-research` skill. | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`short-form-video`](skills/short-form-video/SKILL.md) | Create short-form video content (Reels, TikTok, Shorts) using practitioner methodology. Covers production workflow from concept to publish, hook construction, format… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`social-content-creation`](skills/social-content-creation/SKILL.md) | Transform newsletters, articles, and podcasts into platform-optimized social posts using 180+ proven templates. This skill uses the framework fitting method to extract… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`text-content`](skills/text-content/SKILL.md) | Create high-performing text posts for social media using framework fitting method. 360+ proven templates across LinkedIn, X, Facebook, and Instagram. Progressive… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`transcript-polisher`](skills/transcript-polisher/SKILL.md) | Transform raw podcast transcripts into polished, readable documents. This skill removes filler words, fixes grammar, adds structure, and preserves authentic voice. Use… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`video-caption-creation`](skills/video-caption-creation/SKILL.md) | Create on-screen text hooks and captions for short-form video clips. Built around the Complementarity Principle - on-screen text should ADD to what the viewer hears,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`voice-pirate-wires`](skills/voice-pirate-wires/SKILL.md) | Write in the Pirate Wires style - authentic, conversational, contrarian. This voice is direct and confident with irreverent humor, takes obvious-but-unsaid positions,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`writing-style`](skills/writing-style/SKILL.md) | Prose and voice standards (anti-AI patterns, voice principles, sentence style) originally written for another team's newsletter. Use when the user asks for a style pass… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`x-article-converter`](skills/x-article-converter/SKILL.md) | Convert blog posts or newsletters into X/Twitter articles with handles inserted and a posting strategy. Use when the user wants to turn an article into X content,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`x-posting`](skills/x-posting/SKILL.md) | Post and schedule content to X/Twitter. Use when batch processing social posts, promoting podcasts/blogs, or scheduling content. Handles guest tagging, template… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`youtube-script-writer`](skills/youtube-script-writer/SKILL.md) | Write a high-retention YouTube script — explainer, tutorial, video essay, review, or talking head — on the packaging then cold-open then value-stack then retention… | [mohitagw15856](https://github.com/mohitagw15856/pm-claude-skills) |
| [`youtube-title-creator`](skills/youtube-title-creator/SKILL.md) | Generate high-CTR YouTube titles and thumbnails using framework fitting method. Match content to 119 proven formulas from Creator Hooks, apply psychological principles,… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`yt-chapters`](skills/yt-chapters/SKILL.md) | Write YouTube chapters from a transcript, validated against YouTube's own rules so they actually render. Use for "add chapters", "timestamps", "break this video into… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-comment`](skills/yt-comment/SKILL.md) | Draft replies to YouTube comments in the creator's voice, triaged by which ones are worth answering. Use for "reply to my comments", "handle the comment section",… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-package`](skills/yt-package/SKILL.md) | Write and lint the title and thumbnail for a YouTube video as one pairing, checking truncation, duplication and vagueness before publish. Use for "title ideas", "what… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-script`](skills/yt-script/SKILL.md) | Write a YouTube video script from a raw idea - hook options off 21 formulas, scored, then the full spoken script with the retention beats marked. Use whenever the user… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-seo`](skills/yt-seo/SKILL.md) | Write the description, tags and search-facing text for a YouTube video, aimed at the query a real person types. Use for "write my description", "tags", "SEO", "help… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |
| [`yt-shorts`](skills/yt-shorts/SKILL.md) | Find the Shorts hiding inside a long video and write them, using the transcript to pick self-contained moments. Use for "cut this into shorts", "clip this", "repurpose… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |

### 🎥 Motion (10)

_Motion graphics, animation taste, Remotion, sound design, visuals_

| Skill | What it does | Source |
|---|---|---|
| [`motion-design`](skills/motion-design/SKILL.md) 🧰 | Taste rules for Remotion motion graphics — timing, easing, springs, typography, color, texture, and scene continuity, with concrete numbers. Use whenever you create,… | [whaleyxbt](https://github.com/whaleyxbt/claude-motion) |
| [`motion-design-html`](skills/motion-design-html/SKILL.md) | Code-only motion design pipeline (no After Effects) for Raphaël / Howseen: launch films, showreels, product promos, LinkedIn/X videos, meme clips. Use when asked to… _Needs Node + Playwright + ffmpeg (and Python for the helper scripts)._ | [howseen-ai](https://github.com/howseen-ai/claude-motion-design) |
| [`nano-banana-image-generator`](skills/nano-banana-image-generator/SKILL.md) | Generate AI images using Nano Banana Pro (Gemini). Use this skill when the user needs images - thumbnails, social posts, blog headers, or creative visuals. Follows an… _Needs a Google Gemini API key._ | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`remotion-graphics`](skills/remotion-graphics/SKILL.md) 🧰 | Create ANIMATED motion graphics — kinetic word-by-word captions, animated lower-thirds/name tags, branded intro/outro title cards, data-driven graphics (count-ups,… | [agamm](https://github.com/agamm/video-agent) |
| [`remotion-motion-graphics`](skills/remotion-motion-graphics/SKILL.md) | Create and edit motion graphics videos with Remotion (React): intros and outros, logo animations, promos, text animations, captions on footage, and compositing images… | [haidrrrry](https://github.com/haidrrrry/claude-remotion-skill) |
| [`review-loop`](skills/review-loop/SKILL.md) 🧰 | Visual self-review loop for motion graphics — render a draft, build contact sheets at every timeline beat, look at them, critique against a checklist, fix, repeat. Use… | [whaleyxbt](https://github.com/whaleyxbt/claude-motion) |
| [`sound-design`](skills/sound-design/SKILL.md) 🧰 | Procedural sound design with the sfx engine — writing a cue sheet against a video's timeline, which sound goes with which visual event, gain hierarchy, panning, musical… | [whaleyxbt](https://github.com/whaleyxbt/claude-motion) |
| [`video-overlay`](skills/video-overlay/SKILL.md) 🧰 | Composite a graphic onto video — text, a logo/image, a static transparent PNG, or an animated effect — and place it accurately, including locking it to a moving subject… | [agamm](https://github.com/agamm/video-agent) |
| [`video-transitions`](skills/video-transitions/SKILL.md) 🧰 | Join two clips with a visible transition effect (wipe, slide, dissolve, pixelize, circle open/close, fade-to-black, etc.) using ffmpeg xfade. Use whenever the user… | [agamm](https://github.com/agamm/video-agent) |
| [`web-sims`](skills/web-sims/SKILL.md) 🧰 | Build a simulation-style video (agents, particles, 3D machines, fly-throughs) as one HTML page whose render(t) is a pure function of time, then capture it frame by… | [whaleyxbt](https://github.com/whaleyxbt/claude-motion) |

### ✨ Pro (13)

_Editing, captions, color, reframing, clips and post-production_

| Skill | What it does | Source |
|---|---|---|
| [`audio-edit`](skills/audio-edit/SKILL.md) | Clean up or mix a video's audio track — normalize loudness, reduce background noise/hiss, or add background music (optionally ducked under speech). Use whenever the… | [agamm](https://github.com/agamm/video-agent) |
| [`captions`](skills/captions/SKILL.md) 🧰 | Add subtitles/captions to a video — burn them into the picture, or export an .srt/.vtt file (for YouTube etc.). Use whenever the user wants captions, subtitles,… | [agamm](https://github.com/agamm/video-agent) |
| [`color-grade`](skills/color-grade/SKILL.md) 🧰 | Color-grade a video — apply a cinematic look / LUT, or generate and compare candidate looks for the user to pick. Use whenever footage looks flat/muted/cold and needs… | [agamm](https://github.com/agamm/video-agent) |
| [`cutting-rhythm`](skills/cutting-rhythm/SKILL.md) 🧰 | Make an edit feel flowing, natural and snappy rather than merely accurate — split edits (J/L cuts), where to place a cut relative to speech and motion, how long to hold… | [agamm](https://github.com/agamm/video-agent) |
| [`editor`](skills/editor/SKILL.md) 🧰 | Turn raw footage into a finished edit in a specific genre/format — montage, documentary, tutorial, news, workshop, vlog, trailer, explainer. Use whenever the user wants… | [agamm](https://github.com/agamm/video-agent) |
| [`editor-apprentice`](skills/editor-apprentice/SKILL.md) | Turns Claude into a video editor's apprentice. Claude asks the editor to teach it how they work with each client, splits that workflow into stages, works the stages the… _Claude Code only; needs Python 3.10+, ffmpeg and faster-whisper (asks before installing)._ | [hamzts1412-web](https://github.com/hamzts1412-web/editor-apprentice) |
| [`edl-edit`](skills/edl-edit/SKILL.md) 🧰 | Build a multi-clip edit as an auditable JSON "edit decision list" (EDL) — a list of clips with source/in/out and a written rationale per pick — that one command renders… | [agamm](https://github.com/agamm/video-agent) |
| [`filler-removal`](skills/filler-removal/SKILL.md) 🧰 | Remove filler words and disfluencies (um, uh, like, you know, basically) from a talking-head video so it sounds like they were never said. Use whenever the user wants… | [agamm](https://github.com/agamm/video-agent) |
| [`grok-video-edit`](skills/grok-video-edit/SKILL.md) 🧰 | Apply AI-generated visual edits to video using xAI / Grok — change object colors, add effects (smoke, fire, sparkles), restyle scenes, or alter what's in a clip ("make… | [agamm](https://github.com/agamm/video-agent) |
| [`reframe-social`](skills/reframe-social/SKILL.md) 🧰 | Reframe a video to a different aspect ratio for social platforms — vertical 9:16 (Reels/Shorts/TikTok), square 1:1, or 4:5 portrait — from horizontal source. Use… | [agamm](https://github.com/agamm/video-agent) |
| [`youtube-clip-extractor`](skills/youtube-clip-extractor/SKILL.md) | Download YouTube videos, identify compelling clips from transcripts, cut clips with ffmpeg, and generate platform-optimized on-screen text and captions. Complete… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`youtube-downloader`](skills/youtube-downloader/SKILL.md) | Download YouTube video transcripts when user provides a YouTube URL or asks to download/get/fetch a transcript from YouTube. Also use when user wants to transcribe or… | [cdeistopened](https://github.com/cdeistopened/content-os) |
| [`yt-edit`](skills/yt-edit/SKILL.md) | Turn a raw recording's transcript into an edit decision list - dead air, filler cues and retakes, with timecodes. Use for "edit this", "cut the dead space", "tighten… | [Jakeschincariol](https://github.com/Jakeschincariol/youtube-agent-skill) |

🧰 = needs its upstream toolkit repo cloned (the guidance itself works anywhere).
<!-- END:CATALOG -->

---

## 🔄 Updating from upstream

Upstream skills are copied from the original MIT-licensed repos, unmodified except where noted, and each repo is pinned to an exact commit in [`sources.json`](sources.json). Skills written for this repo (the director and the Arabic skills) live in [`originals/`](originals); edit them there, not in `skills/`.
To pull newer versions, change a `ref` in `sources.json`, then run:
```bash
python scripts/studio.py sync    # re-copy skills, regenerate both READMEs + AGENTS.md + catalog.json
python scripts/studio.py check   # validate every SKILL.md
```
Each skill folder includes `UPSTREAM.md` (source, commit, any changes) and `LICENSE.txt`. Push a tag like `v1.1.0` and GitHub Actions publishes the release files.

## 🙏 Credits

The director and the Arabic-first skills are original to this repo. Everything else is a curated bundle, and all credit goes to the original authors:

| Repo | Author | License |
|---|---|---|
| [youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) | Jake Schincariol | MIT |
| [claude-youtube](https://github.com/AgriciDaniel/claude-youtube) | Agrici Daniel | MIT |
| [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) (youtube-script-writer) | Mohit Aggarwal | MIT |
| [claude-motion](https://github.com/whaleyxbt/claude-motion) | whaleyxbt | MIT |
| [claude-motion-design](https://github.com/howseen-ai/claude-motion-design) | Howseen | MIT |
| [claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) | haidrrrry | MIT |
| [video-agent](https://github.com/agamm/video-agent) | agamm | MIT |
| [content-os](https://github.com/cdeistopened/content-os) | cdeistopened | MIT |
| [editor-apprentice](https://github.com/hamzts1412-web/editor-apprentice) | Hamza Sayed | MIT |

Full license texts are in [`THIRD_PARTY_LICENSES/`](THIRD_PARTY_LICENSES). The packaging (scripts, READMEs, installers) is MIT; see [`LICENSE`](LICENSE).
