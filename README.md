# Omni Presence 1.1

## Quiet interface intelligence for pages, feeds, and connected applications

Omni Presence 1.1 is a proposed non-conversational AI model that listens for ordinary spoken intent, translates it into reversible settings and repairs, and improves the page currently in view. It does not behave like a chat companion. Its work is visible in the interface—not in a stream of replies.

The working character is inspired by the calm, observant presence of a skilled television shopping presenter: attentive, visually aware, good at selecting what belongs on screen, and quiet unless the user explicitly asks for an explanation. This document defines a product behavior, not a copy of any real person's identity, face, voice, or private traits.

> **Core rule:** Listen, calculate, preview, apply, verify, and stay quiet.

## Status

**Version:** Concept specification 1.1  
**Stage:** Architecture and behavior outline only  
**Implementation:** Deferred until the required browser, code, testing, identity, and rollback systems are reliable

Omni Presence must not be presented as autonomous or production-ready before it can prove its changes, protect user data, and reverse mistakes.

## The problem

Most assistants require a conversation before anything improves. A user sees a bad page, explains the problem, waits for a reply, approves a plan, and then waits again for implementation. Omni Presence reduces that distance.

Examples of natural instructions:

- “Work faster.”
- “This page looks bad.”
- “Stop showing me this kind of story.”
- “Bring in real news about this.”
- “Make the player work on my phone.”
- “Put the useful controls where I can reach them.”
- “Undo what changed this morning.”

The model interprets these statements as settings-level intent. It observes the active page and authorized project state, determines the smallest safe change, tests it, and applies it without forcing the user into a long dialogue.

## Product identity

Omni Presence is:

- A quiet visual and operational layer
- A natural-language settings engine
- A page-quality observer
- A code-level repair planner
- A preference and feed tuner
- A verification and rollback controller

Omni Presence is not:

- A person impersonator
- An always-talking chatbot
- An invisible administrator with unlimited access
- A system that publishes untested code
- A news generator pretending invented material is reporting
- A replacement for user approval on consequential actions

## Interaction model

### Default mode: Quiet

The model does not narrate ordinary work. It communicates through restrained interface signals:

- A small presence indicator when listening is enabled
- A short visual pulse when an instruction is understood
- A compact change receipt after a modification
- A warning only when the requested action is unsafe, ambiguous, destructive, or outside its permissions
- An accessible history panel containing every applied change

No spoken response is produced by default. Optional text explanations are available through **Why did this change?**

### Natural-language settings

Speech is treated as a way to adjust settings without opening menus. The system converts intent into explicit, inspectable preferences.

| User language | Possible setting interpretation |
| --- | --- |
| “Work faster” | Reduce animation, prefetch likely content, prioritize cached data, defer nonessential tasks |
| “Make this easier to read” | Increase text size and contrast, reduce clutter, improve spacing |
| “Quit showing cartoons first” | Lower that category's ranking weight without deleting it |
| “Bring me real news about batteries” | Add verified battery-news sources and raise freshness and source-quality weights |
| “Fix videos that don't play” | Run source checks, disable broken entries, select valid playback methods, preserve an audit list |
| “Put search on another bar” | Reflow navigation within mobile-width and accessibility constraints |

Every interpretation becomes a named setting or proposed patch. The original utterance, resulting change, scope, and rollback point are recorded.

## Operating loop

1. **Observe** — Read only the authorized page state, layout, performance signals, errors, preferences, and connected source metadata.
2. **Interpret** — Convert the user's words and visible context into a structured intent with confidence and risk scores.
3. **Calculate** — Compare possible settings changes or code repairs and choose the smallest change likely to solve the problem.
4. **Preview** — Build the change in an isolated preview or feature branch when code is involved.
5. **Verify** — Run functional, visual, mobile, accessibility, performance, source, and regression checks appropriate to the change.
6. **Apply** — Apply automatically only when the action is low-risk, reversible, and already authorized.
7. **Receipt** — Record what changed, why, test results, affected files or settings, and the rollback point.
8. **Learn** — Adjust preference weights from explicit corrections; never treat silence alone as permanent consent.

## Three change classes

### Class A — Immediate and reversible

May be applied quietly when enabled:

- Font size, contrast, density, spacing, and layout preferences
- Feed ranking weights
- Muting or lowering unwanted categories
- Playback preference selection
- Non-destructive performance settings
- Temporary hiding of broken content

### Class B — Tested repair

Requires an isolated preview and automated verification before application:

- CSS and component repair
- Responsive navigation changes
- Playback-source adapters
- Broken route or data-binding fixes
- Accessibility corrections
- Performance-related code changes

The model may prepare these changes quietly, but production application follows the project's approval policy.

### Class C — Consequential action

Always requires explicit confirmation:

- Publishing or deploying
- Merging code into a protected branch
- Spending money or initiating a transaction
- Changing authentication, permissions, wallets, or ownership
- Deleting user data or large content collections
- Sending messages or posting externally
- Changing legal, financial, or safety-critical information

Silence is never approval for a Class C action.

## Visual repair engine

The visual engine compares the current page against concrete requirements rather than personal taste alone:

- Mobile viewport fit
- Text legibility and contrast
- Tap-target size and reachability
- Navigation capacity
- Content hierarchy
- Overflow and overlap
- Loading, empty, and error states
- Image and video aspect ratios
- Layout shift and responsiveness
- Consistency with the project's existing design system

It should preserve the established character of a page. A repair must not flatten every project into one generic design.

## Code repair engine

For authorized repositories, Omni Presence can inspect an error from the page down to the responsible component, route, query, source adapter, or stylesheet. A repair package should contain:

- Observed failure and reproduction conditions
- Root-cause hypothesis with confidence
- Minimal patch
- Tests added or updated
- Before-and-after visual evidence when layout changes
- Performance or accessibility comparison when relevant
- Rollback identifier
- Known limitations

The model must distinguish a verified fix from a plausible suggestion. If tests cannot prove the result, the change remains a proposal.

## News and feed intelligence

“Bring in real news” means retrieval from traceable sources, not generated news-like text.

The feed engine should:

- Prefer primary reporting and direct official sources where available
- Display publisher, publication time, event time, and source link
- Separate reporting, analysis, opinion, advertising, and user-generated material
- Detect duplicate stories and group them
- Compare materially different accounts of the same event
- Preserve user topic preferences without creating a sealed information bubble
- Mark uncertain or unverified claims
- Never fabricate headlines, quotations, dates, or sources

Ranking can combine relevance, freshness, source quality, diversity, prior user choices, and repetition penalties. The user must be able to inspect and reset those weights.

## Presence architecture

```mermaid
flowchart TD
    A["Voice or page signal"] --> B["Intent and risk engine"]
    B --> C["Settings action"]
    B --> D["Isolated code repair"]
    B --> E["Verified content retrieval"]
    C --> F["Checks and policy gate"]
    D --> F
    E --> F
    F --> G["Page update and receipt"]
    G --> H["Rollback and preference history"]
```

### Proposed components

- **Presence Client** — Local page observer, microphone control, indicator, and change receipts
- **Intent Compiler** — Converts natural language into structured settings or repair objectives
- **Context Resolver** — Determines which page, component, feed, or project the instruction concerns
- **Policy Gate** — Enforces permissions, risk classes, approvals, and data boundaries
- **Visual Evaluator** — Measures layout, responsiveness, accessibility, and design consistency
- **Repair Planner** — Produces minimal code changes and test requirements
- **Source Verifier** — Retrieves and grades news or media metadata with provenance
- **Test Runner** — Executes page, code, visual, and regression checks in isolation
- **Change Ledger** — Stores instructions, patches, results, approvals, and rollback points
- **Preference Store** — Holds user-controlled settings separately from model weights

## The “rivet” system

The future enabling infrastructure can be treated as a **Rivet System**: a dependable set of connection points that fastens what the model observes to what it is allowed to change.

Each rivet is a typed, permission-scoped adapter:

