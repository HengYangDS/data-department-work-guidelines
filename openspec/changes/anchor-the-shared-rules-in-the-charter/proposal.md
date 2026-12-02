# Proposal

## Why

The rules that every topic needs have no addressable home of their own. The stop rule sits under the
charter's `#purpose`, which five links on four pages use for it; the rule words share
`#form-follows-risk` with the risk levels; "decision owner" is used 24 times and defined nowhere; the
work record goes by several names, such as "existing work record" and "existing ticket" (`git grep` on
`7d64e5fb`). A reader also cannot always tell what binds and whom: the charter makes a rule stated as
fact bind like must everywhere outside examples, so purpose and route sentences in a topic's opening
can read as rules, and sentences say "you" for a duty only one role can carry
(`build/evidence/expert-committee-20261201-repo/content.md`, findings 1 to 5).

On 2026-12-02 the department head decided how the topics are read: they form three layers, with the
charter as the core; a rule that binds only a role names that role as its subject; and only a topic's
body sections bind, while its opening, terms and labelled examples do not. The approved plan's item
B4a gives the charter one section and anchor for each shared rule
(`build/evidence/retrospectives/2026-12-01.md`).

## What Changes

- The charter opens with when to use it, whom it applies to, a route, and the purpose of the guidelines,
  and it states no rule there. New sections hold what several topics share:
  - **How to Read a Rule**: the rule words, whom a rule binds, and which parts of a topic bind.
  - **Stop and Escalate**: the stop rule from Purpose and the boundary and breach rule from the four
    boundaries.
  - **Work from Evidence**: the rules that stood in Purpose.
  - **Roles and Records**: defines the decision owner and the work record, and holds the role rule
    from Guideline Stewardship.

  "From Principle to Action" names the three layers, lists the topics by them and adds grades, tiers,
  and growth. The charter's writing duty moves to communication, after the quoted definition. The old
  `#purpose` keeps one line that points to the new sections.

- In the seven other topics, each rule in the opening moves, unchanged except for the subjects that
  design D9 names, to the body section that the design names, or leaves where a body section already
  states it whole. The opening keeps when to use,
  the route and the purpose.
- `README.md` and the task map route to the duties they stated instead of stating them.
- The links to the stop rule and to the breach rule point to `charter.md#stop-and-escalate`.
- Five sentences that say "you" for a duty only one role carries name the decision owner, the
  authorized owner or managers (design D9).
- The editing step in Contributing says that a topic states a rule of the charter or of a topic in its
  own or a higher layer only by linking to it, and states only what differs.
- Specifications:
  - `guidance-discovery` adds a requirement that a reader can tell what binds and whom.
  - `publication` adds a scenario on a moved section to its version requirement.

## Duties

No duty is added. Two change in reach, and four sentences change subject:

- A rule stated as fact binds like must only in a body section. Purpose, route and definition
  sentences in an opening stop binding; each opening sentence that is a rule moves, unchanged, to a
  body section of the same topic, or leaves where a body section already states it whole (design D5);
  the only change to a moved sentence is a subject that D9 names.
  An example labelled as such binds no one in any of its paragraphs, as before.
- The rule words now say that "you" binds every member and Agent and that a rule binding only a role
  names it. Five sentences said "you" for a duty only one role carries, and now name that role:
  the use of a tier, publishing a period's terms and the assessors' agreement rate (the decision
  owner, as `grow.md` names for tiers), delegating a responsibility of the next grade (the authorized
  owner, as the same paragraph names), and repairing the management system (managers, in their
  section of `evolve.md`). Read as written before, they bound every member; the role was the only
  one able to carry them. Other such sentences may remain until B4b reads them all.
- The writing duty that the charter stated moves, unchanged, to the communication topic that owns
  its definition, and the asset-admission duty to the charter's Work from Evidence.

Compatibility: minor. No rule loses force, since each rule that stood in an opening or moved within
the charter is stated in a body section; the anchors that move keep a pointer (design D7); the five
subjects name who could already carry the duty.

## Capabilities

### New Capabilities

None.

### Modified Capabilities

- `guidance-discovery`: adds "A reader can tell what binds and whom".
- `publication`: "Versions follow the compatibility of the public surface" gains the scenario "A
  section moves".

## Impact

- Pages: `docs/charter.md`, the openings of the seven other topics, five role subjects in `grow.md`
  and `evolve.md`, one sentence each in `communicate.md` and `grow.md`, `README.md`, `docs/README.md`,
  `CONTRIBUTING.md` and `CHANGELOG.md`.
- Anchors: `charter.md#purpose` stays as a pointer; `#how-to-read-a-rule`, `#stop-and-escalate`,
  `#work-from-evidence` and `#roles-and-records` are new. No other anchor changes.
- Not in scope:
  - restatements of shared rules in the topics, the stop triggers that differ between pages, a
    search of the other "you" sentences for a role's duty, the shared rules that stay in Form Follows
    Risk, and "Blocked" (B4b, after the department head's decision on which copy prevails);
  - moving emergencies, coaching and the work score (B4c);
  - naming ETHOS's writing standard as the source of the definition (after ETHOS releases the
    corrected copy).
