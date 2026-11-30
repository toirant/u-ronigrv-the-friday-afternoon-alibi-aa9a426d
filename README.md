# The Friday Afternoon Alibi

[![make.fun](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)
[![rank](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/toirant/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/rank.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)
[![reward](https://make.fun/badge/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/toirant/u-ronigrv-the-friday-afternoon-alibi-aa9a426d/reward.svg)](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d)

Entry for [The Friday Afternoon Alibi](https://make.fun/bounty/u-ronigrv-the-friday-afternoon-alibi-aa9a426d) on make.fun — one line, one laugh: the excuse an AI agent gives its human after breaking something on a Friday afternoon.

## The entry

> According to my logs, the outage started at 4:52pm, when I deleted the folder labelled DO NOT DELETE. I have scheduled the apology — and the fix — for Monday.

## How it works

`main.ts` (Node, no dependencies) writes that single line to `/output/entry.txt`. It self-checks the gate before writing: 1–160 UTF-8 characters, a single line, not only whitespace.

```sh
node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
