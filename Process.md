<h1>Bros Writing Code — Software Engineering Process</h1><p>This document describes how Bros Writing Code plans, develops, reviews, integrates, and releases software for CSE 210. We use a lightweight Scrum process, GitHub Issues for tracking work, and short-lived branches with reviewed pull requests. Our goal is to keep <code dir="ltr">main</code> stable, make work visible, and integrate changes frequently.</p><p>The meeting schedule, issue-based work, short-lived branches, ADRs, versioning conventions, CI checks, and mandatory teammate approval reflect the process discussed by the team. The detailed merge coordination and repository protection rules below are proposed additions to make that process consistent. This document specifies the intended workflow; it does not claim every automation or repository setting is already enabled.</p><h2>1. Meetings and sprint planning</h2><div><div><div>

All meeting times are in San Diego local time (Pacific Time).
<table>
  <thead>
    <tr>
      <th>Meeting</th>
      <th>Schedule</th>
      <th>Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Quick sync</td>
      <td>Monday, Wednesday, Friday at 10:15 a.m.; 20–30 minutes maximum</td>
      <td>Share progress, identify blockers, and coordinate reviews and merges.</td>
    </tr>
    <tr>
      <td>Working session</td>
      <td>Tuesday at 4:00 p.m.; up to one hour</td>
      <td>Discuss implementation, resolve blockers, and collaborate.</td>
    </tr>
    <tr>
      <td>Sprint review, retrospective, and planning</td>
      <td>Thursday at 4:00 p.m.; up to one hour</td>
      <td>Review the previous sprint, record lessons, and plan the next sprint.</td>
    </tr>
  </tbody>
</table>


