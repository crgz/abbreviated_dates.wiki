Welcome to the abbreviated_dates wiki!

## Continuous deployment

Continuous deployment (CD) is a software engineering approach in which software functionalities are delivered frequently and through automated deployments.
It can be viewed as a more complete form of automation than continuous delivery because in continuous delivery software functionalities are actually not deployed inspite of the fact of having the potential of being deployed.

The abbreviated_dates Continuous Deployment relay on GitHub Action. It aims to achieve this goals:

- [ ] [continuous testing](https://en.wikipedia.org/wiki/Continuous_testing).
- [ ] continuous integration.
- [ ] continuous deployment.

## Push Validation

You can't use GitHub Actions to prevent a push; you would need a pre-receive hook to do that. GitHub's cloud version doesn't currently support that, although GitHub Enterprise Server (the on-premises version) does.

The goal is to run a GitHub Action Workflows on push and restrict the main branch. We can use GitHub Actions to automatically test our code when a pull request is opened and require that all checks pass before it can be merged. Since the main branch cannot be pushed to directly, it wouldn't be possible to avoid the CI job.
