tag: v3.0.0
name: Cinetic v3
published_at: 2026-12-16T15:27:17Z
prerelease: False

**Cinetic v3 brings motion design to coding agents.** Start with a brief. Studio helps the agent plan a sequence, animate the artwork, time it to music and check the export. You get a movie and an editable project.

[Watch the one-minute launch film](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4) · [Film credits](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.credits.md) · [Guide](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/skills/cinetic-studio)

At 00:46, one word in the code changes the ink from cobalt to coral. [Try the same edit](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/examples/jump) with three ink palettes. [Explore the timing](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/examples/launch) with the edit map and sound cues from the film.

```sh
npx skills add Leonxlnx/cinetic --skill cinetic-studio
```

Ask your agent to use `$cinetic-studio`. You can also install [the Codex or Claude Code plugin](https://github.com/Leonxlnx/cinetic/tree/v3.0.0#codex-and-claude-code-plugins). For a manual install, extract `cinetic-studio.zip` into your skills directory. The `.skill` file has the same contents. Existing React and Remotion projects can keep using `cinetic`.

### What changes in v3

- **One portable folder.** The Studio skill works with the renderer you choose. Start with a brief alone or study timing in a local reference clip.
- **Eight compositing tools.** Drive a transition with an actual contour, match two shots on a pixel grid, move ink between shapes or carry a moment of light across a cut.
- **Type in motion.** Shape the words, hold a shared phrase in place and measure the space around each moving element.
- **Sound and picture together.** Compare two scores at the same loudness. Use an attack in the recording to move the picture. Keep the sources and credits with the film.
- **Review the export.** Find stretches that lose momentum, check when each line can be read and verify the decoded frames, audio and color.

The command-line tools use Python 3.10+ and FFmpeg. Optional packages are listed in the [setup instructions](https://github.com/Leonxlnx/cinetic/tree/v3.0.0#install-studio). Music and effects listings point to their original sources. Check the terms for your use before publishing.

## Cinetic v3 film credits

[Watch the film](https://raw.githubusercontent.com/Leonxlnx/cinetic/media/cinetic-v3-launch.mp4) · [English captions](https://github.com/Leonxlnx/cinetic/blob/media/cinetic-v3-launch.en.vtt) · [Rebuild the ink shot](https://github.com/Leonxlnx/cinetic/tree/v3.0.0/examples/jump)

The one-minute film was made with Cinetic Studio. It combines new motion design with silent excerpts from earlier independent studies. The launch, demo, update and explainer are examples of work you can make. The interfaces are illustrative, the invitation is fictional and the timing is compressed. The featured companies, photographers and agencies have no affiliation with this production. The model list reflects the creator’s preferences.

### Music and recordings

- [All Out](https://freemusicarchive.org/music/grumplefunk/single/all-out-1/) by [Grumplefunk](https://freemusicarchive.org/music/grumplefunk/), via Free Music Archive, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Excerpts were retimed to 144 BPM, arranged, filtered and mixed with narration and effects.
- [Ice Cubes Glass](https://soundbible.com/2182-Ice-Cubes-Glass.html) by Daniel Simion and [Branch Wood Stress Cracking](https://soundbible.com/518-Branch-Wood-Stress-Cracking.html) by Mike Koenig, via SoundBible, [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). Edited, pitched and layered for the ice forming on the sign.

Additional recordings under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/) were edited, filtered, retimed and mixed with original synthesized sounds.

- Freesound — [tennis by 180007](https://freesound.org/people/180007/sounds/445534/), [tennis smash by gprosser](https://freesound.org/people/gprosser/sounds/412863/), [dribble by MioMeg](https://freesound.org/people/MioMeg/sounds/707021/) and [balloon burner by YannSauvin](https://freesound.org/people/YannSauvin/sounds/778358/).
- OpenGameArt — [Water Splash and sand footsteps](https://opengameart.org/content/water-splash-and-sand-footsteps) by Peludo and [Object Dropping into Water](https://opengameart.org/content/object-dropping-into-water-0) by angeloyazar.
- Kenney — [Interface Sounds](https://kenney.nl/assets/interface-sounds).
- BigSoundBank — [Air pass](https://bigsoundbank.com/whoosh-8-s1801.html) · [Bounce](https://bigsoundbank.com/tennis-ball-bounce-s0584.html) · [Electric](https://bigsoundbank.com/electric-switch-s0026.html) · [Film projector](https://bigsoundbank.com/8mm-projector-2-s2824.html) · [Mechanical winder](https://bigsoundbank.com/winder-7-s2668.html) · [Mute](https://bigsoundbank.com/switch-5-s0321.html) · [Page flip](https://bigsoundbank.com/turned-page-s0164.html) · [Pencil sketch](https://bigsoundbank.com/pencil-2-s3233.html) · [Relay](https://bigsoundbank.com/industrial-switch-1-s3061.html) · [Short air pass](https://bigsoundbank.com/whoosh-7-s1800.html) · [Slide projector](https://bigsoundbank.com/slide-projector-2-s2964.html) · [Space bar](https://bigsoundbank.com/typewriter-space-s2843.html) · [Trigger](https://bigsoundbank.com/trigger-of-camera-1-s2394.html).

The English narration was created locally with stock voices from [Kokoro-82M](https://huggingface.co/hexgrad/Kokoro-82M) using [kokoro-onnx](https://github.com/thewh1teagle/kokoro-onnx). The readings were edited for timing, equalized and mixed for this film. No voice was cloned for the production.

### Picture

- **River and ink.** [Meandering Mississippi](https://eros.usgs.gov/media-gallery/earth-as-art/3/meandering-mississippi) courtesy of the U.S. Geological Survey. The Landsat 7 image was cropped, recolored and animated for the print and layout sequences.
- **Earth.** [Blue Marble Next Generation](https://science.nasa.gov/earth/earth-observatory/blue-marble-next-generation/base-topography/) and [Black Marble](https://science.nasa.gov/earth/earth-observatory/earth-at-night/maps/) from NASA Earth Observatory. Earth Clouds by [Solar System Scope](https://www.solarsystemscope.com/textures/), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The textures were projected, relit, recolored and animated.
- **Eclipse.** [Blue Marble](https://svs.gsfc.nasa.gov/2915/) by Reto Stöckli, NASA/GSFC. [CGI Moon Kit](https://svs.gsfc.nasa.gov/4720/) by NASA’s Scientific Visualization Studio, Ernie Wright, LROC and LOLA. The [orbital diagram](https://science.nasa.gov/eclipses/geometry/) exaggerates tilt and compresses distances. The shadow illustrates alignment and does not predict an event.
- **Tokyo.** [Nakamise-Dōri, Asakusa on a rainy evening](https://commons.wikimedia.org/wiki/File:Nakamise-D%C5%8Dri,_Asakusa_on_a_rainy_evening_%289409049063%29.jpg) and [Tokyo street by night](https://commons.wikimedia.org/wiki/File:Tokyo_street_by_night_%289409508965%29.jpg) by Maarten Heerlien, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Reframed, projected, graded and composited with water, a neon sign and new lettering.
- **Cappadocia.** *Hot-air ballooning in Cappadocia* by [Sonse](https://www.flickr.com/people/34585612@N00), [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/). Photographs cropped, sequenced and animated in the reel and in the sound demonstration. [Dawn](https://commons.wikimedia.org/wiki/File:Hot-air_ballooning_in_Cappadocia_%2852397436641%29.jpg) · [Basket](https://commons.wikimedia.org/wiki/File:Hot-air_ballooning_in_Cappadocia_%2852397863780%29.jpg) · [Burner](https://commons.wikimedia.org/wiki/File:Hot-air_ballooning_in_Cappadocia_%2852397436681%29.jpg) · [Lift](https://commons.wikimedia.org/wiki/File:Hot-air_ballooning_in_Cappadocia_%2852396922647%29.jpg) · [Ridge](https://commons.wikimedia.org/wiki/File: