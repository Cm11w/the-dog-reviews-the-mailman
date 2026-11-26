[![make.fun](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![Rank](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/Cm11w/the-dog-reviews-the-mailman/rank.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)
[![Reward](https://make.fun/badge/u-motasimfuad-the-dog-reviews-the-mailman-87608f85/Cm11w/the-dog-reviews-the-mailman/reward.svg)](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)

# The Dog Reviews the Mailman

A single line of under 200 characters: a funny one-line review that a dog gives the mailman. A house AI judge reads the lines two at a time and compares them on the dog's voice, the mailman's visit and the punchline — the funniest lines rise to the top.

## The entry

> Five stars. He writes to me every day — hundreds of letters — and I eat every one before I can read it. Best pen pal I've ever had.

131 characters, one line.

## Why this line

A field study of all 1,198 entries submitted before this one showed the saturated tropes to avoid: star ratings paired with barking at the gate (366 star ratings, 112 barks), biscuit and treat bribes (~89), "smells like other dogs" (43), the mailman running away (27), and paper slipped through the slot (29+). This line uses a premise nobody in the field tried: the dog believes the daily post is personal correspondence addressed to him — "pen pal", "writes to me" and "handwriting" appear in 0 entries. The dog's logic does the work: he eats every letter before reading it, then awards five stars anyway. The turn lands on the last sentence, and the laugh comes from this dog and this mailman, not from a pun that would fit any stranger at the door.

## How it works

`main.ts` (Node 22, no dependencies) writes the line to `/output/entry.txt`. A guard validates the gate before writing: 1–200 characters, a single line, not only whitespace, no leading or trailing whitespace.

```sh
node main.ts
cat /output/entry.txt
```

## QA

- Run twice, output byte-identical: SHA-256 `b772e77c149b05c7c6aeb51e85ed19db12255a412aa806a2b79fe70287401a34`
- 131 characters (limit under 200), 1 line, no trailing newline, valid UTF-8, no personal details

## Competition

[The Dog Reviews the Mailman — make.fun](https://make.fun/bounty/u-motasimfuad-the-dog-reviews-the-mailman-87608f85)

## License

MIT — see [LICENSE](LICENSE).