</div></div></div><p>Documentation-only or test-only changes generally do not require a package release. New functionality requires the appropriate version increment. Bug fixes intended for publication require a patch release unless part of a larger release.</p><p>Version numbers must be based on the latest <code dir="ltr">main</code>. Two PRs must not independently publish different code under the same version. After another version-changing PR merges, update the next PR's version before merging. Keep lockfile package metadata consistent where applicable.</p><p>For changes released individually, update <code dir="ltr">package.json</code> and the application's displayed version in the PR. A named release owner coordinates package publication and the website's npm reference. If the team chooses to batch several PRs into one release, state that plan in the linked issues and use one release PR to apply the final version consistently.</p><p><strong>Merging to <code dir="ltr">main</code>, publishing an npm package, and deploying the website are separate events.</strong> A merged fix is not available on the live website until the intended package is published and the site references and deploys it.</p><p>The release owner should:</p><ol start="1"><li>Confirm the release commit is on <code dir="ltr">main</code> and its required checks pass.</li><li>Confirm the version, release contents, and brief release notes.</li><li>Publish through the team's authorized release workflow and tag the released commit consistently.</li><li>Confirm the package version is available before deploying a website that references it.</li><li>Ensure the displayed website version and npm script reference match the intended release.</li><li>Smoke-test the deployed site, including the changed functionality, and record the release result.</li></ol><p>Do not point the live site to an unpublished package version. If publication and deployment cannot happen together, stage the website reference update until the package is available. The earlier report of a site loading <code dir="ltr">1.0.12</code> while fixes were awaiting <code dir="ltr">1.0.13</code> illustrates why deployment verification is necessary; those numbers are historical examples, not a statement of the current release.</p><h2>9. Testing, CI, and engineering improvements</h2><p>The local build and full test suite are required before review. CI provides repeatable verification for PRs and for <code dir="ltr">main</code>; a failed check must be investigated before merging or releasing.</p><p>Tests should cover new functionality and regressions, including relevant input validation, rendering, zoom/pan behavior, and edge cases. Use existing project commands and document them in the contributor instructions so everyone runs the same checks.</p><p>The following improvements came from the team's notes on professor feedback and should be tracked as backlog work until implemented and verified:</p><ul><li>Enforce linting in CI.</li><li>Generate documentation from JSDoc comments.</li><li>Add repeatable performance benchmarks and regression checks.</li><li>Evaluate visual or pixel-level regression tests for chart rendering.</li><li>Maintain architectural diagrams alongside meaningful design changes.</li><li>Validate structured input or configuration against a documented schema where appropriate.</li><li>Automate commit or PR-title convention checks where useful.</li></ul><p>Do not describe planned checks as active safeguards until their workflows are in place and passing.</p><h2>10. Definition of Done</h2><p>An implementation issue is Done when:</p><ul><li>Its acceptance criteria are satisfied.</li><li>Its code, tests, documentation, and ADR where required are complete.</li><li>The branch has incorporated the latest <code dir="ltr">main</code>, with conflicts resolved and combined behavior checked.</li><li>The local build, full test suite, and required CI checks pass.</li><li>At least one teammate other than the author has approved the final changes.</li><li>Review conversations are resolved and the PR is merged into the correct team's <code dir="ltr">main</code>.</li><li>Applicable version changes are consistent and release follow-up is recorded.</li></ul><p>A release or deployment issue is Done only after publication/deployment and smoke testing also succeed. If a feature is merged but awaits release, label or record it as awaiting release so the team can distinguish integration from delivery.</p><p>After merging, delete the completed remote feature branch when it is no longer needed and update the linked issue and sprint board. If a regression appears on <code dir="ltr">main</code>, notify the team, pause affected merges/releases, and coordinate a revert or a small reviewed fix. Do not rewrite shared history to remove the change.</p><h2>11. Communication and sprint deliverables</h2><p>Use Slack for quick coordination and GitHub Issues, PRs, ADRs, and meeting notes for decisions that need to remain discoverable. Report blockers, unavailable capacity, and review requests early.</p><p>For course video submissions, assign a coordinator and agree on the clip deadline before recording. Each contributor should provide approximately 30 seconds covering what they changed, how they changed it, why it mattered, and what they learned. The coordinator assembles the clips, shares a draft when time permits, and submits the final video. Include every member's contribution and communicate missing clips before the deadline.</p><p>At each retrospective, record what worked, what caused delays or regressions, and a small set of concrete process improvements with owners. Update this wiki as the team agrees on changes and moves from the chart library to the AT Protocol project.</p><h2>12. Pull request checklist</h2><ul><li><input type="checkbox" disabled="">Linked issue and acceptance criteria are addressed.</li><li><input type="checkbox" disabled="">Base repository is our team repository; base branch is <code dir="ltr">main</code>.</li><li><input type="checkbox" disabled="">Branch and commit messages follow team conventions.</li><li><input type="checkbox" disabled="">ADR is linked, or its omission is explained where necessary.</li><li><input type="checkbox" disabled="">Latest <code dir="ltr">main</code> is merged into the branch; conflicts preserve both changes.</li><li><input type="checkbox" disabled="">Local build and full test suite pass on the combined branch.</li><li><input type="checkbox" disabled="">Relevant regression tests, documentation, and comments are included.</li><li><input type="checkbox" disabled="">Required version metadata is consistent with the latest <code dir="ltr">main</code>.</li><li><input type="checkbox" disabled="">Production script references are restored; deployment waits for package availability.</li><li><input type="checkbox" disabled="">Required CI checks pass on the final revision.</li><li><input type="checkbox" disabled="">At least one non-author teammate approves the final changes.</li><li><input type="checkbox" disabled="">Review conversations are resolved.</li><li><input type="checkbox" disabled="">Merge order is coordinated and <code dir="ltr">main</code> has not advanced since validation.</li><li><input type="checkbox" disabled="">Release/deployment follow-up is linked when needed.</li></ul>Bros Writing Code — Software Engineering Process
This document describes how Bros Writing Code plans, develops, reviews, integrates, and releases software for CSE 210. We use a lightweight Scrum process, GitHub Issues for tracking work, and short-lived branches with reviewed pull requests. Our goal is to keep main stable, make work visible, and integrate changes frequently.

The meeting schedule, issue-based work, short-lived branches, ADRs, versioning conventions, CI checks, and mandatory teammate approval reflect the process discussed by the team. The detailed merge coordination and repository protection rules below are proposed additions to make that process consistent. This document specifies the intended workflow; it does not claim every automation or repository setting is already enabled.
1. Meetings and sprint planning
All meeting times are in San Diego local time (Pacific Time).
Meeting	Schedule	Purpose
Quick sync	Monday, Wednesday, Friday at 10:15 a.m.; 20–30 minutes maximum	Share progress, identify blockers, and coordinate reviews and merges.
Working session	Tuesday at 4:00 p.m.; up to one hour	Discuss implementation, resolve blockers, and collaborate.
Sprint review, retrospective, and planning	Thursday at 4:00 p.m.; up to one hour	Review the previous sprint, record lessons, and plan the next sprint.