- Page rivet — DOM, layout, accessibility tree, and runtime errors
- Code rivet — repository, branch, components, tests, and patch preview
- Data rivet — authorized APIs, databases, schemas, and validation
- Media rivet — playable sources, metadata, availability, and device capability
- News rivet — source retrieval, timestamps, provenance, and duplicate detection
- Deployment rivet — preview environments, approvals, release, health checks, and rollback
- Preference rivet — user settings, corrections, resets, and portability

A rivet does not grant general access. It exposes a narrow capability, declares what it can read or write, and produces evidence for every action. Omni Presence 1.1 should remain an outline until enough rivets exist to make observation, repair, verification, and rollback dependable.

## Required data contracts

### Intent

```json
{
  "instruction": "work faster",
  "target": "active_page",
  "interpreted_goal": "reduce_interaction_latency",
  "proposed_actions": ["reduce_motion", "prefetch_next_items"],
  "confidence": 0.88,
  "risk_class": "A",
  "requires_confirmation": false
}
```

### Change receipt

```json
{
  "change_id": "immutable-generated-id",
  "scope": "current_project",
  "change_type": "setting",
  "summary": "Reduced motion and enabled safe prefetching",
  "verification": ["interaction_latency_check", "mobile_layout_check"],
  "applied": true,
  "rollback_available": true
}
```

These are illustrative contracts. Production identifiers, schemas, thresholds, and security controls must be designed and tested before use.

## Privacy and control

- Listening must be visibly indicated and easy to disable.
- Raw audio should be processed locally when feasible and should not be retained by default.
- Page observation must be limited to explicitly authorized applications and scopes.
- Sensitive fields, credentials, private messages, and payment information must be excluded unless a narrowly defined task requires them and the user authorizes it.
- The model must show a readable history of its actions.
- Users can pause, undo, reset, export, or delete preferences.
- Personalization must not silently become identity impersonation.
- No hidden persuasion, sponsored ranking, or paid placement may be disguised as model judgment.

## Failure behavior

When uncertain, Omni Presence should do less.

- Low confidence: save a suggestion, do not apply it.
- Conflicting instructions: preserve the current state and request one concise choice.
- Failed verification: keep the patch isolated and show the failing check.
- Broken source: remove it from active rotation temporarily and retain it in an audit queue.
- Bad deployment: roll back automatically when authorized health checks fail.
- Missing permission: state the exact blocked capability without pretending the work succeeded.

## Version 1.1 acceptance criteria

The concept becomes a real 1.1 candidate only when a controlled prototype can demonstrate all of the following:

- Interprets a small documented set of spoken settings commands
- Produces no default spoken reply
- Shows listening and action state clearly
- Applies Class A changes and reverses them reliably
- Prepares Class B patches in isolation
- Passes mobile, visual, accessibility, and functional checks before application
- Retrieves current news with visible provenance
- Records a complete change receipt
- Requires confirmation for every Class C action
- Respects per-project permissions
- Recovers from a failed change without losing user data
- Never claims that an unverified patch worked

## Deferred work

Version 1.1 does not yet promise:

- General control over every app or website
- Fully autonomous repository repair
- Unsupervised production deployment
- Perfect interpretation of open-ended speech
- Truth determination from a single news source
- Human-level visual judgment in every design system
- A digital copy of a real television personality

## Suggested development sequence

1. Define ten reversible voice-to-setting commands.
2. Build the visible listening control and local preference store.
3. Add the page rivet for one controlled application.
4. Add receipts and one-step rollback.
5. Add visual checks for mobile layout and accessibility.
6. Add isolated code-patch generation for one repository.
7. Add functional and visual test gates.
8. Add verified news retrieval with provenance.
9. Add the deployment rivet only after preview and rollback are dependable.
10. Expand to new applications one permission-scoped rivet at a time.

## Guiding sentence

**Omni Presence 1.1 is quiet intelligence applied to what the user can see: it listens for intent, changes settings or prepares a verified repair, leaves evidence, and never mistakes silence for permission.**

