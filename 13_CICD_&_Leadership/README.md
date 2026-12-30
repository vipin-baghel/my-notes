# Day 13 · CI/CD and quality leadership

[Previous day](../12_Voice_&_Chatbot_Testing/README.md) · [Next day](../14_Mock_Interviews/README.md) · [Practice workbook](Practice.md)

Follow a change from automated checks to a release recommendation. Practice explaining the risk to a developer, the release owner and a teammate learning to test it.

## Study order

| Lesson | Interview question | Practice |
|---|---|---|
| [1. CI/CD integration for QA](1_CI_CD_Integration_for_QA.md) | Your tests pass locally. How do you prove CI ran the same tests? | [Lesson 1](Practice.md#lesson-1) |
| [2. Release gates and rollback](2_Release_Gates_and_Rollback.md) | If 99 of 100 tests pass, what would make you hold the release? | [Lesson 2](Practice.md#lesson-2) |
| [3. Risk-based test strategy](3_Risk_Based_Test_Strategy.md) | You have nine minutes left. What do you test and what do you defer? | [Lesson 3](Practice.md#lesson-3) |
| [4. Mentoring, triage and quality leadership](4_Mentoring_and_Quality_Leadership.md) | How would you coach a teammate whose test passed for the wrong reason? | [Lesson 4](Practice.md#lesson-4) |

## Terms to know

- **CI**  Continuous integration gives feedback on changes as they are integrated.
- **Release gate**  A rule for deciding whether a version may move forward.
- **Canary**  An initial rollout to a limited group, monitored before expanding.
- **Residual risk**  What could still go wrong after the checks you completed.

## How to study

On your first pass, read through the sample interview answer. Predict the result of the short exercise before checking it. On the second pass, run the worked examples and explain one failure aloud.

The local Python examples use Python 3.10+ and synthetic data. Save the worked blocks under their suggested names in a practice folder. Keep files from the same lesson together for local imports. The workflow example is for reading. None of the exercises deploy a release.

## Final interview drill

A manager wants a decision in nine minutes. The change affects a corrected order lookup and a queue transfer. Pick the checks you would run first. Name one risk you cannot verify locally, who needs to resolve it and what evidence would change your recommendation.

[Previous day](../12_Voice_&_Chatbot_Testing/README.md) · [Next day](../14_Mock_Interviews/README.md)
