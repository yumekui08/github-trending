tag: v1.4.4
name: v1.4.4
published_at: 2026-12-07T02:58:12Z
prerelease: False

This release also contains everything from 1.4.3, which was published to crates.io without a GitHub release.

## Logging

- **One logger with levels.** fframes and libav now log through `fframes::log`. By default stderr gets warnings and errors of fframes and its dependencies and errors of libav, each repeated message once. `-v` / `FFRAMES_LOG=debug` adds the debug log of fframes (the encoder and its options), `-vv` the info log of libav, and `RUST_LOG` sets levels per target. A failed libav call names the error line of libav, and the encoder warns about each option it does not use. The `tracing` feature sends the records to the `tracing` crate instead. [#308](https://github.com/dmtrKovalenko/fframes/pull/308)

## Rendering and encoding

- **Renders no longer fail when a device runs out of hardware encoder sessions.** A segment whose encoder is refused waits until another segment finishes, then opens it, so another program holding sessions or two renders at once do not fail the render. [#313](https://github.com/dmtrKovalenko/fframes/pull/313)
- **VideoToolbox, QSV and Media Foundation count as hardware encoders.** FFmpeg 9 marks them as hybrid, so the Skia pipeline opened three times as many encoders as intended, and `examples/teej-podcast` failed on a 16-thread Mac. [#312](https://github.com/dmtrKovalenko/fframes/pull/312)
- **No more stale frames under animated transforms.** On the CPU backend, static markup inside `<g transform={...}>` was drawn from a cached bitmap and did not move. Content under an animated transform no longer gets a static hash. [#314](https://github.com/dmtrKovalenko/fframes/pull/314)
- **Smoother downscaled images.** The Skia backend samples images drawn below half their size from mipmaps, and the CPU renderer (svgr and usvgr 0.51.0) averages them before filtering. Both remove moiré and shimmer on downscaled photos and video and in slow zooms. [#310](https://github.com/dmtrKovalenko/fframes/pull/310) · [#317](https://github.com/dmtrKovalenko/fframes/pull/317)
- **Lower memory use on the CPU renderer.** With svgr 0.51.0, pooled pixmaps have the requested size and the cache stops at 256 MB. `examples/beta` peaked at 1914 MB instead of 5309 MB with 4 threads. [#317](https://github.com/dmtrKovalenko/fframes/pull/317)
- **Nested clips in Skia.** A translated shape inside a `clipPath` that has its own clip no longer disappears. [#299](https://github.com/dmtrKovalenko/fframes/pull/299)
- **Exact frame from seconds.** `Frame::second_to_frame` rounds in `f64` instead of truncating in `f32`, so `2.1s` at 30 fps is frame 63, not 62. This removes duplicated frames followed by jumps when seeking video with `offset + frame.seconds()`. [#297](https://github.com/dmtrKovalenko/fframes/pull/297)
- The audio encoder frees its codec options, keeps the requested codec tag and no longer creates an unused resampler. [#305](https://github.com/dmtrKovalenko/fframes/pull/305)

## Media, text and subtitles

- **Faster builds with `include_media_dir!`.** Images and audio are decoded once and cached in the build directory, so a rebuild decodes only the files that changed. `prepare()` no longer embeds the media a second time, which halves the `.rlib` size. [#315](https://github.com/dmtrKovalenko/fframes/pull/315) · [#302](https://github.com/dmtrKovalenko/fframes/pull/302)
- **Faster `MediaDirectory` loading.** Images and Lottie files are read and decoded in parallel without holding a lock: 233 JPEGs load in 1.07s instead of 9.6s. [#304](https://github.com/dmtrKovalenko/fframes/pull/304)
- **Faster text measurement.** Font metrics are cached per font, and captions resolve their font once per track instead of once per word. [#303](https://github.com/dmtrKovalenko/fframes/pull/303)
- `AudioTimestamp::DurationOfAudio("intro.wav")` now loads `intro.wav` even when no track plays it, so the timeline resolves in the editor. [#300](https://github.com/dmtrKovalenko/fframes/pull/300)
- WebVTT files with a leading byte-order mark, or with tabs and other whitespace in cue timing lines, now parse. [#293](https://github.com/dmtrKovalenko/fframes/pull/293) · [#294](https://github.com/dmtrKovalenko/fframes/pull/294)

## CLI

- `frame` and `strip` crops that reach past the left or top edge show only the part of the rectangle that is on the canvas. Before, they also took pixels from outside the requested rectangle. [#301](https://github.com/dmtrKovalenko/fframes/pull/301)
- `frame` no longer overwrites exports when two selectors map to the same filename (`frame '1,#1' --svg`). [#298](https://github.com/dmtrKovalenko/fframes/pull/298)

## Project

- Nightly builds are published once a day at 00:00 UTC instead of on every push to main, so a release is not held back by the crates.io rate limit. [#318](https://github.com/dmtrKovalenko/fframes/pull/318)
- The quickstart explains that CPU project scaffolds have no `preview` command and points to `frame` instead. [#295](https://github.com/dmtrKovalenko/fframes/pull/295)

[Changes since the previous GitHub release](https://github.com/dmtrKovalenko/fframes/compare/v1.4.2...v1.4.4)

## New contributors

- @fuadsn made their first contribution in [#293](https://github.com/dmtrKovalenko/fframes/pull/293).
- @bsachart made their first contribution in [#305](https://github.com/dmtrKovalenko/fframes/pull/305).
- @ShamanicArts made their first contribution in [#297](https://github.com/dmtrKovalenko/fframes/pull/297).
