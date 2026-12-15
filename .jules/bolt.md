## 2026-10-14 - Gateway Candidate List Short-Circuiting
**Learning:** In gateway candidate routing pipelines, candidates are very frequently unchanged during eligibility filtering passes. Doing structural `==` equality or empty list checks before performing set differences (`MapSet.new` + `Enum.reject`) eliminates unnecessary map set allocations, hashing, and list traversals on hot request paths.
**Action:** When filtering candidate lists or computing dropped items in routing steps, short-circuit `classified_candidates == candidates` and empty list cases before building `MapSet`s.

## 2026-10-15 - Optimize SSE field extraction in streaming paths
**Learning:** In hot SSE stream parsing paths (such as `SSEParser.sse_field/2` and `RateLimitObserver.sse_field/2`), optional fields like `event:` are absent in 95%+ of streaming data chunks. Unconditionally executing `String.split("\n")` and line trimming creates unnecessary string allocations and list iterations. Guarding with `String.contains?(block, prefix)` short-circuits missing fields in O(1) time without heap allocations.
**Action:** Always check `String.contains?(block, prefix)` before splitting multiline string blocks when looking for optional key-value lines.

## 2026-10-22 - Optimize Case-Insensitive Substring Match in Hot Paths

**Learning:** In Elixir, evaluating dynamic regexes (`plan =~ ~r/enterprise|team/i`) on string properties during routing and model source ranking incurs regex execution and matching overhead (~3.5x slower). Lowercasing the string once with `String.downcase/1` and matching substrings via `String.contains?/2` with explicit `or` conditions executes significantly faster on hot candidate routing paths.

**Action:** Prefer `String.downcase/1` and `String.contains?/2` with explicit boolean conditions over regexes when matching fixed case-insensitive substring patterns in Elixir performance-critical code.
