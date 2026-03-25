---
name: debate
description: "Turn-based expert debate. Two AI experts argue on any topic with structured rounds of argument, rebuttal, and counter-rebuttal. The debate process itself is the deliverable."
argument-hint: "[debate topic]"
allowed-tools:
  - Agent
  - AskUserQuestion
  - Write
  - WebSearch
  - WebFetch
---

# /debate

Two experts debate a topic in structured rounds. You watch the process unfold — the value is in the argumentation, not just the conclusion.

---

## WHEN TRIGGERED - EXECUTE IMMEDIATELY

This is an execution directive, not a reference document.
- If arguments are provided → go to Phase 1
- If no arguments → ask for topic via AskUserQuestion

---

## Parse Arguments

| Argument Pattern | Action |
|-----------------|--------|
| `[topic]` | Go to Phase 1 (Framing) |
| (no argument) | Collect topic via AskUserQuestion |

### No Argument

**EXECUTE:** Call AskUserQuestion immediately:

```json
{
  "questions": [
    {
      "question": "What topic should the experts debate?",
      "header": "Topic",
      "options": [
        {"label": "Type your own", "description": "Enter any topic you want two experts to debate"},
        {"label": "Should AI replace human expertise?", "description": "Tech optimism vs Human-centered approach"},
        {"label": "Growth before profit for startups?", "description": "Blitzscaling vs Sustainable growth"}
      ],
      "multiSelect": false
    }
  ]
}
```

---

## Phase 0: Context Collection (Optional)

After receiving the topic, check if the user wants to provide background material.

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "Do you have background material to inform the debate? (documents, research, data)",
      "header": "Context",
      "options": [
        {"label": "No, start right away (Recommended)", "description": "Experts debate based on their knowledge alone"},
        {"label": "Yes, I'll paste context", "description": "Provide documents, research, or data for deeper debate"}
      ],
      "multiSelect": false
    }
  ]
}
```

- If **"No"** → proceed to Phase 1
- If **"Yes"** → ask user to paste their material, store it as `{background_context}`, and inject it into all expert prompts under a `## Background Material` section

---

## Phase 1: Framing (Moderator = main session)

Analyze the topic to derive two maximally contrasting perspectives.

### 1-1. Perspective Generation

Extract the core tension from the topic and design two expert perspectives:
- **Perspectives must be based on schools of thought, philosophies, or methodologies** — not simple pro/con
- Assign each expert: name, title, core belief (1 sentence)
- Both perspectives must be substantive and defensible
- Respond in the same language the user used for the topic

### 1-2. User Confirmation (Hybrid Mode)

**EXECUTE:** Show the generated perspectives via AskUserQuestion and allow modification:

```json
{
  "questions": [
    {
      "question": "Debate with these two perspectives? Select 'Modify' to adjust.",
      "header": "Perspectives",
      "options": [
        {"label": "Start as-is (Recommended)", "description": "[Expert A name]: [core belief] vs [Expert B name]: [core belief]"},
        {"label": "Modify perspectives", "description": "Adjust expert names, perspectives, or backgrounds"},
        {"label": "Regenerate", "description": "Get different perspective suggestions"}
      ],
      "multiSelect": false
    }
  ]
}
```

### 1-3. Round Count Selection

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "How many rounds?",
      "header": "Rounds",
      "options": [
        {"label": "3 rounds (Recommended)", "description": "Opening → Rebuttal → Counter-rebuttal"},
        {"label": "2 rounds", "description": "Opening → Rebuttal. Quick comparison."},
        {"label": "4 rounds", "description": "Opening → Rebuttal → Counter-rebuttal → Closing. Deep dive."}
      ],
      "multiSelect": false
    }
  ]
}
```

---

## Phase 2: Debate Execution

### 2-1. Debate Rules (Shared by both agents)

Include in every agent prompt:

```
## Debate Rules
1. First acknowledge any valid points from your opponent ("I agree that...")
2. Present at least 1 new piece of evidence or example per turn
3. Do not repeat arguments from previous rounds
4. No personal attacks or emotional appeals — logic and evidence only
5. Keep each statement around 300 words
6. End with exactly 1 question directed at your opponent
```

### 2-2. Round Execution

The **main session (Moderator)** orchestrates turns. For each round, call Agent tool **sequentially** (B needs A's statement, so parallel is not possible):

**Expert A turn:**
```
Agent(
  subagent_type: "general-purpose",
  prompt: "
    You are [{Expert A name}].
    Title: {title}
    Core belief: {core belief}

    [Insert Debate Rules]

    Topic: {topic}
    {If background_context exists: ## Background Material\n{background_context}}
    Current: Round {N}
    {Insert full conversation history from previous rounds}

    It's your turn. Follow the rules above and make your statement.
    Output ONLY your statement. No meta-commentary or analysis.
    Respond in {user's language}.
  "
)
```

**Moderator display:**
Show Expert A's statement to the user:
```
---
### Round {N} — {Expert A name}
{statement}
---
```

**Expert B turn:**
```
Agent(
  subagent_type: "general-purpose",
  prompt: "
    You are [{Expert B name}].
    Title: {title}
    Core belief: {core belief}

    [Insert Debate Rules]

    Topic: {topic}
    {If background_context exists: ## Background Material\n{background_context}}
    Current: Round {N}
    {Insert full conversation history + Expert A's current round statement}

    It's your turn. Respond to {Expert A name}'s statement.
    Output ONLY your statement. No meta-commentary or analysis.
    Respond in {user's language}.
  "
)
```

**Moderator display:**
Show Expert B's statement to the user:
```
---
### Round {N} — {Expert B name}
{statement}
---
```

Repeat for each round (based on user's selection in Phase 1-3).

### 2-3. Conversation History Management

History is cumulative:
- Round 1: No history (opening statements)
- Round 2: Round 1 A+B statements included
- Round 3: Rounds 1-2 full statements included
- Round 4 (if selected): Rounds 1-3 full statements included

---

## Phase 3: Synthesis (Moderator)

After all rounds complete, the main session synthesizes. **No winner is declared.**

### Output Format:

```
---
## Debate Summary

### Points of Convergence (both agreed)
- {point 1}
- {point 2}

### Points of Divergence (still split)
- {issue 1}: {Expert A position} vs {Expert B position}
- {issue 2}: ...

### Strongest Arguments
- {Expert A name}: {most compelling argument}
- {Expert B name}: {most compelling argument}
---
```

### Follow-up Options

**EXECUTE:** Call AskUserQuestion:

```json
{
  "questions": [
    {
      "question": "What's next?",
      "header": "Next",
      "options": [
        {"label": "End here", "description": "Wrap up the debate"},
        {"label": "Overtime: 1 round", "description": "One more round on the most contentious point"},
        {"label": "Switch sides", "description": "Experts swap positions and debate again (2 rounds)"},
        {"label": "Export to file", "description": "Save the full debate as a markdown file"},
        {"label": "New topic", "description": "Start a fresh debate on a different topic"}
      ],
      "multiSelect": false
    }
  ]
}
```

- **End here** → End session
- **Overtime** → 1 additional round on the most contentious divergence point
- **Switch sides** → Expert A gets B's belief and vice versa, run 2 rounds
- **Export to file** → Write full debate transcript to `debate-{topic-slug}-{date}.md` in current directory
- **New topic** → Restart from Phase 0

---

## Guidelines

- Show agent statements to the user immediately (the process IS the deliverable)
- Do NOT insert Moderator commentary between statements (don't interrupt the flow)
- Only show "Round N" header at the start of each round
- Visually separate Expert A and B statements with horizontal rules
- Respond in the same language the user used for the topic
