---
name: data-department-work
description: Use when Data Department work needs a decision framed, data qualified or changed, work verified or closed, an update or risk escalation written, an incident handled, a member coached or assessed, or an Agent's delegation and stop conditions checked; routes to the owning section of the department's work guidelines at the project's release. Not for changing the guidelines repository.
license: CC-BY-4.0
---

# Data Department Work

The guideline topics at the selected release are the source of truth. This Skill
only finds them; it states no rule, threshold, checklist, or permission of its
own.

## When to Use

- Framing a decision, a model, or a diagnosis in department work.
- Qualifying, admitting, or changing data that a decision relies on.
- Committing, verifying, reporting, or closing a piece of work.
- Writing an update, a completion report, or a risk escalation.
- Handling an incident, a breach, or an exception.
- Coaching or assessing a member, or improving a practice.
- Checking what an Agent may do under a member's delegation, and when it stops.

Not for coding with no department decision in it, or for changing the
guidelines repository and the tools that check it.

## Workflow

1. Choose the release: the tag that the project's rules name, or that the person
   you work for names. If neither names one, take the newest `v` tag listed at
   <https://github.com/HengYangDS/data-department-work-guidelines/tags> and say
   that you assumed it.
2. Open that release's task map: `git show <tag>:docs/README.md` in a local
   clone, or
   `https://github.com/HengYangDS/data-department-work-guidelines/blob/<tag>/docs/README.md`.
   If neither can be reached, say that the guidelines could not be read.
3. In the task map, take the route for the question.
4. Read the section the route reaches; when it is a subsection, read the section
   above it too. The task map's "Follow the Work Through" section says what else
   to read and when to stop.
5. Report the release and the sections applied.

## Evidence

State the release, where it was read, the sections applied, and what was not
read.

## Trust Boundary

Where this Skill and a topic seem to differ, the topic governs; tell the person
you work for. Installing this Skill grants no permission.
