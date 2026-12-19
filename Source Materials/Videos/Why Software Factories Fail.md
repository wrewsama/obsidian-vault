Tags:
- [[Agentic Engineering]]
---
- vibecoding a side project and maintaining a 10-year-old enterprise system have completely different constraints
- agents are poor at maintainability, making them struggle with new changes after a few months
    - becomes increasingly difficult to change one place without breaking another place
    - reason: objective function in the training process rewards "completing" the task, doesn't measure maintainability of the solution
- necessary preparations (~30 min of manual work before letting the agent cook)
    - product review
    - (high level) system architecture
    - (low level) program design (e.g. interfaces, test approaches, component trees, etc.)
    - high-level implementation steps (e.g. feature 1 first, test, then feature 2)
    - verification process
- improves the AI code quality and makes human review easier
---
Source: https://youtu.be/Ib5GBkD555M?si=5-XZop7u-1ZrzF2n