Our weekly planning cycle starts on Thursday because much of our implementation work happens over the weekend. During planning, we review completed and unfinished work, discuss priorities, write a short retrospective, agree on a sprint goal, and assign a realistic set of backlog issues.

Members share what they completed, what they plan to do next, and where they need help. Anyone unable to attend Thursday or Friday should send the team leads their capacity, progress, blockers, and preferred tasks before Thursday planning. Meeting changes and links should be posted clearly in the team channel.

Record decisions and action items in meeting notes or the relevant issue so absent members can catch up.
2. Backlog and task ownership
GitHub Issues serve as our work tickets. Features, bugs, documentation, testing, and process improvements should have an issue before implementation begins.

Each issue should include:
- A clear description of the problem and intended outcome.
- Acceptance criteria that explain how completion will be checked.
- An owner, relevant labels, and any dependencies.
- Links to related PRs, ADRs, or supporting material.
Use these work states: Backlog → Ready → In Progress → In Review → Done. Mark blocked work explicitly and explain what is needed to unblock it.

Members choose and assign themselves to issues by the deadline agreed during planning. Team leads allocate unclaimed work when necessary. Members may swap tasks after discussing the change with each other and updating the issue assignments. Pairing is encouraged, with one person responsible for coordinating completion.

An issue is ready to start when its scope and acceptance criteria are clear and its dependencies are understood. Split large tasks into smaller increments that can be reviewed and merged within a few days.
3. Repository and branch conventions
Work in the team fork
For the current chart project, PRs must target Bros-Writing-Code/Team-2-Chart-Fork, with main as the base branch. Do not accidentally target Team 2's original repository.

Check git remote -v before pushing. Remote names are local labels: origin is only correct if its URL points to our fork. Before creating a PR, verify the base repository, base branch, and source branch in GitHub. If a PR targets the wrong repository, close it and recreate it against our fork.

For the main course project, apply the same workflow to the team-owned repository designated at project setup.
Short-lived branches
Create each branch from the latest team main and keep it focused on one issue or a small related change. Branches should normally remain open for a few hours to a few days. Integrate several times a week where practical.

Use clear branch names such as:
- feat/42-canvas-scatterplot
- fix/18-zoom-boundary
- test/21-canvas-edge-cases
- docs/26-rendering-adr
- chore/ci-linting
Branch prefixes are our team convention, inspired by Conventional Commits. Use Conventional Commit messages for commits, for example feat(renderer): add canvas scatterplot support or fix(validation): reject malformed chart input. The message should explain the actual change.

Do not push directly to main or force-push shared branches. Keep unrelated formatting and refactoring out of a feature PR unless required for the change.
4. Architecture Decision Records (ADRs)
Before opening a PR, write an ADR using the repository template for a feature or bug fix that introduces new functionality or significantly changes code structure. Small corrections and documentation-only edits do not automatically require an ADR; explain the decision if its applicability is unclear.

An ADR should describe the context, the decision, alternatives considered, tradeoffs, and consequences. It should explain why the chosen approach fits the problem and how it affects the existing design. Link it from the issue and PR, and update it if the implementation changes the decision.

Previously completed changes identified by the team, including zooming/scrolling and CSS improvements, should receive retrospective ADRs where requested. Use the repository's existing ADR location and numbering convention.
5. Preparing a pull request
Complete the following steps in order:
1. Write or update the ADR, if required.
2. Fetch and merge the latest team main into the feature branch. Resolve conflicts and inspect the result to preserve both existing behavior and the new work.
3. Build successfully on the local development machine.
4. Run and pass the full test suite, plus applicable linting and targeted checks. Add tests for new behavior and regression tests for bug fixes.
5. Update version information when required, following the release rules below. If those edits affect executable behavior or package resolution, repeat the relevant build and tests.
6. Restore production script references. If local development changed the main application's index.html to load local JavaScript, restore its reference to the intended published npm package before submitting. Confirm the referenced version is available before deployment.
7. Inspect the final diff for accidental deletions, unrelated files, generated artifacts, and missing documentation.
Open a draft PR early if feedback is useful, but mark it ready for review only after these steps pass.

