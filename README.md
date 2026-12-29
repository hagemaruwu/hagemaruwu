<div align="center">
  <!-- Aesthetic Pixel Art / Lofi Banner -->
  <img src="https://raw.githubusercontent.com/abhisheknaiidu/abhisheknaiidu/master/code.gif" width="100%" alt="Pixel Art Banner" style="border-radius: 15px;" />
</div>

<br/>

<div align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=FF79C6&center=true&vCenter=true&repeat=true&width=800&height=70&lines=%E2%9C%A8+Hey%2C+I'm+Aditya+Raj;Full-Stack+Developer;Open-Source+Contributor;Competitive+Programmer" alt="Typing SVG" />
</div>

<div align="center">
  <a href="https://www.linkedin.com/in/aditya-raj-04adi/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:rajadityakashyap04@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/></a>
  <a href="https://github.com/hagemaruwu"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/></a>
  <img src="https://komarev.com/ghpvc/?username=hagemaruwu&style=for-the-badge&color=FF79C6&label=PROFILE+VIEWS" alt="Profile Views"/>
</div>

<br/>

---

## `⚡ About Me`

```yaml
name: Aditya Raj
handle: hagemaruwu
role: CSE Student & Full-Stack Developer
location: India 🇮🇳

currently:
  building: CodeChef PESUECC Chapter Website
  learning: System Design & Cloud Architecture
  contributing: webpack.js.org, Node.js, Rocket.Chat

interests:
  - Competitive Programming (C++)
  - Front-End Ecosystems (React / Next.js)
  - Networking & Operating Systems
  - Open Source

fun_fact: "Every pixel has a purpose, and every line of code tells a story."
```

<br/>

---

## `🛠️ Tech Stack`

<div align="center">

### Languages
<img src="https://skillicons.dev/icons?i=cpp,c,python,typescript,javascript,java,html,css&theme=dark" alt="Languages" />

### Frontend
<img src="https://skillicons.dev/icons?i=react,nextjs,tailwind&theme=dark" alt="Frontend" />

### Backend & Tools
<img src="https://skillicons.dev/icons?i=nodejs,webpack,docker,git,github,linux,vscode&theme=dark" alt="Backend & Tools" />

### Databases
<img src="https://skillicons.dev/icons?i=mongodb,mysql&theme=dark" alt="Databases" />

</div>

<br/>

---

## `📊 GitHub Stats`

<div align="center">
  <img width="49%" src="https://readme-stats-eta.vercel.app/api?username=hagemaruwu&show_icons=true&theme=dracula&hide_border=true&bg_color=0D1117&title_color=FF79C6&icon_color=8BE9FD&text_color=F8F8F2&ring_color=FF79C6" alt="GitHub Stats" />
  <img width="49%" src="https://github-readme-streak-stats.herokuapp.com?user=hagemaruwu&theme=dracula&hide_border=true&background=0D1117&ring=FF79C6&fire=FF6E96&currStreakLabel=8BE9FD&sideLabels=F8F8F2&dates=6272A4" alt="GitHub Streak" />
</div>

<br/>

<div align="center">
  <img width="40%" src="https://readme-stats-eta.vercel.app/api/top-langs/?username=hagemaruwu&layout=compact&theme=dracula&hide_border=true&bg_color=0D1117&title_color=FF79C6&text_color=F8F8F2&langs_count=8" alt="Top Languages" />
</div>

<br/>



---

## `🏆 Competitive Programming`

<div align="center">
  <p style="color: #F8F8F2;"><strong>LeetCode:</strong> Rating 1693 | 300+ problems solved</p>
  <p style="color: #F8F8F2;"><strong>Codeforces:</strong> Rating 1321 | Top 6.5% globally in Div. 4 | 200+ problems</p>
  <p style="color: #F8F8F2;"><strong>CodeChef:</strong> Ranked 495 globally in Starters 211 | 250+ problems</p>
  
  <br/>
  
  <!-- Custom LeetCode/Codeforces stats can go here if APIs are used, currently using clean text matching the resume -->
  <a href="https://leetcode.com"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" alt="LeetCode" /></a>
  <a href="https://codeforces.com"><img src="https://img.shields.io/badge/Codeforces-1F8ACB?style=for-the-badge&logo=codeforces&logoColor=white" alt="Codeforces" /></a>
  <a href="https://www.codechef.com"><img src="https://img.shields.io/badge/CodeChef-5B4638?style=for-the-badge&logo=codechef&logoColor=white" alt="CodeChef" /></a>
</div>

<br/>

---

## `💻 Featured Projects`

