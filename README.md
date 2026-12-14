# Parallax

**A live reality skin for iPhone.** Point your camera at the world and watch it change in real time: Shrooms, DMT, Dream, and a schizophrenia simulation, each with matching sound. Everything runs on-device with Metal. No cloud, nothing recorded.

> **Work in progress.** Parallax is brand new and will be updated a lot. Expect new styles, tweaks to the existing ones, and the occasional bug or rough edge. Check the Releases page for the newest build.

## Styles

| Style | What it does |
|---|---|
| **Reality** | The plain camera feed. |
| **Shrooms** | Breathing surfaces, flowing colors, trails behind moving things, glowing edges, patterns growing on flat areas. |
| **DMT** | Starts like Shrooms but warps objects much harder. As you raise intensity it folds into kaleidoscopes, then a full breakthrough: tunnel geometry and many-eyed beings. Raise it slowly. |
| **Dream** | Soft, ghosted, pastel, with a breathing lens. |
| **Schizophrenia** | An approximation of commonly reported perceptual changes: crawling surfaces, flattened colors, a shadow figure at the edge of your vision, murmured voices, knocks, footsteps and ringing. |

Every style except Reality has an intensity slider. Turn sound on and use headphones.

## Install (sideload)

The IPA is unsigned. Sideload it with AltStore, SideStore or Sideloadly.

1. Open the **Releases** page of this repo.
2. Download `Parallax.ipa` from the newest build.
3. Install it with your sideloading app.

Built for iPhone 11 and newer. No LiDAR needed.

## Building it yourself

The source is in `Parallax-repo.zip`. The GitHub Actions workflow unzips it, generates the Xcode project with XcodeGen, builds without signing, and publishes `Parallax.ipa` as a release. Upload a new zip with the same name to update the app, and a new build starts on its own.

## Sounds

Voice clips are generated at build time with macOS speech, then reversed, muffled and panned by the app so they play as indistinct murmuring, never clear speech. To use real recordings, add files named `voice_*`, `fx_*` or `amb_*` to the `Sounds` folder before building.

## Notes and warnings

- Schizophrenia is an approximation based on commonly reported experiences, **not a clinical replica**. Real experiences vary widely, many people's voices are not hostile, and most people with schizophrenia are not dangerous.
- DMT and Shrooms are visual simulations only.
- DMT and Dream use a lot of motion and strong patterns. If you are sensitive to flashing or intense visuals, keep the intensity low or skip them.
- This is a hobby project, provided as is.

## Roadmap

More styles, better person and sky detection, and general polish. Ideas are welcome.

## Changelog

- **v0.2** New black-and-white icon. Added DMT. Replaced Neon, Anime, PS1, Liminal, X-ray and Thermal with Shrooms and the schizophrenia simulation.
- **v0.1** First release.
