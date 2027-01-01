# How the checks read this repository

AEGENT's e2e checks on dev read this repository with no credential:

- They list its open pull requests and look for this one by its title.
- They ask the agent to fix the EC2.13 finding in `main.tf` and stop at the plan. Nothing is pushed and nothing is deployed.

Please leave this pull request open. The checks expect exactly one.
