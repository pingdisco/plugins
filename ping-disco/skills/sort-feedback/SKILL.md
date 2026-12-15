---
name: sort-feedback
description: Sort the users' feedback in Ping Disco, so that nothing waits. Use when the developer asks to sort, triage or check their Ping Disco feedback, or says "trie les retours".
---

# Sort Ping Disco feedback

1. Call `list_feedback`, then `get_feedback` for each user whose feedback has messages waiting.
2. For each waiting message, as the Ping Disco server instructions say:
   - a point to act on (a bug, an idea, a question, a file) → `dispatch` it to an existing discussion of that user or a new one with a short plain title;
   - surely small talk (thanks, "ok", a reaction) → `set_aside` with reason `small_talk`;
   - not clear enough to decide → ask the user one precise question, replying to that message, and `set_aside` with reason `awaiting_tester`.
3. Never close a user's feedback.
4. Tell the developer in a few lines what went where and what needs their decision.