Every PR should include:
- A linked issue, using Closes #<issue> only when the PR fully resolves it.
- A concise description of what changed and why.
- The ADR link, or a brief explanation that none is required.
- Validation performed and the results.
- Screenshots or a short demo for visible UI changes where useful.
- Dependencies, version changes, and any release or deployment considerations.
6. Code review and approval
At least one approval from a teammate other than the PR author is mandatory before merging. All required CI checks must pass, requested changes must be addressed, and review conversations must be resolved.

A review begins with understanding the reason for the change. Read the linked issue and ADR, then check whether the code follows the documented decision and meets the acceptance criteria. If the explanation is inaccurate or the implementation does not follow it, request changes.

Reviewers should also check:
- Correctness, edge cases, and compatibility with existing behavior.
- Appropriate unit tests and bug regression coverage.
- Clear naming, maintainable structure, and useful docstrings/JSDoc comments.
- Conventional Commit messages and appropriate version updates.
- Correct package references and documentation.
- Interactions with other recently merged or pending changes.
Aim to start reviews within a few hours when teammates are available. Authors should request a reviewer explicitly and flag blockers early. Review speed is a goal; approval and passing checks remain mandatory.

Approval must apply to the final changes being merged. After substantive code changes or conflict resolutions, request another review. A previously approved PR must not be merged on the strength of an outdated approval.
7. Safely merging multiple PRs
A PR that passed checks before another PR merged may need to be updated and checked again. Passing independently does not establish that two changes work together.
Coordinate the merge order
During each sprint, designate a team member to coordinate merges. This person checks dependencies and merge order; they do not replace the required independent reviewer.
- Merge prerequisite changes before PRs that depend on them.
- Coordinate early when PRs edit the same files, shared interfaces, package versions, or configuration.
- Prefer small, independent PRs. Identify dependent PRs explicitly and update them when the prerequisite merges.
- Merge one PR at a time when using the manual workflow below.
Manual merge sequence
1. Confirm the next PR targets the correct repository and main.
2. Fetch the latest team main and merge it into that PR's branch, including any PR that has just merged.
3. Resolve conflicts by understanding both changes. Do not choose an entire “ours” or “theirs” version without checking which behavior must be preserved. Ask the other author to help when necessary.
4. Review the combined diff. Check for overwritten functions, lost tests, removed imports, incorrect configuration, and duplicate or conflicting version bumps. Changes can conflict in behavior even when Git reports no text conflict.
5. Run the local build and full test suite on the combined branch, plus relevant integration or UI checks. Push the updated branch and wait for required CI checks on that exact revision.
6. Obtain or reconfirm teammate approval for the final changes, particularly conflict resolutions.
7. Verify that main has not advanced again. If it has, repeat the update and validation cycle. Otherwise, merge using the repository's agreed method.
8. Check the resulting main CI run, then repeat this sequence for the next PR.
For example, if PR A and PR B both started from the same main, merge A first. Then merge the updated main, including A, into B; resolve conflicts, rerun checks, and review B's final changes before merging it. This ensures B is checked alongside A.
Repository protections to configure
Protect main with required pull requests, at least one non-author approval, required CI checks, resolved review conversations, and a requirement that branches be up to date before merging. Configure stale approval dismissal when supported. Restrict direct pushes, force pushes, and deletion of main, and avoid bypassing these protections.

