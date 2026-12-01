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
  <a href="https://youtu.be/m4W5PU3zmM0"><b>Intro video</b></a>
</p>

---

## At a glance

| | |
|---|---|
| **Period** | Sep 29 – Oct 21, 2026 (about 3 weeks, solo) |
| **Type** | Personal portfolio project · planning, design, development and deployment |
| **Platforms** | Web (desktop and mobile) · Android app · Chrome extension |
| **Stack** | Next.js 16 · React 19 · TypeScript · three.js / React Three Fiber · Google Gemini (analysis + Live voice) · Vercel |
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
| **Four characters** | Each has its own personality, so they react a little differently to the same words. |
| **Android app** | Use it as an app on your phone too. |
| **Korean / English** | Switches both the UI and the speech recognition language. |

## Characters

| <img src="assets/character-joy.png" width="180"/> | <img src="assets/character-rever.png" width="180"/> | <img src="assets/character-alex.png" width="180"/> | <img src="assets/character-harley.png" width="180"/> |
|:---:|:---:|:---:|:---:|
| **Joy**<br/>Empathetic and quick to react | **Rever**<br/>Calm and composed | **Alex**<br/>Chic, hip and laid-back | **Harley**<br/>Charismatic and full of fun |

Each of the four characters has a personality of its own, so they react a little differently even to the same story.

<p align="center"><img src="assets/mobile-characters.png" width="300" alt="Mobile screen: choosing a character"/></p>

## What I cared about

- **Reacting as the listener** — rather than copying the emotion in the words, it works out what face the person hearing them would make.
- **Feeling alive** — movements don't loop mechanically, and it keeps moving naturally even when nothing is happening.
- **Keeping pace with the conversation** — expressions don't lag or cut off awkwardly while the conversation is going.
- **Free, and never stuck** — it runs at no cost, and the character keeps reacting even when something goes wrong.
- **Premium features without payments** — for live AI chat, you can request a partner code and receive it by email once the operator approves it.
- **The same reactions, whatever the conversation** — conversation sources (Gemini Live over WebSocket, OpenAI Realtime over WebRTC, the Chrome extension over postMessage) share one `ConversationSource` interface, so the character reacts the same way whatever the source.
- **Respecting privacy** — it asks for consent before any conversation leaves your device.

## Try it

- **Web:** https://hello-resona.vercel.app (Chrome on desktop or mobile recommended; allow the mic when asked)
- **Live chat with AI:** in the app, open "Live chat with AI" and request a partner code; once the operator approves it, you'll receive it by email.
- **Android app or source code access:** please get in touch.

## Contact

Yeji Yeo · yejiyeo@gmail.com
