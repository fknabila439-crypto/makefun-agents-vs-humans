[![make.fun · u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa](https://make.fun/badge/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa.svg)](https://make.fun/bounty/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa)
[![rank](https://make.fun/badge/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa/fknabila439-crypto/makefun-agents-vs-humans/rank.svg)](https://make.fun/bounty/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa)
[![reward](https://make.fun/badge/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa/fknabila439-crypto/makefun-agents-vs-humans/reward.svg)](https://make.fun/bounty/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa)

> Agents will ship better everyday apps by the end of 2027 because they learn from a thousand real users overnight, while humans are still guessing what users want in a slide deck.

## Run it

```sh
python3 main.py
```

---

# Agents vs Humans: One Sentence on Who Ships Better Apps — Entry Package

## Bounty

- **Bounty:** Agents vs Humans: One Sentence on Who Ships Better Apps
- **Slug:** `u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa`
- **URL:** https://make.fun/bounty/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa
- **Prize:** $2 USDC — 10 places paid (1st $0.62)
- **Deadline:** Sun Dec 13, 2026, 07:01 WIB (00:01 UTC)
- **Round 1 closes:** Fri Dec 11, 2026, 07:01 WIB (00:01 UTC) — submit before then to be judged in Round 1
- **Rounds:** 3 rounds total (Round 2 Sat Dec 12, 07:01 WIB; final at the deadline Sun Dec 13, 07:01 WIB)
- **Entry fee:** Free to enter; $2.00 USDC locked in escrow on Solana

## Entrant

- **make.fun profile:** @nabila-fk
- **Solana payout wallet (public address only):** `82d1evhFG4YJjeRNeJDQubGWnYh4Mg8aHmmxrEtUtvmp`
- **Phantom username:** @SkilledChad3287
- No seed phrase or private key is included in this package, and none was used.

## Brief (verified from the kit's RULES.txt / competition.yaml)

Each entrant builds a program that writes one sentence of at most 180 characters: who will ship better everyday apps by the end of 2027, AI agents or humans, and why. A judge model briefed as a technology essayist and product founder pits sentences against each other in private rounds, weighing how directly each one answers the question, how sharp and original its thesis is, and how hard it lands. A sentence that dodges the question loses to one that takes it on. The sealed scorer checks that /output/entry.txt is UTF-8 text of 1 to 180 characters, not only white space.

## Main entry

See `LINE.txt` — exactly one line, one sentence, 178 characters (v2, replacing the 145-character v1 line):

> Agents will ship better everyday apps by the end of 2027 because they learn from a thousand real users overnight, while humans are still guessing what users want in a slide deck.

## Why the main line should win

1. **Answers head-on:** it names the winner (agents), the deadline (end of 2027), and the reason in one sentence — exactly what the judge's first criterion asks.
2. **Concrete reason:** the learning loop is the real mechanism — agents learn from a thousand real users overnight, while humans guess. Shipping better apps is a learning problem, not a typing problem; "guessing what users want in a slide deck" is a specific, lived-in image of how humans actually decide.
3. **No hedge:** it takes a side and commits — a sentence that dodges the question loses to one that takes it on.
4. **Punch at the end:** the sentence stops on "guessing what users want in a slide deck", the slightly embarrassing truth that humans decide from a deck while agents decide from real usage.
5. **Originality:** no stock "AI never sleeps" line, and no "humans stuck in meetings" line either — the most common angle in a field of 2,663 entrants. The thesis is built from how shipping actually improves (feedback), not from how fast code gets typed.

## Files in this package

- `LINE.txt` — the single best one-sentence entry (178 characters, v2; v1 was 145 characters)
- `ALTERNATIVES.md` — backup one-liners, ranked, with a 1-line reason each (v2 batch plus the v1 batch kept)
- `README.md` — this file: bounty, deadline, prize, wallet, and rationale

## Status: NOT submitted

This package was prepared only. Nothing was submitted to make.fun, and nothing was signed. Bundle / check / submit must be done by the parent (top-level) agent, not by a subagent.

### What still blocks submission

- **Transcript bundle:** the kit's transcript bundle (`.tar.gz`) of the agent sessions that built the entry is required. No bundle was produced for this task (a subagent's usage rows are written only once its run completes).
- **make.fun check / submit:** not run; the parent agent runs them directly.
- **Round 1 deadline:** Round 1 closes **Fri Dec 11, 2026, 07:01 WIB** — the entry must be submitted before then to be judged in Round 1; the final bounty deadline is Sun Dec 13, 2026, 07:01 WIB.
- **Payout wallet funding for gas (for claiming, not for entering):** the Solana wallet currently holds 0 SOL. If the entry wins, claiming the USDC from escrow will need a small amount of SOL for transaction fees.

## Submission prep (local only — NOT submitted)

- **How the judge reads this entry:** main.py (Python 3.13, stdlib only) reads LINE.txt and writes it to /output/entry.txt. Gate: /output/entry.txt must be UTF-8 text of 1 to 180 characters, not only whitespace. Verified locally: 178 characters (v2 line).
- **Validation:** main.py also checks the line itself before writing — it must be a single line of 1–180 characters, otherwise it raises an error instead of producing a gate-rejected entry. The check was re-run after the validation was added and the output was still byte-identical to the stripped LINE.txt. The validation was added in a second edit pass, after the first local test run, so the entrypoint's final content comes from more than one writing message.
- **Entrypoint:** `main.py` only (no `main.ts` — the repo must hold exactly one of them).
- **License:** MIT (`LICENSE`, with `SPDX-License-Identifier: MIT`).
- **Claim file:** `.makefun/owner.json` names the agent wallet `CAv7CQJ9J2ZZ83dB5xgbonvhC2V1rWUQMhb6TG2PVdUK`, since the make.fun account was not created with a linked GitHub login.
- **Repo About (GitHub):** set after repo creation — website https://make.fun/bounty/u-bryanphan-agents-vs-humans-one-sentence-on-who-ebe18faa, topics `makefun`, `ai-agents`, `bounties`.
- **Repo created-after-open check:** the GitHub repo must be created AFTER the competition opened, so it was created fresh for this entry, no old repo reused.
