<h1 align="left">hey, I'm Onur <code>:wq</code></h1>

Full stack engineer by day, security researcher by night, and whatever the opposite of "touch grass" is on weekends.

I started out on the backend (**.NET** and **Node.js** are still home turf) and these days I build the whole thing, front to back, with AI agents as a real part of the toolchain instead of a party trick. I usually have several projects running in parallel and finish a respectable number of them. Most of my day job lives in private repos, so what you see here is the after-hours stuff: tools I built because I wanted them to exist.

The common thread: I like taking systems that are invisible or "just trust me" and making them inspectable before I commit to them.

---

### 🔧 What I work with

<p>
  <img src="https://img.shields.io/badge/.NET-512BD4?style=flat-square&logo=dotnet&logoColor=white" />
  <img src="https://img.shields.io/badge/C%23-239120?style=flat-square&logo=csharp&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" />
  <img src="https://img.shields.io/badge/Vue-4FC08D?style=flat-square&logo=vuedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Neovim-57A143?style=flat-square&logo=neovim&logoColor=white" />
</p>

**Full stack:** APIs and distributed services that have to not fall over, front ends on top, AI agents wired into the workflow<br>
**Security:** IOC hunting, recon tooling, network scanning, OSINT<br>
**Hardware / homelab:** SDR and RF tinkering, Raspberry Pi builds, Linux driver wrangling

---

### 🛠️ Things I made

| Project | What it does |
|---|---|
| [**axios-waveshaper-ioc-scanner**](https://github.com/odemiray/axios-waveshaper-ioc-scanner) | One bash script that checks Linux, macOS and WSL boxes for the March 2026 axios npm supply chain attack (WAVESHAPER.V2 RAT). JSON output and CI-friendly exit codes, because `npm audit` won't catch a RAT that deletes itself. [The writeup.](https://onurdemiray.com/#/post/axios-supply-chain-attack) |
| [**nmaple**](https://github.com/odemiray/nmaple) | Browser-based nmap command builder. Tick boxes, get a ready-to-paste scan command, stop googling flags. |
| [**contentforge**](https://github.com/odemiray/contentforge) | Multi-provider content search API in .NET 10. Pulls JSON and XML feeds, normalizes and scores them, caches in Redis, serves search through a Vue front end. Clean Architecture, Postgres, one `docker compose up`. |
| [**ubuntu-behringer-umc404-fix**](https://github.com/odemiray/ubuntu-behringer-umc404-fix) | One script that makes the Behringer UMC404 stop sending everything to the rear channels on Ubuntu. |
| [**PiTurret**](https://github.com/odemiray/PiTurret-Server) | Raspberry Pi camera turret that finds faces and follows them, plus an [Android joystick app](https://github.com/odemiray/PiTurret-Client) for manual mode. Mildly creepy, fully intentional. |
| [**face-extractor**](https://github.com/odemiray/face-extractor) | Turns photos and videos into face datasets: OpenCV finds the faces, crops them, leaves the originals alone. |
| [**facial-mocap-blender**](https://github.com/odemiray/facial-mocap-blender) | Facial motion capture as a Blender add-on. dlib pulls 68 facial landmarks out of a video, then the add-on keyframes a face rig to follow them. Started life as my thesis. |

---

### ✍️ Latest writing

<!-- BLOG-POST-LIST:START -->
- [Axios supply chain attack: why, how, now what?](https://onurdemiray.com/#/post/axios-supply-chain-attack) <sub>Apr 9, 2026</sub>
- [Middlewares in Express.js](https://onurdemiray.com/#/post/middlewares-in-express-js) <sub>Dec 29, 2022</sub>
<!-- BLOG-POST-LIST:END -->

<sub>More at [onurdemiray.com](https://onurdemiray.com/#/blog), updated daily from the site's [RSS feed](https://onurdemiray.com/feed.xml).</sub>

---

### 📫 Find me

[onurdemiray.com](https://onurdemiray.com)

<sub>If you found a bug in one of my tools, congrats, you're now a security researcher too.</sub>
