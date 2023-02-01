## Definition
The Definition of Done (DoD) is **a set of criteria**, **determined by a project**, **which needs to be satisfied to consider a task/user story as completed** ("done"). In GitHub-based projects, this often boils down to the combination of different conditions that must be true for a pull request to be merged.

## Why?
In an ideal world, the usefulness, correctness and quality of pull requests would be automatically verified. In practice this does not or cannot happen and we need to manually ensure whether a pull request is in a merge-able state.

## Definition Of Done
  - Meaningful title and valuable description in pull request
  - Automated tests have been written when possible
  - Code is covered according to SonarQube
  - Code changed tested manually if not covered by automated tests
  - Pull request linked to one  Jira or one github issues/stories
  - Acceptance criteria of the linked stories satisfied
  - Code change comprehended by those who approved it