<p align="center"><img src="assets/logo.png" alt="RL Tennis" width="560"></p>

Anime tennis that plays right in your browser.

**Play: https://alfandysurya.github.io/rl-tennis-pages/**

[![The film: 83 seconds of play](assets/poster.jpg)](https://alfandysurya.github.io/rl-tennis-pages/#film)

## What is here

- `index.html`, `style.css`: the page
- `play/`: the built game, version 0.9.0 beta 39
- `assets/`: logo, pictures and the film, with a narrator (`rl-tennis-voice.mp4`) and without (`rl-tennis-novoice.mp4`)

To look at it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000. Opening the file directly does not work, because the game fetches its characters.

## Credits and licences

The MIT licence in `LICENSE` covers the code only. Motion, characters, sounds and music keep the licences named here.

- Strokes, volleys and serve: [Tennis-MoCap](https://github.com/jdpulgarin/Tennis-MoCap), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Pulgarin-Giraldo J.D. et al., "A Similarity Indicator for Differentiating Kinematic Performance Between Qualified Tennis Players", LNCS 10125, pp. 309-317, 2017, https://doi.org/10.1007/978-3-319-52277-7_38. Clips were trimmed, retargeted and resampled; the adapted motion keeps the same licence.
- Second serve motion: Gustav Durlind, Uriel Martinez-Hernandez and Tareq Assaf (2025), [University of Bath Research Data Archive](https://doi.org/10.15125/BATH-01454), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adapted.
- Legs of the second flat forehand, flat backhand and topspin backhand: Julie Emmerson, Laurie Needham, Sean Williams and Steffi Colyer (2026), [Markerless Motion Capture Data of Tennis Players Derived with Varying System Specifications](https://doi.org/10.6084/m9.figshare.32085123), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adapted.
- Running and footwork: [ACCAD Open Motion Project](https://accad.osu.edu/research/motion-lab/mocap-system-and-data), The Ohio State University, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), adapted.
- Some runs, the get-up and the dive roll: the data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Kaito's power serve, the wait and hop before a return, and the jumping backhand: modelled on slow-motion clips of real players.
- Textures of the houses, cliffs and hills: [Poly Haven](https://polyhaven.com), by Amal Kumar, Rob Tuytel and Dimitrios Savva, all CC0.
- Character models: VRoid sample models (CC0), with new clothes.
- Music: "Determination" by HydroGene, "Funky Menu Loop" by iamoneabe, "Pure Raceway" and "Racing Game Title" by MintoDog, all CC0. Voice of the character selection: Kenney, CC0. Sounds: all CC0.
- Narrator in the film: a computer voice, [Kokoro](https://github.com/hexgrad/kokoro) (Apache 2.0).
- Three.js and @pixiv/three-vrm (MIT). Letters: Dela Gothic One and Zen Kaku Gothic New (SIL Open Font License).
