tag: @openuidev/devtools@0.3.2
name: @openuidev/devtools@0.3.2
published_at: 2026-12-04T20:34:50Z
prerelease: False

### Patch Changes

- [#1796](https://github.com/thesysdev/openui/pull/1796) [`5adcd6c`](https://github.com/thesysdev/openui/commit/5adcd6c87cb6c1e420b0b45d03c2a94c6130b62d) Thanks [@ritvik-thesys](https://github.com/ritvik-thesys)! - The out-of-credits "Purchase Credits" button opens the Console's Credits page at `/credits`; its old `/billing` URL only redirects there.

- [#1812](https://github.com/thesysdev/openui/pull/1812) [`44b31f4`](https://github.com/thesysdev/openui/commit/44b31f464b6cba4961a0a153298bf3c72997d06a) Thanks [@AbhinRustagi](https://github.com/AbhinRustagi)! - Inspect no longer opens by itself on errors: `autoOpenOnError` now defaults to `false` (turn it back on in Settings or with the prop). The deploy popup, the deploy command banner and the Autofix banner are removed from Inspect.