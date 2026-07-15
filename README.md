<div align="center">

<img src="assets/hero.svg" alt="The Styfinity LinkedIn Content Engine" width="100%">

<br/>

**Write 5 LinkedIn posts a week in your voice, entirely inside Claude Code.**
Ten skills that draft the posts, score every hook, and strip every AI tell. Built so a sub-5k account wins distribution on the hook and the frequency, not the follower count.

[![License: MIT](https://img.shields.io/badge/License-MIT-06B6D4.svg)](LICENSE)
[![Node](https://img.shields.io/badge/node-18%2B-0E1B3C.svg)](package.json)
![Skills](https://img.shields.io/badge/skills-10%20%2B%201%20conductor-7C3AED.svg)
![Playbooks](https://img.shields.io/badge/playbooks-3-7C3AED.svg)
![Posts](https://img.shields.io/badge/output-5%20posts%20%2F%20week-10B981.svg)
![Send](https://img.shields.io/badge/nothing%20posts%20on%20its%20own-draft--first-10B981.svg)
[![Built for Claude Code](https://img.shields.io/badge/built%20for-Claude%20Code-0E1B3C.svg)](https://claude.com/claude-code)

</div>

---

> **Here is what nobody with a big account will tell you.**
> On LinkedIn, reach is not gated by your follower count. It is gated by two things: how hard your hook stops the scroll, and how often you show up.
>
> A 2k account with a killer hook out-travels a 50k account with a boring one, every time. So if you are under 5k, you do not need more followers to get distribution. You need better hooks, posted more often, that actually sound human.
>
> That is the entire job of these 10 skills.

```
/linkedin-post-writer     Draft a viral-ready post on 1 of 10 hook formulas
/linkedin-hook-lab        Ten scored hooks for one idea, keep the best two
/linkedin-humanizer       Strip the em-dashes, AI vocab, and every robot tell
/linkedin-content-calendar  Five posts, mapped to five lanes, before Monday
```

> **Draft-first by design.** Every skill drafts. You read it, you approve it, you post it. Nothing in this repo touches your LinkedIn account. No pods, no bots, no scraping, no guaranteed viral. Anyone promising overnight reach is selling you a throttled account.

---

## The 60-second start

```bash
# 1. Add the engine to Claude Code
/plugin marketplace add styfinity/linkedin-content-engine
/plugin install linkedin-content-engine@styfinity

# 2. Build your brief once (ICP, voice, offer, buyer pains)
/linkedin-onboard

# 3. Write your first post
/linkedin-post-writer
```

That is the whole setup. A SessionStart hook loads your brief into every session from then on, so every one of the ten skills writes in your voice, for your ICP, with your offer, without you re-explaining a thing.

Want to try before you install? `claude --plugin-dir ./linkedin-content-engine`

---

## Why this works for a small account

Distribution on LinkedIn is a loop, and follower count is not the lever. The lever is the two inputs you actually control: the hook, and the frequency.

```mermaid
flowchart LR
    I["💡 One idea"] --> H["🪝 Hook scored<br/>best of ten"]
    H --> P["📝 Post drafted<br/>in your voice"]
    P --> C["🧹 AI tells stripped"]
    C --> D(["🚀 Distribution<br/>reach on merit"])
    D -. "what hit + what died" .-> A["🔬 Autopsy"]
    A -. "sharper next week" .-> H

    style I fill:#13224A,stroke:#7C3AED,color:#fff
    style H fill:#0E1B3C,stroke:#06B6D4,color:#fff
    style P fill:#0E1B3C,stroke:#06B6D4,color:#fff
    style C fill:#0E1B3C,stroke:#06B6D4,color:#fff
    style A fill:#0E1B3C,stroke:#06B6D4,color:#fff
    style D fill:#06B6D4,stroke:#06B6D4,color:#06223a
```

Five posts a week keeps the top of the loop full. The hook lab and the humanizer make each one earn its reach. The autopsy makes next week's hooks sharper instead of lazier. That compounding is how a sub-5k account starts eating reach that used to belong to accounts ten times its size.

---

## The 4 you will live in

| Skill | What it does |
|---|---|
| **`/linkedin-post-writer`** | Drafts a viral-ready post using one of 10 proven hook formulas, sized 900 to 1,300 characters, every output shown as a draft before anything touches LinkedIn. |
| **`/linkedin-hook-lab`** | Ten scored hook variants for one idea, keeps the best two. The hook is 80% of the reach, so this is where a small account wins or loses. |
| **`/linkedin-humanizer`** | Strips em-dashes, banned AI vocabulary, rule-of-three lists, and fake-candid openers out of any draft before you publish. |
| **`/linkedin-content-calendar`** | A week of 5 posts mapped across your revenue lanes, so you never stare at a blank page on a Sunday night. |

---

## All 10 content skills

| Command | What it does |
|---|---|
| `/linkedin-post-writer` | Viral-ready post, 10 hook formulas, drafted not posted |
| `/linkedin-hook-lab` | Ten scored hook variants for one topic, picks the best two |
| `/linkedin-humanizer` | Strips em-dashes, AI vocab, rule-of-three, fake-candid openers |
| `/linkedin-voice-profiler` | Reads your past posts and DMs, builds your voice profile |
| `/linkedin-content-calendar` | A week of 5 posts across your revenue lanes |
| `/linkedin-story-miner` | Mines your work for anonymised, post-worthy proof |
| `/linkedin-carousel-writer` | Turns a post into saveable carousel slides that mirror it |
| `/linkedin-comment-engine` | Authority comments to leave on bigger accounts to borrow their audience |
| `/linkedin-repurposer` | One asset into a week of content |
| `/linkedin-post-autopsy` | Why a post over or under-performed, and the one fix |

**Plus one conductor:** `/linkedin-onboard` builds your whole brief in one pass (ICP, voice, offer, pains). A `SessionStart` hook then loads that brief into every session automatically.

---

## What is under the hood

```mermaid
flowchart TD
    Brief["🧠 linkedin-brief.md<br/>ICP · voice · offer · pains"] --> Skills
    subgraph Skills["11 skills running in Claude Code"]
      direction LR
      Write["📝 Write<br/>post-writer · hook-lab · calendar"]
      Feed["🍲 Feed<br/>story-miner · repurposer · voice-profiler"]
      Sharpen["🔬 Sharpen<br/>humanizer · autopsy · carousel · comment"]
    end
    Skills --> Approve{"✅ You approve<br/>every draft"}
    Approve --> LI[("🔵 You paste it to LinkedIn<br/>on your own account, when you choose")]

    style Brief fill:#13224A,stroke:#7C3AED,color:#fff
    style Skills fill:#0A1024,stroke:#26396B,color:#9FB1D2
    style Approve fill:#0E1B3C,stroke:#10B981,color:#fff
    style LI fill:#06B6D4,stroke:#06B6D4,color:#06223a
```

**The skills are the brain.** They mine, draft, score, and diagnose. They run with zero setup off pasted data, and they never touch your account. There is no send layer in this repo by design. You keep your hand on every post that goes out.

---

## The 3 source playbooks

The skills are the automation. The [playbooks](./playbooks) are the thinking they run on. Read them even if you never run a skill.

1. [The Governing Principle](./playbooks/01-the-governing-principle.md) - sell the operator, not the artefact
2. [Post Anatomy and the 10 Hook Formulas](./playbooks/02-post-anatomy-and-hooks.md)
3. [The Humanizer Rules](./playbooks/03-the-humanizer-rules.md) - writing that does not read like AI

---

## The honest part

This will not make you go viral, and no repo can. What it does is remove every excuse between you and 5 good posts a week: the blank page, the weak hook, the draft that reads like a robot, the "what do I even post about." It makes the work fast and the quality high. You still choose the idea, you still hit publish, and the reach still has to be earned.

The skills are the easy part. Pointing them is the operator's job. That is the line where [Styfinity](https://styfinity.com) lives.

---

## FAQ

<details>
<summary><b>Does this post to LinkedIn or automate my account?</b></summary>

No. There is no send layer in this repo. Every skill drafts, you read it, and you paste it to LinkedIn yourself on your own account, when you choose. Nothing is scraped and nothing is automated behind your back.
</details>

<details>
<summary><b>Do I need anything besides Claude Code?</b></summary>

No. All 10 skills run with zero setup off pasted data. Build your brief once with `/linkedin-onboard` and the SessionStart hook loads it into every session from then on.
</details>

<details>
<summary><b>Will this make me go viral?</b></summary>

No, and anyone who promises that is selling you a banned account. This gives you 5 strong posts a week, in your voice, with hooks that actually travel. The reach follows from showing up and from the hook doing its job.
</details>

<details>
<summary><b>I have fewer than 5k followers. Is this for me?</b></summary>

Especially for you. Small accounts win distribution on the hook and the frequency, not the follower count. That is exactly what these skills are built to fix.
</details>

<details>
<summary><b>Want the warming and outreach half too?</b></summary>

This repo is the content half. The full motion, content plus warming plus outreach, 29 skills with a live send layer, is the <a href="https://github.com/styfinity/linkedin-engine">Styfinity LinkedIn Engine</a>.
</details>

---

<div align="center">

### Want the whole engine wired for your pipeline, not just the content?

That is what we do. I am a Revenue Partner who uses AI to do the heavy lifting. I build the engine, or I run it for you, so the posts, the warming, and the booked calls all happen without you becoming the operator.

**[styfinity.com](https://styfinity.com)** · MIT licensed · fork it, ship it, make it yours

<sub>Built by Josh Stylianou, Founder of Styfinity.</sub>

</div>
