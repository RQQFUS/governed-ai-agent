# Agent Governance Checklist by Autonomy Level

A one-page check for anyone putting an AI agent to work. Plain language, no vendor names.

How to use it: find the highest level your agent reaches. Check every box at that level and every level below it. An unchecked box is either a gap to fix or a risk a named senior Leader signs for.

## Level 0: Fixed automation
Scripts and rules. No AI.
- [ ] One person owns it by name.
- [ ] It's in the system inventory.
- [ ] Changes go through normal change control.
- [ ] Failures alert a person.

## Level 1: AI-augmented automation
AI helps inside a fixed path someone else designed.
- [ ] The model and version are recorded.
- [ ] Inputs and outputs are logged.
- [ ] Data rules are written: what it may see and what it may never see.
- [ ] A person can override any AI output.

## Level 2: Agentic assistant
It works out what you want and proposes the outcome.
- [ ] Written intent: what it's for, and what it must never do.
- [ ] A person approves outcomes before they take effect.
- [ ] Every tool it can call is listed. Each tool is a permission, granted on purpose.
- [ ] Least privilege: read-only unless the job needs write access.
- [ ] People are told when they're dealing with AI.

## Level 3: Plan and reflect
It builds and adjusts its own multi-step plan.
- [ ] Plans are logged before they run.
- [ ] Hard stops: some actions always need a person (spending money, deleting data, contacting anyone outside the company, changing access).
- [ ] Step and time limits, so it can't loop forever.
- [ ] Logs show what it actually pulled and did. Its own summary doesn't count as evidence.
- [ ] Prompt injection is tested. Documents and web pages it reads can carry hidden instructions.
- [ ] The kill switch has been tested, not just installed.

## Level 4: Self-refinement
It updates its own instructions or skills.
- [ ] Every self-change is versioned and reviewable, the same as code.
- [ ] A self-change can never widen its own permissions.
- [ ] Rollback to the last good version has been tested.
- [ ] Tests rerun after every change.
- [ ] Someone reviews what it taught itself on a set schedule.

## Level 5: Full autonomy
It sets its own sub-goals and methods.
- [ ] A named executive signs for the risk.
- [ ] Monitoring runs outside the agent's control.
- [ ] There's an incident plan for this agent, and the team has rehearsed it in a tabletop exercise.
- [ ] Counsel has reviewed the regulatory fit (EU AI Act, NIST AI RMF, sector rules).
- [ ] Autonomy is granted for a set period, then reviewed and renewed or pulled back.

## Why levels

The 2026 Stanford AI Index shows agents still fail about a third of multi-step computer tasks. An agent at Level 1 that gets something wrong produces a bad draft. An agent at Level 4 that gets something wrong can rewrite the rules it runs on. Controls should grow with the damage an agent can do on its own.

The Army calls the underlying idea mission command: give clear intent and clear limits, then trust people to act inside them. This checklist is the written version of those limits for an agent.

---

Lonnie Colbert | github.com/RQQFUS | Personal project, not affiliated with any employer or government agency. Autonomy levels adapted from published five-level agentic automation frameworks, as presented in UC Berkeley Executive Education's AI: Business Strategies and Applications (Nov 30, 2026). Controls are my own. Not legal advice.
