# Today I learned

A short note most days on something I learned: in my MSc in AI at Northeastern University London, in my dissertation on guardrails for LLM agents, in the agentic AI course I'm working through, in data structures and algorithms practice, or while building [my portfolio assistant](https://github.com/Shubham-afk-del/portfolio-assistant). Notes are grouped by month in [`entries/`](entries), newest first.

## Latest

<!-- LATEST:START -->
- 11 Dec 2026: **3Sum (brute force, three loops):** I checked every triple with `for i in range(len(nums))`, `for j in range(i+1, len(nums))` and `for k in range(j+1, len(nums))`, and kept each triple that adds to 0 as `tuple(sorted(group))` in a set, so the same three numbers found in a different order count once. My first `answer.add(sort)` failed with `TypeError: unhashable type: 'list'`, because a set cannot hold a list, so the sorted list had to become a tuple. Three loops was my idea, but typing every line took twelve question-hints from my coach, and it is O(n^3), so it timed out on the largest test.
- 3 Dec 2026: **NumPy arrays vs lists (broadcasting):** I built `morning = np.array(morning_list)` next to the plain list and printed both doubled: `morning_list*2` repeats the list, while `morning*2` multiplies every number. I predicted the list line wrong and my coach explained it. When I cut `morning` to two values, `morning + evening` failed with a broadcast error, because arrays of shape `(2,)` and `(3,)` cannot be added element by element, and with `10.5` in the list `morning.dtype` came out as `float64`, since an array holds one type for all its values.
- 2 Dec 2026: **Squares of a Sorted Array (square, then sort):** I wrote the brute force: square each number into `new_list`, then `return sorted(new_list)`. My first version sorted before squaring, which breaks on negatives because `-4` becomes `16` after `-1` becomes `1`, and it also threw away the result of a `sorted()` call. When my coach asked which line is the slowest, I saw that `sorted` makes it O(n log n) time, with O(n) extra space for the new list.
- 1 Dec 2026: **Longest Consecutive Sequence (sorted, then a run counter):** After building it with hints earlier in the day, I rewrote it from memory in the evening: walk `sorted(set(nums))`, keep `current` and `count`, add 1 when a number is exactly `current + 1` and start again at `count = 1` when it isn't, and check `longest` after both branches. One hint named the two lines with slips, and I fixed them myself: a leftover `longest = i`, and `count=+1`, which sets count to +1 instead of adding. It passes all 11 local tests, but LeetCode rejects it, because sorting is O(n log n) and the problem asks for O(n), so the next step is the O(n) version with a set.
- 28 Nov 2026: **LLM-as-judge (the shape you ask for):** I wrote my judge loop from memory with a new question of my own, how many t's are in "letters". My first letter asked the judge for explanations and showed the format as `{"ranking":[answer,numbers]}`, so gpt-5-mini sent the ranking back as dicts holding the answers, and `entries[n - 1]` crashed with a TypeError. My coach's rule fixed it: the shape you ask for must be the shape your code reads. With `{"ranking": [answer numbers], "reason": "one sentence"}` in the letter, it returned `[2, 1]` and both numbers mapped to the right model names.
<!-- LATEST:END -->

## How I add one

```bash
./til "what I learned today"
```

The script files the note under today's date, refreshes the list above and opens a pull request for it. A check makes sure the days are in order, none is empty and the list matches, and the pull request merges once it passes. If a note with the same bold label is already in the log, the script stops and says when that one was written, since it is usually the same lesson again; `./til --again "..."` files it anyway. Away from my laptop, I open a [Today I learned issue](../../issues/new?template=til.yml) instead, from the GitHub app if need be, and a workflow files it straight to main, where the same check runs. If a day goes by without a note, another workflow opens a reminder issue in the evening and closes it once I've written one.
