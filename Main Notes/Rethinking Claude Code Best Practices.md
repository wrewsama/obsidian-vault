Tags:
- [[Agentic Engineering]]
---
- how sessions look like in Anthropic now (Nov 2026)
    - sessions verify their own output and make fixes
    - sessions manage other sessions
    - humans context switch between multiple PRs, providing the final review for most of them
- auto mode is now better than humans at catching dangerous commands, but it's not infallible
    - use explicit denylist settings for very dangerous commands, especially those that cannot be "undone"
- set up multiple verification steps (e.g. unit test, build, check against a screenshot, etc.)
    - if using scripts to verify, ensure failures exit with status code 2 (agent continues on status code 1)
- use a single orchestrator session per project to spin up new sessions for each code change and verifying them
    - worker sessions -> coder like Opus
    - orchestrator / verifier -> judge like Fable
---
Source: https://youtu.be/vlfCjWuv4es?si=okIuKm_qS_8qMu8B
