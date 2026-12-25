<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f172a,100:3b82f6&height=200&section=header&text=ACTlost&fontSize=64&fontColor=ffffff&animation=fadeIn&desc=I%20build%20small%20tools%2C%20then%20write%20down%20why%20they%20fail.&descSize=15&descAlignY=76" alt="ACTlost" />

<a href="https://github.com/ACTlost?tab=repositories"><img src="https://img.shields.io/badge/Repositories-3-0f172a?style=flat-square&logo=github&logoColor=white" alt="repos" /></a>
<img src="https://img.shields.io/badge/Focus-Android%20internals%20%C2%B7%20AI%20tooling-3b82f6?style=flat-square" alt="focus" />
<img src="https://komarev.com/ghpvc/?username=ACTlost&style=flat-square&color=3b82f6&label=views" alt="views" />

<br/><br/>

**做小工具，然后把失败的原因写清楚。**

<sub>Most of what I write starts as a bug that took a day to find.</sub>

<br/>

<img src="https://skillicons.dev/icons?i=java,android,js,nodejs,git,github,linux,bash&theme=light&perline=8" alt="stack" />

</div>

---

### 🔬 Selected work

<table>
<tr>
<td width="50%" valign="top">

#### [android-mock-location-postmortem](https://github.com/ACTlost/android-mock-location-postmortem)

Three days trying to spoof a delivery app's location — then a full post-mortem of why it failed.

The interesting part isn't the spoofing. It's the four layers that veto it: the framework flag, the vendor overlay, the app's own positioning stack, and the server-side fingerprint DB.

`Android` · `LocationManager` · `aapt2 → d8 → apksigner`

**[→ Read the write-up](https://github.com/ACTlost/android-mock-location-postmortem#readme)**

</td>
<td width="50%" valign="top">

#### [dsh-plugins](https://github.com/ACTlost/dsh-plugins)

Two plugins for the DSH Web GUI:

- a live token / CNY spend meter
- a plugin manager with uninstall support

Built against a plugin API that keeps changing — which is the fun part.

`JavaScript` · `plugin API` · `AI tooling`

**[→ Browse the code](https://github.com/ACTlost/dsh-plugins)**

</td>
</tr>
</table>

---

### 📌 The one number worth remembering

> A 15-second cold start of one delivery app produced **152 mock-location rejections** in its own system logs.
>
> The app never even saw the fake position. The vendor's location service dropped it first.

That's the whole lesson in one line: **the ceiling of location spoofing is a single boolean — `isFromMockProvider`.**

---

### 🧭 Currently digging into

| | |
|---|---|
| **Android internals** | location stack, `isFromMockProvider`, vendor overlays (Huawei LocKit), what survives a reboot |
| **AI agent tooling** | plugins, tool definitions, orchestration, and what actually breaks in production |
| **Build systems** | shipping APKs with no Gradle at all — just `aapt2`, `javac`, `d8`, `apksigner` |

---

### 🧪 How I work

```text
verify the side effect, not the return value
```

`startForegroundService()` returning without error does not mean the other app received it.
A successful API call does not mean the state changed.

Most bugs I chase live in that gap.

---

<div align="center">

<img height="150" src="https://github-readme-stats.vercel.app/api?username=ACTlost&show_icons=true&hide_title=true&hide_rank=true&hide=issues&count_private=false&border_color=e5e7eb&icon_color=3b82f6" alt="GitHub stats" />

<br/>

<sub>Computer science student · building small things and documenting the dead ends</sub>

</div>
