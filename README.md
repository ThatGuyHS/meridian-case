# Death at the Hotel Meridian

A detective game for the browser, played as a police case file from 1938. The whole game is one HTML file with no dependencies.

**[Play it here](https://meridian-case-sigma.vercel.app)**, or open `index.html` in any browser. Progress is saved in localStorage.

![The search view, with three locations and a list of things to examine](docs/screenshot.png)

## The case

Victor Halloway, who runs the Hotel Meridian, is found dead in his office at 12:40 a.m. He has a head wound, there is a bronze statuette on the carpet, and his midnight nightcap is half drunk.

You search three locations with 13 things to examine and question five suspects. Some of them only talk once you have found the evidence to press them with. Everything you find goes into a notebook that holds 17 clues.

When you think you know, you name who did it, how and why, and back it up with exactly three exhibits. You are graded from Detective Sergeant to Chief Inspector, depending on whether your proof would hold up in court. The clues are enough to solve it without guessing.

## How it's built

Plain JavaScript in a single `index.html`, with no build step. The typewriter look uses fonts already on your system. It follows your light or dark theme and your reduced-motion setting.

## License

MIT
