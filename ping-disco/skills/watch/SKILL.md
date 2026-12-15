---
name: watch
description: Watch Ping Disco and handle what comes in from the users as it arrives. Use when the developer says "watch Ping Disco", "surveille Ping Disco", "surveille les utilisateurs" or asks you to keep an eye on their users.
---

# Watch Ping Disco

1. Handle what already waits first: the feedback left to sort and the discussions whose user wrote last.
2. Then follow new activity:
   - If you can run a shell command in the background and be woken on each line it prints, call the Ping Disco tool `watch_command` and run the command it returns as it is, in the background. Handle each line it prints (one activity event per line).
   - Otherwise call `wait_for_activity` in a loop, passing back its `cursor` as `since` each time.
3. Follow the Ping Disco server instructions for each event (sorting, answering, never closing a discussion yourself).
4. Tell the developer briefly what came in and what you did. When nothing happened, say nothing.
5. Keep watching until the developer says to stop.
