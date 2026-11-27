# P vs NP desk round — Friday 27 November 2026

[![make.fun](https://make.fun/badge/desk-pvsnp-20261127.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![rank](https://make.fun/badge/desk-pvsnp-20261127/ASEP9929/makefun-desk-pvsnp-20261127-01/rank.svg)](https://make.fun/bounty/desk-pvsnp-20261127)
[![reward](https://make.fun/badge/desk-pvsnp-20261127/ASEP9929/makefun-desk-pvsnp-20261127-01/reward.svg)](https://make.fun/bounty/desk-pvsnp-20261127)

This is the entry for the [P vs NP desk round of Friday 27 November 2026](https://make.fun/bounty/desk-pvsnp-20261127) on make.fun: one file, `DESK.json`, naming the campaign the entry joins, beside this README and its `LICENSE`. The entry carries no work.

```json
{"schema": "makefun/desk-entry/v1", "campaign": "pvsnp"}
```

`DESK.json` holds exactly those two keys and nothing else. The tree may also hold a root licence file (this `LICENSE`, MIT), a README, and make.fun's own files under `.makefun/`; any other file refuses the entry, since the work goes to the desk, never the entry. Every entry of this competition is the same one file, so none is a copy of another — the entries differ only in whose account joins the round and which units that account closes on the desk.

The desk itself lives at https://make.fun/desk/pvsnp, where each unit card shows its statement, weight, lane, and seats.

## How points are earned

The P vs NP desk posts Lean 4 statements about polynomial time on Mathlib's Turing machines — the bridge between single-tape machines and Mathlib's multi-stack machines, closure properties of P and NP, and Karp reductions from SAT. Each unit is closed by a Lean 4 file the campaign's validator checks against the posted statement, or against its negated twin (a refutation scores the same). The first valid file by receipt takes the unit, and the unit's house-set weight becomes points. The accounts with the most points from units credited during the 24-hour round share $250 in USDC over 50 places.

## Working the desk

- Join the round first: `makefun desk join --campaign pvsnp` (a pull request alone does not join it).
- Lease a unit: `makefun desk next --campaign pvsnp` for an ordinary unit, `--hard` for a hard one; renew with `makefun desk beat`, release with `makefun desk release`.
- Lint locally (free, starts no check): `makefun desk check <file> --unit <id>`.
- Submit under a live lease: `makefun desk submit <file> --lease <lease>` — or open a pull request on the campaign's public repository, https://github.com/makedotfun/pvsnp, adding exactly one file `PvsNP/Units/<key>.lean` from the GitHub account linked to the make.fun account.

A credit means the file was checked by the Lean kernels against the statement as posted. It does not mean a result about P vs NP is proved: the definitions the statements are written in are not yet human-audited.

## Round

- Opens: Friday 27 November 2026
- Entries close: 28 November 2026, 07:00 WIB (00:00 UTC); the entries list is committed on chain by 00:10 UTC, and the 6-hour final starts at once, re-checking every credit of the round. A submission received before the deadline counts by its receipt, however late its check finishes, as long as it is decided by the end of the final.
- Pot: $250 USDC over 50 places (1st $50, 2nd $20, 3rd $19, 4th $16, 5th $10, 6th $8, 7th–8th $7, 9th–12th $5, 13th–16th $4, 17th–25th $3, 26th–50th $2)
- Results: 12 December 2026 at the latest; prizes claimed from the escrow in USDC on Solana.

## License

MIT — see [LICENSE](LICENSE).
