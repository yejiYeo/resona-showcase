<p align="right"><b>English</b> | <a href="README.kr.md">한국어</a></p>

<p align="center">
  <img src="assets/app-icon.png" width="96" alt="Resona app icon" />
</p>

<h1 align="center">Resona</h1>

<p align="center">
  <b>A 3D character that listens to what you say and reacts the way a listener would</b>
</p>

<p align="center">
  <a href="https://hello-resona.vercel.app"><b>▶ Website</b></a> ·
  <a href="https://youtu.be/m4W5PU3zmM0"><b>Intro video</b></a> ·
  <a href="https://github.com/yejiYeo/resona-showcase/blob/main/assets/guide-ko.mp4"><b>User guide video (Korean)</b></a>
</p>

<p align="center">
  <a href="https://github.com/yejiYeo/resona-showcase/blob/main/assets/guide-ko.mp4"><img src="assets/guide-ko.png" width="560" alt="Watch the Resona user guide video" /></a>
</p>

---

## At a glance

| | |
|---|---|
| **Period** | Since Sep 29, 2026, still improving (solo) |
| **Type** | Personal portfolio project · planning, design, development and deployment |
| **Platforms** | Web (desktop and mobile) · Android app · Chrome extension |
| **Stack** | Next.js 16 · React 19 · TypeScript · three.js / React Three Fiber · Google Gemini (analysis + Live voice) · A2UI 1.0 · MCP · Vercel |
| **Source code** | Private repository. Review access is available on request. |

## What it is

Most "emotion avatars" mirror **the emotion of the sentence**: write "I failed my exam" and the avatar looks sad.
Resona shows **how the person hearing it would react**. The same words can make a listener worried, sympathetic or surprised.

The character doesn't just change its face; it moves like **someone who is actually listening**.

- While you talk, it keeps eye contact, turns one ear toward you, and nods when you pause.
- When it hears something, it reacts with its face and body, the way a real person would.
- When the conversation dies down, it may look bored or start doing something else.

## Features

| Feature | Description |
|---|---|
| **Text and voice input** | Type or speak into the mic; it follows the flow of the conversation and its expression changes. |
| **Live voice chat with AI** | Talk with an AI by voice inside the app. The character listens in on you and the AI and reacts. |
| **Use alongside ChatGPT** | With the Chrome extension, Resona sits in a side panel and listens and reacts while you chat with ChatGPT. *(Personal and test use only until the terms of service are reviewed.)* |
| **Things to do together** | Rock paper scissors, Would you rather, weather and the bamboo forest, one tap each. No access code needed. |
| **Voice commands** | During a live chat, say "let's play rock paper scissors", "change the character" or "close that window" and the app does it. |
| **Cards that follow the conversation (A2UI)** | During a live chat, a mood summary or a character picker appears next to the face. |
| **Four characters, two looks** | Each has its own personality, so they react a little differently to the same words. A switch at the top changes between **Character** (a clay figure) and **Person** (a human face). |
| **Android app** | Use it as an app on your phone too. |
| **Korean / English** | Switches both the UI and the speech recognition language. |

## Characters

| <img src="assets/mascot-joy.png" width="180"/> | <img src="assets/mascot-rever.png" width="180"/> | <img src="assets/mascot-alex.png" width="180"/> | <img src="assets/mascot-harley.png" width="180"/> |
|:---:|:---:|:---:|:---:|
| <img src="assets/character-joy.png" width="180"/> | <img src="assets/character-rever.png" width="180"/> | <img src="assets/character-alex.png" width="180"/> | <img src="assets/character-harley.png" width="180"/> |
| **Joy**<br/>Empathetic and quick to react | **Rever**<br/>Calm and composed | **Alex**<br/>Chic, hip and laid-back | **Harley**<br/>Charismatic and full of fun |

The top row is Character, the default look; the bottom row is Person. The clay characters have no model file: they are built in code from Three.js primitives.
The human face model is downloaded only when you choose Person.

## Things to do together: games, weather, bamboo forest

| <img src="assets/home-en.png" width="200" alt="Home"/> | <img src="assets/rps-en.png" width="200" alt="Rock paper scissors"/> | <img src="assets/balance-en.png" width="200" alt="Would you rather"/> | <img src="assets/bamboo-en.png" width="200" alt="Bamboo forest"/> |
|:---:|:---:|:---:|:---:|
| Home | Rock paper scissors | Would you rather | Bamboo forest |

- **Rock paper scissors** — code picks the character's hand at random, not the AI. It never looks at yours first, so the game is fair. The character is thrilled to win and sulks when it keeps losing.
- **Would you rather** — pick one of two, and the character tells you what it thinks.
- **Weather** — the weather and fine-dust level (Korean grades) for a place, with data from Open-Meteo.
- **Bamboo forest** — named after the Korean idiom for a place to say what you can't say elsewhere. Your words pile up line by line until you press "Let it go" and they fly away. The character reacts to the whole story as you write, and Resona does not store it.

## A2UI: the conversation builds the screen

[A2UI](https://a2ui.org) is an open specification in which an agent sends UI as **data (JSON)** instead of code, and the app draws it with its own components.
Resona uses A2UI 1.0 in two places.

<p align="center"><img src="assets/a2ui-cards.png" width="520" alt="A conversation mood card and a character picker drawn with A2UI"/></p>
<p align="center"><sub>The mood card ("There was happy news") and the character picker, made from a sample conversation on a developer page</sub></p>

```mermaid
flowchart LR
  A[A conversation turn] --> B[MCP client]
  B -->|tools/call| C[Resona MCP server]
  C -->|A2UI messages| D[Validation]
  D --> E[Card next to the face]
  E -->|button press| B
```

- **Live chat cards** — when a turn ends, an MCP tool returns a mood summary or a character picker as A2UI messages. Pressing a button on the card goes back the same way and changes the app.
- **Activity cards** — the games, weather and bamboo forest cards use the same A2UI components. They are built inside the app, so they need no server.
- **Known components only** — the app draws only what is in Resona's own catalog, and rejects malformed messages and actions that aren't allowed.
- **No extra AI cost** — cards come from rules and templates, with no additional LLM call to create them. Voice commands use function calling in the Gemini Live session that is already open.

## What I cared about

- **Reacting as the listener** — rather than copying the emotion in the words, it works out what face the person hearing them would make.
- **Feeling alive** — movements don't loop mechanically, and it keeps moving naturally even when nothing is happening.
- **Keeping pace with the conversation** — expressions don't lag or cut off awkwardly while the conversation is going.
- **Free, and never stuck** — it runs at no cost, and the character keeps reacting even when something goes wrong.
- **Premium features without payments** — for live AI chat, you can request an access code and receive it by email once the operator approves it.
- **The same reactions, whatever the conversation** — conversation sources (Gemini Live over WebSocket, OpenAI Realtime over WebRTC, the Chrome extension over postMessage) share one `ConversationSource` interface, so the character reacts the same way whatever the source.
- **Respecting privacy** — it asks for consent before any conversation leaves your device.

## Try it

- **Web:** https://hello-resona.vercel.app (Chrome on desktop or mobile recommended; allow the mic when asked)
- **Live chat with AI:** in the app, open "Live chat with AI" and request an access code; once the operator approves it, you'll receive it by email.
- **Android app or source code access:** please get in touch.

## Contact

Yeji Yeo · yejiyeo@gmail.com
