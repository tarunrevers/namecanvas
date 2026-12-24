<p align="center"><img src="banner.svg" alt="NameCanvas" width="100%"></p>

<h1 align="center">NameCanvas</h1>

<p align="center">
Turn your name into art. A tiny, dependency-free web toy that runs entirely in your browser.
</p>

<p align="center">
<a href="https://tarunrevers.github.io/namecanvas/"><b>Live demo</b></a> ·
<a href="https://github.com/tarunrevers/namecanvas/issues">Report a bug</a> ·
<a href="https://github.com/tarunrevers/namecanvas/issues">Request a feature</a>
</p>

<p align="center">
<a href="https://github.com/tarunrevers/namecanvas/stargazers"><img src="https://img.shields.io/github/stars/tarunrevers/namecanvas?style=for-the-badge&color=white&labelColor=black" alt="GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-white?style=for-the-badge&labelColor=black" alt="MIT licence"></a>
<img src="https://img.shields.io/badge/dependencies-none-white?style=for-the-badge&labelColor=black" alt="No dependencies">
</p>

<p align="center"><b>If you like it, please ⭐ star the repo. It helps other people find it.</b></p>

---

## What is it?

NameCanvas has two tools in one page, both made from the letters of a name:

### 1. Name Portrait
Upload a photo and it is redrawn as a moving white-on-black sketch made only of your name's letters and hearts.

- **Clear portrait** or **pencil sketch** drawing styles
- **Wink:** tap an eye and it winks, with a heart floating away
- **Hear my face:** a line sweeps over the portrait and plays a short tune. The letters of the name and the light and shadow of the photo choose the notes
- **Hidden message:** the letters leave the face and spell any text you type, then return
- **Photo morph:** choose up to 5 photos and each one dissolves into the next
- **Save** the result as a PNG, or record a short video with sound

### 2. Name Pet
Type a name and a creature hatches, built from its letters, with heart-footed legs. The name decides its speed, wiggle, leg length and mood (shy, greedy, sleepy, playful, curious or dramatic). Drag to lead it, tap to feed it hearts and watch it grow.

## Privacy

Everything runs locally. Photos are never uploaded, and there is no server, tracking or account.

## Run it

No build step and no dependencies. It is one file.

```bash
git clone https://github.com/tarunrevers/namecanvas.git
cd namecanvas
# open index.html in your browser, or serve it locally:
python3 -m http.server 8000
```

## Deploy your own copy

Fork the repo, then open **Settings → Pages → Deploy from a branch → `main` / root**.

## How it works

- **Portrait:** the photo is shrunk to a small grid. Each cell's brightness, contrast-boosted, decides if a letter appears and how big and bright it is. Letters are drawn on a `<canvas>` from cached sprites, which keeps thousands of them smooth.
- **Wink:** letters inside an ellipse around the tapped eye collapse onto a curved eyelid line.
- **Hear my face:** the portrait is split into columns. Each column's brightness and height, plus a letter of the name, pick a note on a pentatonic scale, played with the Web Audio API.
- **Pet:** a hash of the name sets its traits. The body is a chain of letter segments that follow the head.

## Browser support

Current Chrome, Edge, Firefox and Safari. Video recording depends on `MediaRecorder` support in the browser.

## Roadmap

- [ ] Share a pet or portrait with a link
- [ ] More drawing styles
- [ ] Other scripts and emoji as brush glyphs
- [ ] Face detection to place the wink automatically

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) © 2026 tarunrevers