### 🔒 [SecureNotify – Reliable UDP Notification Engine](https://github.com/hagemaruwu/securenotify)
*Python, TCP/UDP Sockets, TLS 1.3, Distributed Systems*
* Designed a hybrid pub/sub engine using TLS 1.3 for subscription handshakes and a custom UDP data plane for broadcast delivery.
* Engineered application-layer reliability over UDP with a 9-byte binary header (seq, type, length, 16-bit checksum), per-client ACK tracking, duplicate suppression, and up to 3 retries.
* Fixed two load-testing bugs under 30 concurrent clients: treating any valid incoming UDP packet as proof-of-life to stop false timeout evictions, and queuing dropped broadcasts in `unacked` before sending so retries recover lost packets.
* Achieved 100% / 99.99% / 99.13% delivery across 30 clients (1,000 broadcasts each) at 0% / 10% / 30% simulated loss, reaching ~9,000 deliveries/sec and 1.16 ms mean latency at 0% loss.

### 🏆 [CodeChef PESUECC Chapter Portal](https://github.com/hagemaruwu/CodeChef-PESUECC-Chapter)
*Next.js, React, TypeScript, Cloudflare Pages/D1, GitHub Actions*
* Led frontend development for an edge-deployed platform serving the CP chapter’s contest leaderboard and GitOps-driven challenge pipeline.
* Built Initiatives and Registration pages end-to-end and contributed to backend Cloudflare D1 integration.

### 🏎️ [RaceLens – Pthread Data Race Detector](https://github.com/hagemaruwu/racelens)
*C, POSIX Threads, LD_PRELOAD, Dynamic Linking*
* Built an Eraser-style lockset race detector for multithreaded C programs at ~19% runtime overhead, intercepting pthread mutex calls via LD_PRELOAD (dlsym/RTLD_NEXT) and tracking instrumented shared-memory accesses.
* Flagged races in 2/2 unsynchronized test programs with zero false positives on 1 synchronized control.

### 🎙️ [DubSync – YouTube Hindi Dubbing Extension](https://github.com/hagemaruwu/DubSync)
*Chrome MV3, Node.js, Express, Azure Translator & Speech SDK, FFmpeg*
* Built an extension + backend to dub YouTube English videos into Hindi using Azure Speech SDK TTS and yt-dlp.
* Engineered a drift-correction module using FFmpeg’s atempo filter to maintain sync across full-length videos.

<br/>

---

## `🌍 Open Source Contributions`

<div align="center">

| Project | Description | Role |
|---|---|---|
| <a href="https://github.com/webpack/webpack.js.org"><img src="https://img.shields.io/badge/webpack.js.org-8DD6F9?style=flat-square&logo=webpack&logoColor=black" alt="webpack"/></a> | Official webpack documentation site | Documentation Contributor |
| <a href="https://github.com/nodejs/node"><img src="https://img.shields.io/badge/Node.js_Doc_Kit-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/></a> | Node.js API generation tooling | Contributor |
| <a href="https://github.com/RocketChat/Rocket.Chat"><img src="https://img.shields.io/badge/Rocket.Chat-F5455C?style=flat-square&logo=rocketdotchat&logoColor=white" alt="Rocket.Chat"/></a> | The secure open-source communications platform | Contributor |

</div>

<br/>

---

## `🐍 Contribution Snake`

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/hagemaruwu/hagemaruwu/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/hagemaruwu/hagemaruwu/output/github-contribution-grid-snake.svg">
    <img alt="github contribution grid snake animation" src="https://raw.githubusercontent.com/hagemaruwu/hagemaruwu/output/github-contribution-grid-snake.svg">
  </picture>
</div>

<br/>

---

## `📈 Contribution Activity`

<div align="center">
  <img src="https://ghchart.rshah.org/FF79C6/hagemaruwu" alt="Aditya's GitHub Activity Chart" />
</div>

<br/>

---

<div align="center">
  
  <img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=150&section=footer&text=Let's%20Build%20Something%20Amazing%20Together&fontSize=24&fontColor=F8F8F2&animation=twinkling" alt="Footer" />

  <br/>

  <a href="https://www.linkedin.com/in/aditya-raj-04adi/">
    <img src="https://img.shields.io/badge/-Aditya_Raj-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:rajadityakashyap04@gmail.com">
    <img src="https://img.shields.io/badge/-rajadityakashyap04-EA4335?style=flat&logo=gmail&logoColor=white" alt="Gmail"/>
  </a>
  <a href="https://github.com/hagemaruwu">
    <img src="https://img.shields.io/badge/-hagemaruwu-181717?style=flat&logo=github&logoColor=white" alt="GitHub"/>
  </a>

</div>
