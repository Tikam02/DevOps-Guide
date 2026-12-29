# GitHub Actions Concepts

## What is GitHub Actions?
GitHub Actions automates the software development life cycle workflows to build, test and deploy your projects on GitHub. GitHub Actions are made up of actions, individual tasks that you can configure, which you can combine with other tasks to build a workflow. These workflows are automated processes within the repository that can build, test, package and deploy your project on GitHub.

With GitHub Actions, you can build a full end-to-end continuous integration (CI) and continuous deployment (CD) pipeline directly within the repository on GitHub.


## Workflows
A workflow is a configurable automated process that consists of one or more jobs. In order to execute a workflow, the project must contain the corresponding YAML file that defines the workflow configuration. With these workflows, you can trigger a job whenever a code has been pushed to a certain branch or pull requests. Once the workflow is running, you can configure the workflow to perform any specific commands and save the artifacts, such as reports or generated files, whenever the job is complete. GitHub Actions will provide real-time logs as well as a status check to alert whether the workflow has passed or failed.


## Runners
A runner is the machine that executes a job. Every job names its runner with the `runs-on` key, so the jobs of one workflow can run on different machines. There are three kinds:

- **GitHub-hosted runners**: virtual machines managed by GitHub, chosen with labels such as `ubuntu-latest`, `windows-latest` or `macos-latest`. Each job gets a new machine. There is nothing to maintain.
- **Self-hosted runners**: your own machine with GitHub's runner application installed. Useful for special hardware or access to a private network, but you update and secure it yourself. Avoid them on public repositories, because a pull request from a fork could run its code on your machine.
- **Managed third-party runners**: machines run by another company for GitHub Actions, for example [Blacksmith](https://www.blacksmith.sh/), [Depot](https://depot.dev/) or [Zipline](https://zipline.fast/). The workflow stays the same and only the `runs-on` label changes. They are mostly used for faster machines or a lower price.

```yaml
jobs:
  lint:
    # GitHub-hosted
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v4
    - run: ./lint.sh

  integration-test:
    # Self-hosted: a runner that has all of these labels
    runs-on: [self-hosted, linux, x64]
    steps:
    - uses: actions/checkout@v4
    - run: ./integration_test.sh

  build:
    # Third-party: the label comes from the provider
    runs-on: zipline-8vcpu
    steps:
    - uses: actions/checkout@v4
    - run: ./build.sh
```


## Example
```yaml
# Name of workflow
name: PR workflow for shell scripts

# Trigger workflow on pull requests only
on: pull_request

# Configure the jobs that the workflow must complete
jobs:
  execute-script:
    runs-on: ubuntu-latest
    steps:
    - name: Execute shell script
      run: ./test_script.sh
```


## GitHub Action Features
- Build, test and publish project on Linux, macOS, Windows, ARM or containers
- Save time with matrix builds
- Support for various languages in Node.js, Python, Java, Ruby, PHP, Go, RUST, .NET, and more
- Observe real-time logs for all the workflows
- Built-in secret management
- Multi-container testing