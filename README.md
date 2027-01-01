# aegent-e2e-fixture

Test data for AEGENT's end-to-end checks on its dev environment. It is public on purpose, so the checks can read it with no credential.

It holds two things the checks rely on:

- `main.tf`: one security group that allows SSH from anywhere, which is the Security Hub finding EC2.13. The runner's fix check asks the agent to fix it and stops at the plan. Nothing here is ever deployed.
- One open pull request that asks for a review. A check asks the agent which pull requests need the person and looks for that pull request's title.

**Do not merge or close the open pull request, and do not add another.** The checks expect exactly one open pull request in this repository.

Owner: the AEGENT team. Tickets: CYSECDELI-1394, CYSECDELI-1934.
