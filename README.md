# Death at the Hotel Meridian 🕵️

A browser detective game — a 1938 murder mystery played as a police case file. Zero dependencies, one HTML file.

**Play:** open `index.html` in any browser. Progress saves to localStorage.

## The case

Victor Halloway, proprietor of the Hotel Meridian, is found dead in his office at 12:40 a.m. — a head wound, a bronze statuette on the carpet, and a half-drunk midnight nightcap at his elbow.

- **Search** three locations across 13 examinable spots
- **Interrogate** five suspects — some testimony is locked until you find the evidence to press with
- **File** 17 clues (physical evidence + testimony) in your notebook
- **Accuse**: name the who, how, and why, then present exactly three exhibits. Your arrest is graded Detective Sergeant → Chief Inspector on whether the proof would actually convict.

The mystery is fair-play solvable: staged crime scene, a frame-up, a red-herring embezzlement, and cross-checkable timelines.

## Tech

Single self-contained `index.html` — vanilla JS, no build, no CDN fonts (system typewriter stacks). Light/dark themes via `prefers-color-scheme` + `data-theme` tokens; respects `prefers-reduced-motion`.
