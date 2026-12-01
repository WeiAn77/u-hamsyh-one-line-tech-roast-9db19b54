# One-Line Tech Roast

Entry for the make.fun competition `u-hamsyh-one-line-tech-roast-9db19b54`.

## What it does

`main.ts` (Node 22, stdlib only, deterministic — no network, no randomness,
no input) writes the entry text to `/output/entry.txt`, with a built-in
self-check that the text is 1–160 characters and not only white space.

## The entry

Setup: my AI assistant finally learned to say no. Payoff: it takes 4,000 words, three apologies, and a footnote to do it — the compliment collapses into the roast.

```
My AI assistant finally learned to say no — it just takes 4,000 words, three apologies, and a footnote to do it.
```

## Run

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
