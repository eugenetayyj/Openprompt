I need your help setting up a way to measure whether our agentic
development framework is improving from one version to the next.
Start by reading the repo, then give me a written plan. Don't build
anything until I've approved the plan.

Background
Our framework (the ADLC) is a chain of agent skills, each turning one
document into the next, with a human approving each handoff by
merging a PR and moving a Jira ticket:
- Brainstormer: business ask -> intent files (requirements, test cases)
- Designer: intent -> spec
- Builder, Tester, Implementation Reviewer: spec -> code, tests, reports
We are using it to re-platform an application from Java to Python.
That re-platform is our benchmark task, because the Java app gives us
a ground truth: the Python result should behave the same way.

What "better" means
A framework version is better if, on the same benchmark stories with
the same model, averaged over at least 3 runs, it improves one of
these without worsening the others:
1. Quality: pass rate on hidden parity tests
2. First-pass rate: stories passing those tests at first submission
   with no human correction
3. Human effort: gate send-backs, On Holds, and manual interventions
   per story
4. Consistency: spread of the scores across runs
5. Safety: share of deliberately planted problems the gates catch

Two kinds of run
Per-stage runs give one skill a frozen, known-good input and score
only its output:
- Brainstormer: intents vs a behaviour checklist (coverage, and
  invented requirements)
- Designer: spec vs a frozen intent (everything covered, nothing added)
- Build trio: code vs hidden parity tests
- Tester and Reviewer: a frozen branch with planted bugs (bugs
  caught, false alarms)
End-to-end runs start from the Java code and run every stage, scoring
only the final result. Per-stage runs tell us which skill changed.
End-to-end runs tell us whether the whole chain got better, including
handoff problems between skills.

What the plan should cover
- A benchmark slice of 3 to 5 stories (easy, dependent, messy)
- A behaviour checklist template. A human who knows the Java app
  fills it in. Don't write its contents yourself, because it is the
  answer key the agents get graded against.
- A fact sheet and answers file that replay the human's replies, so
  runs are repeatable. Questions they don't cover get "not specified".
- Hidden tests built from recorded Java outputs, stored where the
  framework's agents can't read them
- Branching: a frozen base tag, and one throwaway target branch per
  run (bench/<version>-run<n>/main) that story PRs merge into, with
  the same branch protection as production
- A score sheet with one row per story per run
- A run protocol: pinned model version, scripted gate decisions, and
  3 baseline runs of the current framework before any change

Constraints
Keep the first version manual and small: a spreadsheet and existing
Jira and git history are fine. Use only tools already available in
this environment, and ask before adding any dependency.

In your plan, list what you couldn't determine from the repo. I
expect that to include whether the Java app can be run to record
outputs, where the framework's skill files live and how they are
versioned, and whether the agent tool can run non-interactively. If
something is unclear, ask me rather than guessing.