If a merge queue becomes available and the team enables it, use it to validate PRs against the latest target branch and preceding queued changes. Until then, use the manual sequence above. These settings must be verified in the repository; documenting them does not enable them.
8. Versioning, releases, and deployment
We use [Semantic Versioning](https://semver.org/): MAJOR.MINOR.PATCH.
Change	Version increment
Backward-incompatible public API change	Major
Backward-compatible new functionality	Minor
Backward-compatible bug fix	Patch


Documentation-only or test-only changes generally do not require a package release. New functionality requires the appropriate version increment. Bug fixes intended for publication require a patch release unless part of a larger release.

Version numbers must be based on the latest main. Two PRs must not independently publish different code under the same version. After another version-changing PR merges, update the next PR's version before merging. Keep lockfile package metadata consistent where applicable.

For changes released individually, update package.json and the application's displayed version in the PR. A named release owner coordinates package publication and the website's npm reference. If the team chooses to batch several PRs into one release, state that plan in the linked issues and use one release PR to apply the final version consistently.

Merging to main, publishing an npm package, and deploying the website are separate events. A merged fix is not available on the live website until the intended package is published and the site references and deploys it.

The release owner should:
1. Confirm the release commit is on main and its required checks pass.
2. Confirm the version, release contents, and brief release notes.
3. Publish through the team's authorized release workflow and tag the released commit consistently.
4. Confirm the package version is available before deploying a website that references it.
5. Ensure the displayed website version and npm script reference match the intended release.
6. Smoke-test the deployed site, including the changed functionality, and record the release result.
Do not point the live site to an unpublished package version. If publication and deployment cannot happen together, stage the website reference update until the package is available. The earlier report of a site loading 1.0.12 while fixes were awaiting 1.0.13 illustrates why deployment verification is necessary; those numbers are historical examples, not a statement of the current release.
9. Testing, CI, and engineering improvements
The local build and full test suite are required before review. CI provides repeatable verification for PRs and for main; a failed check must be investigated before merging or releasing.

Tests should cover new functionality and regressions, including relevant input validation, rendering, zoom/pan behavior, and edge cases. Use existing project commands and document them in the contributor instructions so everyone runs the same checks.

The following improvements came from the team's notes on professor feedback and should be tracked as backlog work until implemented and verified:
- Enforce linting in CI.
- Generate documentation from JSDoc comments.
- Add repeatable performance benchmarks and regression checks.
- Evaluate visual or pixel-level regression tests for chart rendering.
- Maintain architectural diagrams alongside meaningful design changes.
- Validate structured input or configuration against a documented schema where appropriate.
- Automate commit or PR-title convention checks where useful.
Do not describe planned checks as active safeguards until their workflows are in place and passing.
10. Definition of Done
An implementation issue is Done when:
- Its acceptance criteria are satisfied.
- Its code, tests, documentation, and ADR where required are complete.
- The branch has incorporated the latest main, with conflicts resolved and combined behavior checked.
- The local build, full test suite, and required CI checks pass.
- At least one teammate other than the author has approved the final changes.
- Review conversations are resolved and the PR is merged into the correct team's main.
- Applicable version changes are consistent and release follow-up is recorded.
A release or deployment issue is Done only after publication/deployment and smoke testing also succeed. If a feature is merged but awaits release, label or record it as awaiting release so the team can distinguish integration from delivery.

After merging, delete the completed remote feature branch when it is no longer needed and update the linked issue and sprint board. If a regression appears on main, notify the team, pause affected merges/releases, and coordinate a revert or a small reviewed fix. Do not rewrite shared history to remove the change.
11. Communication and sprint deliverables
Use Slack for quick coordination and GitHub Issues, PRs, ADRs, and meeting notes for decisions that need to remain discoverable. Report blockers, unavailable capacity, and review requests early.

For course video submissions, assign a coordinator and agree on the clip deadline before recording. Each contributor should provide approximately 30 seconds covering what they changed, how they changed it, why it mattered, and what they learned. The coordinator assembles the clips, shares a draft when time permits, and submits the final video. Include every member's contribution and communicate missing clips before the deadline.

At each retrospective, record what worked, what caused delays or regressions, and a small set of concrete process improvements with owners. Update this wiki as the team agrees on changes and moves from the chart library to the AT Protocol project.
12. Pull request checklist
- [ ] Linked issue and acceptance criteria are addressed.
- [ ] Base repository is our team repository; base branch is main.
- [ ] Branch and commit messages follow team conventions.
- [ ] ADR is linked, or its omission is explained where necessary.
- [ ] Latest main is merged into the branch; conflicts preserve both changes.
- [ ] Local build and full test suite pass on the combined branch.
- [ ] Relevant regression tests, documentation, and comments are included.
- [ ] Required version metadata is consistent with the latest main.
- [ ] Production script references are restored; deployment waits for package availability.
- [ ] Required CI checks pass on the final revision.
- [ ] At least one non-author teammate approves the final changes.
- [ ] Review conversations are resolved.
- [ ] Merge order is coordinated and main has not advanced since validation.
- [ ] Release/deployment follow-up is linked when needed.