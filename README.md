<h1 align="center">ACTlost</h1>

<p align="center">
  <b>I build small tools, then write down <i>why they fail</i>.</b><br/>
  <sub>做小工具，然后把失败的原因写清楚。</sub>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" />
</p>

---

### 🔬 Selected work

<table>
<tr>
<td width="50%" valign="top">

**[android-mock-location-postmortem](https://github.com/ACTlost/android-mock-location-postmortem)**

Three days trying to spoof a delivery app's location — and a full post-mortem of why it failed. Real device logs: **152 mock rejections in 15 seconds**, four providers, one boolean that killed the whole idea.

`Android` `LocationManager` `aapt2 → d8 → apksigner`

</td>
<td width="50%" valign="top">

**[dsh-plugins](https://github.com/ACTlost/dsh-plugins)**

Two plugins for the DSH Web GUI: a live token / CNY spend meter, and a plugin manager with uninstall support. Built against a plugin API that keeps changing — which is the fun part.

`JavaScript` `plugin API` `AI tooling`

</td>
</tr>
</table>

---

### 🧭 Currently digging into

- **Android internals** — the location stack, `isFromMockProvider`, and how vendor overlays (like Huawei's LocKit) quietly override the SDK
- **AI agent tooling** — plugins, tool definitions, orchestration, and what actually breaks in production
- **Build systems** — shipping APKs with no Gradle at all: just `aapt2`, `javac`, `d8`, `apksigner`

---

### 🧪 How I work

> Verify the side effect, not the return value.

Most of what I write comes from a bug that took a day to find. The write-up is the deliverable; the code is the evidence.

---

<p align="center">
  <img height="140" src="https://github-readme-stats.vercel.app/api?username=ACTlost&show_icons=true&hide_title=true&hide_rank=true&hide=issues&count_private=false" alt="GitHub stats" />
</p>

<p align="center">
  <sub>Computer science student · more projects in progress</sub>
</p>
