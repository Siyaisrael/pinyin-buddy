<div align="center">

# Pinyin Mandarin Practice Buddy

**Spoken-first Mandarin practice — no Hanzi required.**

[![Live App](https://img.shields.io/badge/Live_App-Launch_Now-0d9488?style=flat-square)](https://siyaisrael.github.io/pinyin-buddy/)
[![Version](https://img.shields.io/badge/version-v1.1-0f172a?style=flat-square)](#changelog)
[![UI](https://img.shields.io/badge/UI-100%25_Hanzi--Free-14b8a6?style=flat-square)](#features)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-334155?style=flat-square)](#run-locally-or-host-your-own)
[![Content](https://img.shields.io/badge/content-includes_18%2B-b91c1c?style=flat-square)](#content-notice-18)

**[Open Live App](https://siyaisrael.github.io/pinyin-buddy/)** · **[Explore Source (`index.html`)](./index.html)** · **[Report or Suggest Phrases](https://github.com/siyaisrael/pinyin-buddy/issues)**

</div>

---

An interactive, single-file Mandarin learning chatbot built for learners who want to speak and understand Pinyin fast without getting bogged down in Chinese characters. Open it in any desktop or mobile browser, search English or Pinyin (tone marks optional), tap **🔊** to hear Mandarin audio, and drill yourself with forward and reverse quizzes.

## Features

- **100% Hanzi-Free Interface:** Every screen, card, phrase list, and quiz uses clean Pinyin and English only. Characters stay hidden inside each entry's `tts` field solely for the speech engine.
- **Built-In Mandarin Audio & Speed Control:** Tap **🔊** next to any phrase, tone, sound example, self-intro line, or quiz prompt to hear Mandarin read aloud via the browser's Web Speech API. Toggle **`1× Speed` / `0.7× Slow`** in the header for slower listening practice.
- **Complete Pinyin Reference Map:** Dedicated cards for all **4 tones + neutral tone**, **23 initials**, **36 finals**, **9 core tone-change & spelling rules**, **tricky English sound pairs**, and **59 individual sound guides** with audio demos.
- **Tone-Tolerant Search:** Search in English or Pinyin without typing tone marks or apostrophes (`ni hao`, `wo tongyi`, `xian`, `water`, `audit`). Exact matches appear first (up to 3 hits).
- **Forward & Reverse Quiz Modes:** Drill Pinyin → English (`quiz`, `quiz food`, `quiz work`) or English → Pinyin (`quiz pinyin`), complete with `hint`, `stop`, and live session score tracking.
- **Editable "About Myself" Template:** Update one `myProfile` object at the top of `<script>` to personalize self-introduction phrases and full-intro audio.
- **Zero Build Tools or Dependencies:** Everything—HTML, CSS, phrase bank, speech engine, quiz logic, and the **SI** 4-tone wave creator signature—lives in one self-contained `index.html`.

## Content Notice (18+)

This repository is public and includes a **Sex & Intimacy (Explicit / 18+)** category (`sex`, 36 entries) containing direct adult vocabulary, explicit slang, anatomical terms, sensation/climax phrases, protection, and consent check-ins alongside the everyday and romantic categories. It is intended strictly for consenting adults.

## Phrase Bank Overview

**146 entries across 11 categories** (quick-tap pills in the chat bar):

| Category | Command | Entries | Covers |
| :--- | :--- | :---: | :--- |
| Greetings & Courtesies | `greetings` | 17 | Hello/formal, thanks, sorry, goodbyes |
| About Myself | `myself` | 14 | Full intro script, name, country, job, hobbies |
| Core Keywords & Pronouns | `keywords` | 14 | Pronouns, yes/no, have, want, buy/sell |
| Everyday Conversation | `convo` | 13 | Agree/disagree, slower, repeat, meanings, help |
| Question Words | `questions` | 9 | What, who, where, when, why, how, `...ma?` |
| Food, Drink & Shopping | `food` | 12 | Ordering, water/tea/coffee, bill, prices |
| Time & Days | `time` | 6 | Today/tomorrow/yesterday, parts of day, weekdays |
| Work & Business | `work` | 9 | Meetings, reports, audits, busy/tired, `jiāyóu` |
| Numbers (0–10,000) | `numbers` | 4 | Zero, 1–5, 6–10, tens/hundreds/10,000 |
| Love & Romance | `love` | 12 | Affection, flirting, dating, hugs, kissing |
| Sex & Intimacy (Explicit / 18+) | `sex` | 36 | Desire, acts, slang & anatomy, climax, protection, consent |
| **Total** | **`list`** | **146** | |

## Commands Quick Reference

| Action | Commands |
| :--- | :--- |
| **Pinyin Basics** | `pinyin`, `tones`, `initials`, `finals`, `rules`, `pairs` |
| **Individual Sound Guide** | `zh`, `ch`, `sh`, `q`, `x`, `ü`, `ian`, `ong` — or `sound b`, `pronounce g` for single letters |
| **Categories** | `myself`, `greetings`, `keywords`, `convo`, `questions`, `food`, `time`, `work`, `numbers`, `love`, `sex`, `list`, `list <category>` |
| **Friendly Aliases** | `romance` / `dating` / `crush` → `love` · `intimacy` / `adult` / `bedroom` / `nsfw` / `18+` → `sex` |
| **Quizzes** | `quiz`, `quiz <category>` (e.g., `quiz food`, `quiz love`), `quiz pinyin` (reverse mode) |
| **During a Quiz** | `hint` (tone/usage tip), `stop` (exit quiz) |
| **App Info & Utilities** | `score`, `help`, `creator` (opens the Creator Card & sign-off audio) |

## Personalize "About Myself"

Open `index.html` and edit the `myProfile` block near the top of the `<script>` tag:

```javascript
const myProfile = {
  name: "[Your Name]",
  country: "South Africa",
  countryPinyin: "Nánfēi",
  countryTts: "南非",
  city: "[Your City]",
  job: "consultant",
  jobPinyin: "gùwèn",
  jobTts: "顾问",
  field: "food safety",
  fieldPinyin: "shípǐn ānquán",
  fieldTts: "食品安全",
  language: "English",
  languagePinyin: "Yīngyǔ",
  languageTts: "英语",
  hobby: "coffee and tea",
  hobbyPinyin: "kāfēi hé chá",
  hobbyTts: "咖啡和茶"
};
```

> **Privacy tip:** Because GitHub Pages requires a public repository on the free tier, keep placeholder values (`[Your Name]`, `[Your City]`) in public forks—only swap in personal details on a private local copy.

## Run Locally or Host Your Own

**Run locally**
1. Click **Code → Download ZIP** (or clone this repo).
2. Double-click `index.html` to open it in Chrome, Edge, or Safari—no server or install required.

**Host on GitHub Pages**
1. Fork this repository (or upload `index.html` to the root of a new public repo).
2. Go to **Settings → Pages → Build and deployment**.
3. Set **Source** to *Deploy from a branch*, **Branch** to `main`, folder to `/ (root)`, and click **Save**.
4. Your live copy publishes to `https://<your-username>.github.io/<repo-name>/` within 1–2 minutes.

## Browser Audio Note

Speech playback uses your device's built-in Mandarin (`zh-CN` / Simplified Chinese) voice. If audio sounds missing or displays a banner warning:

- **Windows:** *Settings → Time & language → Speech → Add voices → Chinese (Simplified)*.
- **macOS / iOS:** *Settings → Accessibility → Spoken Content → Voices → Chinese (China mainland)*.
- **Android:** *Settings → System / Accessibility → Text-to-speech output → Google Speech Services → Chinese (China)*.

Note that a few built-in voices may skip or misread rare explicit characters; standard and clinical entries generally play back cleanly.

## Changelog

- **v1.1**
  - Added **Mandarin audio playback (`🔊`)** across phrases, tones, sound guides, intro lines, and quizzes, with **`1×` / `0.7×` speed toggle** and automatic `zh-CN` voice fallback.
  - Added **Love & Romance** (12 entries) and **Sex & Intimacy (Explicit / 18+)** (36 entries), expanding the bank to **146 entries across 11 categories** with friendly keyword aliases.
  - Added the **Siyaisrael creator signature** (source banner, author meta tag, `SI` + 4-tone wave footer, interactive `creator` card, and DevTools console badge).
- **v1.0**
  - Initial public launch on GitHub Pages with full Pinyin reference cards, 9 categories, customizable `myProfile`, smart tone-insensitive search, and forward/reverse quizzes.

## Roadmap

- Optional **18+ Unlock** toggle to hide/reveal the explicit category on demand
- Private in-app **Profile Settings** saved locally via `localStorage`
- Installable offline **PWA** (`manifest.json`, `sw.js`, and app icons)

## Creator

<div align="center">

**SI · Built by [Siyaisrael](https://github.com/siyaisrael/pinyin-buddy)** · v1.1 · © 2026

*Xièxie nǐ! Jiāyóu!* (Thank you — keep going!)

</div>
