The document defines the software engineering process of the Bros Writing Code.

## Meetings

We'll have triweekly syncs on Mondays, Wednesdays, and Fridays at 10:15am. These should ideally last 20-30 minutes max. We'll also meet for up to an hour on Tuesdays and Thursdays at 4:00pm. We'll do sprint planning on Thursdays, since we seem to do most of the work for this class on the weekends. Sprint planning involves brainstorming and general discussion, reviewing the last sprint, writing a retrospective, and assigning tasks from the backlog to team members. If members are not present at the Thursday or Friday meetings, it would be helpful if they informed the team leads of their capacity and work preferences for the next sprint before the Thursday meeting so we can make a good decision on work allocation.

## Branches

Try to name branches in a way similar to [[conventional commits](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/). Something like "feat/3d-bar-chart" or "fix/mobile-view-button-overlap." Clear, concise, and precise is the ideal here. 

**Branches should only be open for a few hours to days at most,** because they should always be incremental. They should open from an issue, receive a few commits, become a PR, pass the checks, get reviewed, and merged. Ideally this is happening several times a week.

Continuous integration advocates typically call for multiple merges with main every day or even once per hour on average. Since this is a school project that we're all contributing to part-time, that's a bit of an unrealistic expectation. However, **we should still strive to merge with main as frequently as possible** to keep everyone up to date on the latest contributions. This is one of the primary ways that we communicate.

## Pull Requests

Before every pull requests, contributors MUST complete the following tasks in order:

1. Write an ADR following the template if the change is a feature or a bug fix that required added new functionality or made a significant change in the code structure.
2. Pull and merge the latest changes from the main branch
3. Perform a successful build on their local development machine
4. Run and pass the full test suite
5. If new features are being added, increment the version number in the package.json file according to [[Semantic Versioning](https://semver.org/)](https://semver.org/). Increment the index.html of the main application website to the same version number.

Once a pull request is made, the Actions CI workflows will run. All checks must pass here to proceed. A review from one other teammate is required before merging. **Our goal should be never to leave a branch in review for more than a few hours at most.** 

**A good code review starts with a good understanding of the theory of the change.** That's what the ADR documents seek to encapsulate. The review should pay special attention to this document. If any part of this document seems untrue, make a note of that and request changes to the PR. If the changes that have been made to the codebase do not follow from the theory described in the ADR, make a note of that and request changes to the PR.

Other things to check for on any PR:

- Did they increment the version number if necessary?
- Did they use [[Conventional Commit Messages?](https://www.conventionalcommits.org/en/v1.0.0/)](https://www.conventionalcommits.org/en/v1.0.0/)
- Did they write proper docstring comments?
- Did they write unit tests to validate the functionality of their code?

If any of these things are missing, make a note of that and request changes to the PR. We want to keep main stable and production ready, ideally.