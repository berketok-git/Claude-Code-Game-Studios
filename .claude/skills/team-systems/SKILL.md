---
name: team-systems
description: "Orchestrate the systems team: coordinates systems-designer, economy-designer, gameplay-programmer, ui-programmer, analytics-engineer, and qa-tester to design, implement, and validate progression, crafting, economy, and other cross-cutting game systems."
argument-hint: "[system feature description]"
user-invocable: true
allowed-tools: Read, Glob, Grep, Write, Edit, Bash, Task, AskUserQuestion, TodoWrite
---
When this skill is invoked, orchestrate the systems team through a structured pipeline.

**Decision Points:** At each phase transition, use `AskUserQuestion` to present
the user with the subagent's proposals as selectable options. Write the agent's
full analysis in conversation, then capture the decision with concise labels.
The user must approve before moving to the next phase.

## Team Composition
- **systems-designer** — Core system rules, tuning knobs, progression curves, edge cases
- **economy-designer** — Resource flows, sinks/faucets, rewards, anti-exploit balancing
- **gameplay-programmer** — Core implementation of the system logic
- **ui-programmer** — Any player-facing screens, feedback, status displays, or menus
- **analytics-engineer** — Telemetry hooks, KPIs, validation metrics, live tuning observability
- **qa-tester** — Test cases, edge-case validation, exploit hunting, regression coverage

## How to Delegate

Use the Task tool to spawn each team member as a subagent:
- `subagent_type: systems-designer` — define system rules, progression curves, and tuning knobs
- `subagent_type: economy-designer` — validate sinks/faucets, rewards, balance risks, exploits
- `subagent_type: gameplay-programmer` — implement system logic and data flow
- `subagent_type: ui-programmer` — implement player-facing UI and feedback surfaces
- `subagent_type: analytics-engineer` — define telemetry and live validation metrics
- `subagent_type: qa-tester` — validate edge cases, exploits, and regressions

Always provide full context in each agent's prompt (design doc path, relevant
files, target audience, progression goals, economy constraints, and platform
context). Launch independent agents in parallel where the pipeline allows it.

## Pipeline

### Phase 1: System Design
Delegate to **systems-designer**:
- Create or update the design document in `design/gdd/`
- Define the system's core loop, player motivation, detailed rules, formulas,
  progression or unlock structure, edge cases, dependencies, tuning knobs, and
  acceptance criteria
- Call out which parts are content-driven vs code-driven
- Output: completed design document

### Phase 2: Economy + Balance Validation
Delegate to **economy-designer**:
- Review the design doc for resource loops, inflation risk, grind risk, dominant
  strategies, dead content, and exploit surfaces
- Recommend safe ranges for rewards, costs, timers, and drop rates
- Output: balancing memo with recommended adjustments

### Phase 3: Architecture
Delegate in parallel:
- **gameplay-programmer**: propose code architecture, data boundaries, save/load impact, and integration points
- **ui-programmer**: identify all player-facing surfaces and data binding needs
- **analytics-engineer**: define telemetry events, KPIs, and debugging hooks

Output: architecture sketch with file list, data flow, UI touchpoints, and telemetry plan

### Phase 4: Implementation
Delegate in parallel:
- **gameplay-programmer**: implement the core system logic
- **ui-programmer**: implement menus, HUD elements, and feedback surfaces if needed
- **analytics-engineer**: wire telemetry, event naming, and validation counters

### Phase 5: Integration
- Wire gameplay logic, UI, persistence, and telemetry together
- Ensure key values are data-driven and designer-tunable
- Verify save compatibility and state transitions if the system persists across sessions

### Phase 6: Validation
Delegate to **qa-tester**:
- Write test cases from the acceptance criteria
- Validate documented edge cases
- Search for exploit loops, progression breaks, reward duplication, and stale UI states
- Run regression checks on related systems
- Output: validation report with severity-ranked findings

### Phase 7: Sign-off
- Collect results from all team members
- Report feature status: COMPLETE / NEEDS WORK / BLOCKED
- List outstanding risks, tuning follow-ups, and telemetry items to monitor after ship

## Output
A summary report covering: design status, economy risks, implementation status,
UI coverage, telemetry readiness, test results, exploit findings, and any open issues.
