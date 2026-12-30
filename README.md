<p align="center"><img src="assets/logo.png" alt="RL Tennis" width="560"></p>

Anime tennis that plays right in your browser.

**Play: https://alfandysurya.github.io/rl-tennis-pages/**

[![The film: a minute and a half of play](assets/poster.jpg)](https://alfandysurya.github.io/rl-tennis-pages/#film)

## What is here

- `index.html`, `style.css`: the page
- `play/`: the built game, version 0.9.0 beta 86
- `assets/`: logo, pictures and the film (`rl-tennis-film.mp4`)

To look at it on your own computer, run `python3 -m http.server` in this folder and open http://localhost:8000. Opening the file directly does not work, because the game fetches its characters.

## Credits and licences

The game's code is source available under the [PolyForm Perimeter License 1.0.0](https://polyformproject.org/licenses/perimeter/1.0.0), see `LICENSE`: you may play, fork and change it, but not offer a product that competes with it, even a free one. The name RL Tennis, the logo and the characters are Alfandy Surya's, all rights reserved. Material from others keeps the licence named here.

- Strokes, volleys and serve: [Tennis-MoCap](https://github.com/jdpulgarin/Tennis-MoCap), [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). Pulgarin-Giraldo J.D. et al., "A Similarity Indicator for Differentiating Kinematic Performance Between Qualified Tennis Players", LNCS 10125, pp. 309-317, 2017, https://doi.org/10.1007/978-3-319-52277-7_38. Clips were trimmed, retargeted and resampled; the adapted motion keeps the same licence.
- Second serve motion: Gustav Durlind, Uriel Martinez-Hernandez and Tareq Assaf (2025), [University of Bath Research Data Archive](https://doi.org/10.15125/BATH-01454), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adapted.
- Legs of the second flat forehand, flat backhand and topspin backhand: Julie Emmerson, Laurie Needham, Sean Williams and Steffi Colyer (2026), [Markerless Motion Capture Data of Tennis Players Derived with Varying System Specifications](https://doi.org/10.6084/m9.figshare.32085123), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), adapted.
- Running and footwork: [ACCAD Open Motion Project](https://accad.osu.edu/research/motion-lab/mocap-system-and-data), The Ohio State University, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), adapted.
- Some runs, the get-up and the dive roll: the data used in this project was obtained from mocap.cs.cmu.edu. The database was created with funding from NSF EIA-0196217.
- Kaito's power serve, the wait and hop before a return, and the jumping backhand: modelled on slow-motion clips of real players.
- Textures of the houses, cliffs and hills: [Poly Haven](https://polyhaven.com), by Amal Kumar, Rob Tuytel and Dimitrios Savva, all CC0.
- Look of the skies, trees, grass and brush strokes: method, parts of the shaders, and the cloud and leaf pictures from [anime-meadow](https://github.com/andrewtdiz/anime-meadow), MIT, Copyright (c) 2026 Andrew DiZenzo. Full text in `anime-meadow.txt`.
- Voice in the film and on the page where you choose a character: made by a computer with [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M), Apache 2.0.
- Characters: made for this game from code, with the method of [anime-pilot](https://github.com/andrewtdiz/anime-pilot) by Andrew DiZenzo (MIT, full text in `anime-pilot.txt`). Some spectators come from VRoid sample models (CC0).
- Music: "Determination" by HydroGene, "Funky Menu Loop" by iamoneabe, "Pure Raceway" and "Racing Game Title" by MintoDog, all CC0. Letters of the video walls: [MatrixType](https://github.com/ggbotnet/fonts-cc0) by GGBotNet, CC0. Sounds: all CC0, among them steps and drums by Kenney.
- Three.js and @pixiv/three-vrm (MIT). Letters: Dela Gothic One and Zen Kaku Gothic New (SIL Open Font License).
