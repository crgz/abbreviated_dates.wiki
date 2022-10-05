Welcome to the abbreviated_dates wiki!

## Continuous Deployment Workflows

Continuous Deployment (CD) is a software engineering approach in which software functionalities are delivered frequently and through automated deployments.
It can be viewed as a more complete form of automation than continuous delivery because in continuous delivery software functionalities are actually not deployed inspite of the fact of having the potential of being deployed.

The abbreviated_dates Continuous Deployment relay on GitHub Action. It aims to achieve this goals:

- [ ] [Continuous Testing](https://en.wikipedia.org/wiki/Continuous_testing)
- [ ] continuous integration
- [ ] continuous deployment

## Continuous Testing

Continuous testing is the process of executing automated tests as part of the software delivery pipeline to obtain immediate feedback on the business risks associated with a software release candidate. Continuous testing is a way of reducing waiting time for feedback to developers by introducing development environment-triggered tests as well as more traditional developer/tester-triggered tests. The goal of continuous testing is to provide fast and continuous feedback regarding the level of business risk in the latest build or release candidate. This information can then be used to determine if the software is ready to progress through the delivery pipeline at any given time.

The current approach is as follows:
- Restrict direct commits to the main branch
- Restrict commit push to only Pull Request
- Restrict Pull Request merges based on successful execution of checks 
 
We can't use GitHub Actions to prevent a push; we would need a pre-receive hook to do that. GitHub's cloud version doesn't currently support that, although GitHub Enterprise Server (the on-premises version) does.

We can leverage on a GitHub Action Workflows on push and restrict the main branch. We can use GitHub Actions to automatically test our code when a pull request is opened and require that all checks pass before it can be merged. Since the main branch cannot be pushed to directly, it wouldn't be possible to avoid the CI job.

### Branch protection rule

To restrict the main branch we included a [branch protection rule](https://github.com/crgz/abbreviated_dates/settings/branch_protection_rules/29490942
) to ensure our workflows pass status checks for all pull requests merged into the main branch. The `Do not allow bypassing the above settings` needs to be in place to allow the test from the local environment/

With this settings any attemp to push will be rejected: 

``` bash
 ! [remote rejected] main -> main (protected branch hook declined)
error: failed to push some refs to 'github.com:crgz/abbreviated_dates.git'
```

###  GitHub Action for Checking the code

The GitHub Action for Checking the code has been writen in the file:

.github/workflows/test.yml

The content of the file is as follows:

```yaml
name: test
on:
  push:
    branches:
      - main
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: checkout repo
        uses: actions/checkout@v2
      - name: test
        run: make test
      - name: Staging Tests ✅
        if: ${{ success() }}
        # set the merge commit status check
        # using GitHub REST API
        # see https://docs.github.com/en/rest/reference/repos#create-a-commit-status
        run: |
          curl --request POST \
          --url https://api.github.com/repos/${{ github.repository }}/statuses/${{ github.sha }} \
          --header 'authorization: Bearer ${{ secrets.GITHUB_TOKEN }}' \
          --header 'content-type: application/json' \
          --data '{
            "context": "Staging Tests",
            "state": "success",
            "description": "Staging tests passed",
            "target_url": "https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}"
          }'
```