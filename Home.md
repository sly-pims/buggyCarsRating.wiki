**Testing Approach**

Important: some of the steps have not been implemented in this repository as this is an imaginary task

**Overarching strategy**
To minimise time waste and maximise testing efficiency, widely used test scenarios and areas with big risks, excluding 'free range' exploratory testing, should be automated. Determining areas of automation are up to the professional judgment of the team. Testing should be done shallow and wide initially, and then expanded in depth once the first set of issues has been resolved. Preference should be given to unit tests over UI automation.

**Types of testing & tooling**
Functional & usability testing
Both functional and usability aspects are important; working feature comes first, but it must be usable and not confusing for the users. After a single manual run the scenario should be automated.

The tool of choice for automation is Cypress. Tests are located in the same repository (just pretend that Buggy Cars' code is also here), and are run as part of the CI checks (through Github Actions) on every push. Also, (just pretend) main branch is protected and pull requests require all CI checks to pass.

Load, performance, security testing
No load or performance testing to be done at the moment, subject to review. Security testing should start with OWASP Top 10, and then fall into the company-wide regular audit and testing policies.

**Testing levels**
Initial review (shallow and wide)
The goal is to cover most of the ground quickly, without having in depth coverage of scenario variations, all negative cases, edge cases etc. to save time and provide quick feedback to the rest of the development team.

**In-depth testing**
While the issues identified during the first round of testing (initial review) are being resolved (and after that), the scenarios should be expanded to cover specifics and provide depth. This is also a moment to split the tests into multiple spec files so that CI checks can be run in parallel (since Cypress does parallelisation on a per-file/per-spec basis, rather than per-scenario).

**Roles and responsibilities**
QA are responsible for testing, triage, documenting the findings, raising issues, and retesting the changes. Developers are responsible for resolving the issues and identifying impacted areas.

**Testing process**
This process roughly describes the workflow for development and testing processes:

The issue is discussed within the team.
Developers start implementing code, and QA start refactoring existing specs in anticipation of the changes, and writing boilerplate for the new tests.
As the issue is being implemented, the tests are expanded.
In case of another issue (bug) being found, the test is added for such failing scenario, and an issue is submitted, labelled as bug. It should contain reproduction steps, reasonable expected outcome, and the actual outcome. Automated test should be failing.
Once the changes are implemented, QA retest the addressed issues and continue testing the main one.
Once all reasonable scenarios have been covered, and there are no outstanding issues, the PR is merged into main.