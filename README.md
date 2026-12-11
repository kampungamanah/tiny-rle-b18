# tiny-rle-b18

[![make.fun](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![rank](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kampungamanah/tiny-rle-b18/rank.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)
[![reward](https://make.fun/badge/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e/kampungamanah/tiny-rle-b18/reward.svg)](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e)

Shortest-code entry for the [bounty](https://make.fun/bounty/u-bryanphan-tiny-rle-shortest-node-22-run-length-a7ee009e): one golfed `main.ts` (166 bytes) for Node.js 22.

How it works: it takes the only filename inside `/input`, loads that file as text, and runs a single global regex replace over the whole contents. The pattern either matches the leading count line (digits plus newline), which is dropped, or a maximal run of one repeated letter, which is swapped for its length followed by the letter. Newlines between lines survive untouched, so each input line yields exactly one encoded line. The result is written into `/output` under the same case id with an `.out` extension.

Example: a line `AABAA` encodes to `2A1B2A`, and ten thousand `Z`s encode to `10000Z`.

## Usage

```sh
node main.ts
```

No dependencies; only Node's built-in `fs` module. MIT licensed.
