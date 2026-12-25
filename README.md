<div align="center">

# ACTlost

**I build small tools, then write down why they fail.**

<sub>做小工具，然后把失败的原因写清楚。</sub>

`Java` · `Android` · `JavaScript` · `Node.js` · `Git`

</div>

---

### 🔬 Selected work

|  |  |
|---|---|
| **[android-mock-location-postmortem](https://github.com/ACTlost/android-mock-location-postmortem)**<br/><sub>Android · LocationManager · postmortem</sub> | Three days trying to spoof a delivery app's location — then a full write-up of why it failed.<br/><br/>The interesting part isn't the spoofing. It's the four layers that veto it: the framework flag, the vendor overlay, the app's own positioning stack, and the server-side fingerprint DB. |
| **[dsh-plugins](https://github.com/ACTlost/dsh-plugins)**<br/><sub>JavaScript · plugin API · AI tooling</sub> | Two plugins for the DSH Web GUI: a live token / CNY spend meter, and a plugin manager with uninstall support.<br/><br/>Built against a plugin API that keeps changing — which is the fun part. |

---

### 📌 One number worth remembering

> A 15-second cold start of one delivery app produced **152 mock-location rejections** in its own system logs.
>
> The app never even saw the fake position. The vendor's location service dropped it first.

That is the whole lesson in one line:

**the ceiling of location spoofing is a single boolean — `isFromMockProvider`.**

---

### 🧭 Currently digging into

| Area | What |
|---|---|
| **Android internals** | the location stack, `isFromMockProvider`, vendor overlays (Huawei LocKit), what survives a reboot |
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
<sub>Computer science student · building small things and documenting the dead ends · 2025 →</sub>
</div>
