<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&height=220&color=gradient&customColorList=12,14,20&text=Jaydon%20Chua&fontSize=70&fontColor=E9D5FF&fontAlignY=36&desc=Computer%20Science%20%40%20UIUC%20%7C%20Class%20of%202028&descSize=18&descAlignY=56&animation=fadeIn&stroke=8B5CF6&strokeWidth=1" alt="Jaydon Chua" />

<a href="https://jaydonchua8.github.io"><img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=22&pause=1400&color=A855F7&center=true&vCenter=true&width=760&lines=I+build+small+tools+that+fix+one+annoying+thing;Then+I+try+to+break+them;Looking+for+a+summer+2027+SWE+internship" alt="I build small tools that fix one annoying thing. Then I try to break them. Looking for a summer 2027 SWE internship." /></a>

<br/>

<a href="https://jaydonchua8.github.io"><img src="https://img.shields.io/badge/Portfolio-8B5CF6?style=for-the-badge&logo=vercel&logoColor=white&labelColor=0D1117" alt="Portfolio" /></a>
<a href="https://jaydonchua8.github.io/Jaydon_Chua_Resume.pdf"><img src="https://img.shields.io/badge/Resume-7C3AED?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=0D1117" alt="Resume" /></a>
<a href="https://linkedin.com/in/jaydon-chua"><img src="https://img.shields.io/badge/LinkedIn-6366F1?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0D1117" alt="LinkedIn" /></a>
<a href="mailto:jaydonc2@illinois.edu"><img src="https://img.shields.io/badge/Email-4C1D95?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0D1117" alt="Email" /></a>

</div>

## Hi, I'm Jaydon

I'm a computer science student at the University of Illinois Urbana-Champaign, and I plan to graduate early, in May 2028. I like finding something that annoys me, usually in my own workflow, and building a small tool that fixes it. Then I try to find out whether it really works, so most of my projects come with a test set and a section on what they still get wrong.

I'm looking for a software engineering internship for summer 2027.

## Projects

| Project | What it does | How I know it works |
| :--- | :--- | :--- |
| **[Sift](https://github.com/jaydonchua8/sift)** | A Chrome extension that turns what you need to do into small steps and keeps the right tabs with each one. Claude, ChatGPT or Gemini can plan for you through an MCP server. [Try it in your browser](https://jaydonchua8.github.io/sift/play.html) | Catches 96.6% of off-task tabs and asks about roughly 3% of the ones you need. 10 of its 15 test suites drive the real extension in Chrome. |
| **[x402-conform](https://github.com/jaydonchua8/x402-conform)** | Conformance tests for x402, Coinbase's protocol for paying for things over HTTP. TypeScript, no dependencies. | Run against 200 live services: 22% failed a check and 2 gave away paid content for free. |
| **[fieldguide](https://github.com/jaydonchua8/fieldguide)** | A Claude Code plugin that tells you what a database field means and shows the line that says so. | Found 14 places where Microsoft's sample database and its own documentation disagree. Matched 55 of 65 held-out old fields to the right new one. |
| **[cme-orderbook](https://github.com/jaydonchua8/cme-orderbook)** | A Java order book that decodes CME's market data format and recovers when packets get lost. | Tests fail if decoding allocates a single byte, and random packet loss has to end in the same book the exchange has. |
| **[crashpoint](https://github.com/jaydonchua8/crashpoint)** | Runs the code that manages virtual machines through every crash, lost reply and failover it can list out. | Found three bugs in my own design, then passed 180,567 schedules, apart from one gap it documents. |
| **[LeetStrat](https://github.com/jaydonchua8/leetstrat)** | Practice choosing the approach to a coding problem before you write any code. TypeScript, React, Express, Prisma, PostgreSQL. | 31 tests. CI builds it with Docker, migrates a real database and smoke-tests it on every push. |
| **[refind](https://github.com/jaydonchua8/refind)** | Replays a browser agent's run without the model and finds the same button again after the page changes. | 95.1% of 7,153 held-out elements, with no wrong matches. It stops when it isn't sure. |
| **[cmdgate](https://github.com/jaydonchua8/cmdgate)** | Reads the shell commands AI coding agents want to run and works out what they would really do before they run. | Agrees with 91 of 93 checks in a public suite and stops none of its 255 legitimate commands. |
| **[juryaudit](https://github.com/jaydonchua8/juryaudit)** | Measures how far you can trust scores that come from a jury of LLM judges. | Finds 91.8% of planted bad rubric items at 99.5% precision. |
| **[Claude's Forge](https://github.com/jaydonchua8/claudes-forge)** | A Mac app that shows what Claude Code is doing, acted out by a pixel blacksmith in the MacBook notch. Swift and SwiftUI. | It pings you when Claude needs an answer. There's a native Windows version too, written in Go. |

Most of the numbers for the smaller tools come from synthetic data, and each README says how it was made and what it can't tell you. I build with Claude Code.

Also: [snapcal](https://github.com/jaydonchua8/snapcal), [payrec](https://github.com/jaydonchua8/payrec), [alarmtree](https://github.com/jaydonchua8/alarmtree), [crxray](https://github.com/jaydonchua8/crxray), [callbench](https://github.com/jaydonchua8/callbench), [trajlint](https://github.com/jaydonchua8/trajlint), and [everything else](https://github.com/jaydonchua8?tab=repositories).

## Before this

- **XPerience Coding**, Web Development & Curriculum Intern, May 2024 to August 2026. I shipped features for the student portal and led a team of six making lessons.
- **classCalendar**, Software Engineer, November 2023 to January 2025. I built features in React and Firebase for an app with over 60,000 users.
- **VHHS Computer Science Team**, President, August 2024 to May 2026. I taught competitive programming to more than 60 students.
- **CLAIRE**, a robot that detects when an elderly person falls and calls for help. I led the team of five that built it, and it placed in the top 100 of more than 3,000 teams in Samsung Solve for Tomorrow.

Right now I'm also building Tether with a cofounder, an app for meeting people nearby. It hasn't launched yet.

<div align="center">

<img src="https://skillicons.dev/icons?i=ts,js,py,java,cpp,swift,react,nodejs,postgres,prisma,supabase,docker,githubactions&theme=dark" alt="TypeScript, JavaScript, Python, Java, C++, Swift, React, Node.js, PostgreSQL, Prisma, Supabase, Docker, GitHub Actions" />

<br/><br/>

<img width="100%" src="https://raw.githubusercontent.com/jaydonchua8/jaydonchua8/output/snake.svg" alt="A snake eating my contribution graph" />

</div>
