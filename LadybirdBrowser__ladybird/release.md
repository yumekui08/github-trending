tag: 2026.49.1
name: 2026.49.1 (alpha)
published_at: 2026-12-04T13:20:00Z
prerelease: False

Ladybird 2026.49.1 closes several security holes, fixes a crash and makes Ladybird install cleanly on more Linux systems.

Ladybird updates itself on macOS and through the package manager on Linux, or you can download it from https://ladybird.org/download/.

## Security

- https://github.com/LadybirdBrowser/ladybird/pull/16962:  Sandboxed web pages, can no longer load the files that come with the browser through `resource:` URLs. Only Ladybird's own `about:` pages, the PDF viewer and local files can still load them. A `resource:` URL also can no longer point to a file outside Ladybird's resource folder.
- https://github.com/LadybirdBrowser/ladybird/pull/16963: The compositor now copies WebGL data such as uniform values and buffer contents before using it. A web content process could otherwise change that data after it had been checked.
- https://github.com/LadybirdBrowser/ladybird/pull/16964: Font data sent between processes is now copied before it is checked and used, so the sender can no longer change it afterwards.
- https://github.com/LadybirdBrowser/ladybird/pull/16965: On Linux, the GPU helper processes now run with the Mesa and NVIDIA shader disk caches turned off. The sandbox no longer lets them write to those folders, which other programs also read from.

## Stability

- https://github.com/LadybirdBrowser/ladybird/pull/16909: Fixed a crash with JavaScript modules when an async dependency finished loading after another dependency had thrown an error.

## Web compatibility

- https://github.com/LadybirdBrowser/ladybird/pull/16937: Typing, deleting and pasting now work in an `<input>` or `<textarea>` that has `contenteditable` or sits inside a `contenteditable` element. This fixes the search box on Zoho Mail.
- https://github.com/LadybirdBrowser/ladybird/pull/16953: Ladybird no longer accepts the `-moz-` pseudo-elements for form controls, such as `::-moz-range-track`. Range sliders now show their thumb on pages that hide the Firefox track.
- https://github.com/LadybirdBrowser/ladybird/pull/16910: Prefetch requests now send the `Sec-Purpose: prefetch` header.

## User interface

- https://github.com/LadybirdBrowser/ladybird/pull/16828: The address bar and site settings no longer mark `http://localhost` and other loopback addresses as not secure.
- https://github.com/LadybirdBrowser/ladybird/pull/16941: On Linux with screens of different DPI, long tab titles no longer show parts of their text twice where they fade out.
- https://github.com/LadybirdBrowser/ladybird/pull/16936: On macOS, looking up a word in the dictionary now works when the pointer is over the last letter of the word.

## Linux

- https://github.com/LadybirdBrowser/ladybird/pull/16961: The Debian and RPM packages now require `ca-certificates`, so HTTPS pages also load on systems where that package wasn't installed. If the root certificates still can't be loaded, the error page now says so instead of showing a generic network error.
- https://github.com/LadybirdBrowser/ladybird/pull/17007: The packages now require the fontconfig configuration. On a fresh Ubuntu 24.04, this stops the "Cannot load default config file" errors at startup.