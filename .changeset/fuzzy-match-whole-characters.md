---
"@ui-sdk/core": patch
---

Fuzzy match highlighting now marks a whole character outside the Basic Multilingual Plane, like an emoji, instead of half of it. `matchRanges("x😀ya", "😀a", "fuzzy")` returned a range ending inside the emoji, so the highlighted segment held a lone surrogate and rendered as a replacement character.
