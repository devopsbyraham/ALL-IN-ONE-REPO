# Git & GitHub – Senior DevOps Engineer Interview Handbook

**Level:** Beginner → Intermediate → Advanced → Senior DevOps Engineer  
**Target experience:** 5–10 years  
**Focus:** Interview preparation, real-world DevOps workflows, CI/CD, security, and troubleshooting.

> **How to use this handbook:** For each topic, learn the one-line explanation, run the example, and be ready to connect it to a production scenario.

---

## Table of Contents

1. [Git Fundamentals](#1-git-fundamentals)
2. [Essential Git Commands](#2-essential-git-commands)
3. [Branching Strategies](#3-branching-strategies)
4. [Merging and Integration](#4-merging-and-integration)
5. [Reset, Revert, and Recovery](#5-reset-revert-and-recovery)
6. [Advanced Git Concepts](#6-advanced-git-concepts)
7. [Git Internals](#7-git-internals)
8. [GitHub Fundamentals](#8-github-fundamentals)
9. [Pull Requests and Code Reviews](#9-pull-requests-and-code-reviews)
10. [GitHub Actions and CI/CD](#10-github-actions-and-cicd)
11. [Advanced GitHub Actions](#11-advanced-github-actions)
12. [GitHub Security and Governance](#12-github-security-and-governance)
13. [GitHub Administration](#13-github-administration)
14. [DevOps Tool Integrations](#14-devops-tool-integrations)
15. [Troubleshooting Scenarios](#15-troubleshooting-scenarios)
16. [Must-Know Commands](#16-must-know-commands)
17. [Sample GitHub Actions Pipeline](#17-sample-github-actions-pipeline)
18. [Senior-Level Interview Questions](#18-senior-level-interview-questions)
19. [Hands-On Projects](#19-hands-on-projects)
20. [Revision Checklist](#20-revision-checklist)

---

## 1. Git Fundamentals

| Topic | Interview-ready answer | Example |
|---|---|---|
| Git | A distributed version control system that tracks source-code changes. | `git init` |
| Version control | A system that records file changes so teams can collaborate and recover earlier versions. | Track application releases. |
| Repository | A directory whose files and history are tracked by Git. | `git init myapp` |
| Working directory | The local files you view and edit. | Edit `app.py`. |
| Staging area / index | The intermediate snapshot where changes are prepared for the next commit. | `git add app.py` |
| Commit | A saved snapshot of staged repository content with metadata and a message. | `git commit -m "Add login"` |
| HEAD | The reference to the currently checked-out commit, usually through a branch. | `git log -1` |
| Branch | A movable reference that represents an independent line of development. | `git switch -c feature/login` |
| Remote | A named reference to another repository, often hosted on GitHub. | `git remote -v` |
| `origin` | The conventional default name for the primary remote repository. | `git remote add origin URL` |
| Clone | Downloads a repository and its history to a local machine. | `git clone URL` |
| Fetch | Downloads remote refs and objects without integrating them into the current branch. | `git fetch origin` |
| Pull | Fetches remote changes and integrates them into the current branch. | `git pull origin main` |
| Push | Sends local commits to a remote repository. | `git push origin main` |
| Status | Shows the current branch and working-tree / staging state. | `git status` |
| Log | Displays commit history. | `git log --oneline` |

## 2. Essential Git Commands

| Task | What it does | Example |
|---|---|---|
| Initialize | Creates a local repository. | `git init` |
| Clone | Copies a remote repository locally. | `git clone <url>` |
| Stage all changes | Adds changes to the index. | `git add .` |
| Commit | Saves staged changes. | `git commit -m "Add API"` |
| Push | Publishes commits to a remote branch. | `git push origin feature/api` |
| Fetch | Downloads remote updates without merging. | `git fetch origin` |
| Pull | Fetches and integrates remote updates. | `git pull --rebase origin main` |
| List branches | Shows local branches. | `git branch` |
| Switch branch | Changes the current branch. | `git switch main` |
| Create and switch | Creates a branch and checks it out. | `git switch -c feature/api` |
| Delete merged branch | Deletes a local branch that has been merged. | `git branch -d feature/api` |
| Rename branch | Renames the current branch. | `git branch -m feature/new-name` |
| View unstaged diff | Shows working-tree changes not yet staged. | `git diff` |
| View staged diff | Shows changes staged for the next commit. | `git diff --staged` |
| Inspect commit | Shows details of a commit. | `git show HEAD` |
| Unstage file | Removes a file from the index but keeps working-tree changes. | `git restore --staged app.py` |
| Discard file edits | Restores a tracked file from the index. **This discards unstaged edits.** | `git restore app.py` |
| Remove tracked file | Deletes a file and stages the deletion. | `git rm app.py` |
| List remotes | Shows configured remote names and URLs. | `git remote -v` |
| Add remote | Adds a remote repository reference. | `git remote add origin <url>` |

## 3. Branching Strategies

| Strategy / branch | Interview-ready answer | Example |
|---|---|---|
| Feature branching | Develop each feature in an isolated branch before integration. | `feature/payment` |
| Git Flow | A structured model using feature, develop, release, hotfix, and main branches. | `feature → develop → release` |
| GitHub Flow | A lightweight workflow based on short-lived branches and pull requests. | `feature → PR → main` |
| Trunk-based development | Integrate small changes frequently into a shared trunk, keeping branches short-lived. | Short-lived feature branch. |
| Main branch | The primary integration branch, commonly protected by review and CI checks. | `main` |
| Develop branch | The integration branch for upcoming work in Git Flow. | `develop` |
| Feature branch | Holds work for a specific feature or change. | `feature/user-login` |
| Release branch | Stabilizes a release before production. | `release/2.0` |
| Hotfix branch | Carries an urgent production correction. | `hotfix/payment-timeout` |
| Branch protection | Enforces rules such as PR reviews and required checks on important branches. | Require two approvals. |

**Senior-level answer:** For teams practicing continuous integration, trunk-based development or GitHub Flow can reduce long-lived branch divergence and integration risk. The right strategy depends on release cadence, team structure, and compliance needs.

## 4. Merging and Integration

| Topic | Interview-ready answer | Example |
|---|---|---|
| Merge | Integrates changes from one branch into another. | `git merge feature/api` |
| Fast-forward merge | Advances the target branch pointer when it has no divergent commits. | `git merge feature/api` |
| Three-way merge | Combines divergent histories using their common ancestor. | Merge two changed branches. |
| Merge conflict | Happens when Git cannot automatically reconcile competing changes. | Two developers edit the same lines. |
| Resolve conflict | Edit the conflicted file, remove conflict markers, test, and stage the resolution. | `git add app.py` |
| Rebase | Replays commits onto a new base, creating a more linear history. | `git rebase main` |
| Interactive rebase | Lets you reorder, edit, squash, or drop commits. | `git rebase -i HEAD~3` |
| Squash merge | Combines a PR's commits into one commit on the target branch. | GitHub: Squash and merge. |
| Cherry-pick | Applies a selected commit onto the current branch. | `git cherry-pick <sha>` |
| Abort merge | Stops an in-progress merge. | `git merge --abort` |
| Abort rebase | Stops an in-progress rebase and restores the pre-rebase state. | `git rebase --abort` |

**Example scenario:** A feature branch is behind `main`. Fetch the latest changes, rebase the feature branch onto `origin/main`, resolve conflicts, run tests, and then update the remote feature branch. Rewriting a branch that others use requires coordination.

## 5. Reset, Revert, and Recovery

| Topic | Interview-ready answer | Example |
|---|---|---|
| Reset | Moves the current branch reference and can change the index and working tree. | `git reset HEAD~1` |
| Soft reset | Moves HEAD but leaves changes staged. | `git reset --soft HEAD~1` |
| Mixed reset | Moves HEAD and unstages changes while keeping working files. | `git reset --mixed HEAD~1` |
| Hard reset | Moves HEAD and discards staged and working-tree changes. **Use with care.** | `git reset --hard HEAD~1` |
| Revert | Creates a new commit that reverses the changes from an earlier commit. | `git revert <sha>` |
| Reflog | Records recent local updates to HEAD and branch references. | `git reflog` |
| Recover a commit | Find its SHA in reflog and create a branch or reset to it. | `git branch recovery <sha>` |
| Amend | Replaces the latest commit with a new commit containing updated content or message. | `git commit --amend` |
| Revert a merge | Reverses a merge commit while specifying the mainline parent. | `git revert -m 1 <merge-sha>` |

**Reset vs. revert:** Reset moves a branch reference and may rewrite local history; revert adds a new commit that undoes earlier changes. Prefer revert for changes already shared on protected branches.

## 6. Advanced Git Concepts

| Topic | Interview-ready answer | Example |
|---|---|---|
| Stash | Temporarily saves uncommitted changes. | `git stash push -m "wip"` |
| Stash pop | Applies the latest stash and removes it if application succeeds. | `git stash pop` |
| Stash apply | Applies a stash but keeps the stash entry. | `git stash apply` |
| Stash list | Lists saved stashes. | `git stash list` |
| Tags | Names a specific commit, often to mark a release. | `git tag v1.0.0` |
| Annotated tag | Creates a tag object containing tagger metadata and a message. | `git tag -a v1.0.0 -m "Release"` |
| Git hooks | Runs custom scripts at supported Git lifecycle events. | `pre-commit` |
| Pre-commit hook | Runs checks before a commit is created. | Run `terraform fmt -check`. |
| Git submodule | References another repository at a specific commit inside a parent repository. | `git submodule add <url>` |
| Git LFS | Stores large-file content outside ordinary Git objects and tracks pointer files in Git. | `git lfs track "*.psd"` |
| Git blame | Shows the last commit and author associated with each line. | `git blame app.py` |
| Git bisect | Uses binary search across commits to find the change that introduced a bug. | `git bisect start` |
| Git archive | Exports repository files from a specified tree or commit. | `git archive --format=zip HEAD` |
| Git garbage collection | Optimizes repository storage and prunes eligible unreachable objects. | `git gc` |
| Git clean | Removes untracked files; preview first because deletion can be destructive. | `git clean -nd` |
| Shallow clone | Downloads limited history to reduce transfer and checkout time. | `git clone --depth 1 <url>` |
| Sparse checkout | Checks out only selected paths from a repository. | `git sparse-checkout set services/api` |
| Detached HEAD | HEAD points directly to a commit rather than a branch. | `git switch --detach <sha>` |
| Git fsck | Checks repository object connectivity and validity. | `git fsck --full` |

## 7. Git Internals

| Topic | Interview-ready answer | Example |
|---|---|---|
| Blob | Stores file content without its filename. | `git cat-file -p <blob-sha>` |
| Tree | Stores directory entries and references to blobs or other trees. | `git ls-tree HEAD` |
| Commit object | Stores a tree reference, parent commit(s), author/committer metadata, and message. | `git cat-file -p HEAD` |
| Tag object | Stores annotated-tag metadata and the referenced object. | `git cat-file -p v1.0.0` |
| `.git` directory | Holds repository metadata, objects, refs, and configuration. | `ls -la .git` |
| Object database | Stores Git objects in a content-addressed format. | `.git/objects` |
| Index | Represents the proposed next commit snapshot. | `.git/index` |
| Packfiles | Compress and store many Git objects efficiently. | `.git/objects/pack` |
| Object hash | Identifies objects based on their content and type; modern repositories may use SHA-1 or SHA-256. | `git rev-parse HEAD` |
| Commit graph | Represents commits connected through parent references. | `git log --graph --oneline` |

## 8. GitHub Fundamentals

| Topic | Interview-ready answer | Example |
|---|---|---|
| GitHub | A platform for hosting Git repositories and collaborating on software. | Host an application repo. |
| Git vs GitHub | Git is the version-control tool; GitHub hosts repositories and adds collaboration features. | Git locally, GitHub remotely. |
| Repository | A hosted project containing code, history, and collaboration features. | Create `platform-service`. |
| Public repository | A repository visible to the public. | Open-source project. |
| Private repository | A repository whose access is restricted to authorized users. | Company application code. |
| Fork | Creates your own GitHub copy of another repository. | Fork an upstream project. |
| Pull request | Proposes changes for discussion, review, checks, and merging. | Feature branch → PR → main. |
| Issue | Tracks bugs, tasks, enhancements, and discussions. | Create a deployment bug. |
| Discussion | Provides a space for questions and community conversations. | Discuss architecture. |
| Release | Publishes a version with notes and optional assets. | `v1.0.0` |
| GitHub Pages | Hosts static websites from a repository. | Publish documentation. |
| Wiki | Provides repository-associated documentation pages. | Installation guide. |
| GitHub Packages | Hosts packages and container images. | Publish a package. |
| Gist | Shares small code snippets or notes. | Share a Bash script. |
| CODEOWNERS | Assigns code ownership and helps request reviews for matching paths. | `infra/ @platform-team` |

## 9. Pull Requests and Code Reviews

| Topic | Interview-ready answer | Example |
|---|---|---|
| PR creation | Proposes a source branch's changes for integration into a target branch. | Feature → main. |
| PR review | Lets reviewers assess correctness, maintainability, and security. | Review Terraform changes. |
| Required reviews | Enforces approval requirements before merging. | Require two approvals. |
| Review comments | Adds feedback to specific lines or the overall PR. | Request input validation. |
| Request changes | Signals that the author should address feedback before approval. | Fix failing tests. |
| PR checks | Runs automated validation against proposed changes. | Unit tests and linting. |
| Draft PR | Opens a PR that is not yet ready for final review. | Share work in progress. |
| Merge | Integrates an approved PR into its target branch. | Merge feature into main. |
| Auto-merge | Merges automatically once configured requirements are satisfied. | Merge after checks pass. |
| Merge queue | Queues PRs and validates their integration against the latest target branch state. | Enable queue for main. |

## 10. GitHub Actions and CI/CD

| Topic | Interview-ready answer | Example |
|---|---|---|
| GitHub Actions | GitHub's automation platform for CI/CD and repository workflows. | Automate Docker deployment. |
| Workflow | A YAML-defined automation process triggered by events or manual execution. | `.github/workflows/ci.yml` |
| Workflow file | Defines triggers, permissions, jobs, and steps. | `deploy.yml` |
| Event | An activity that starts a workflow. | `push`, `pull_request`. |
| Job | A set of steps executed on a runner. | `build` |
| Step | An individual action or shell command within a job. | `run: npm test` |
| Runner | The machine that executes a workflow job. | `ubuntu-latest` |
| GitHub-hosted runner | A runner provisioned and managed by GitHub. | `runs-on: ubuntu-latest` |
| Self-hosted runner | A machine managed by your organization to execute jobs. | Private Linux runner. |
| Action | A reusable unit of automation used in a workflow step. | `actions/checkout` |
| Marketplace | A directory of reusable GitHub Actions. | Docker build action. |
| Workflow dispatch | Manually starts a workflow, optionally with inputs. | `workflow_dispatch` |
| Schedule | Triggers a workflow using a cron expression. | Nightly security scan. |
| Matrix strategy | Runs a job across multiple configuration combinations. | Test Node 20 and 22. |
| Job dependency | Defines which jobs must complete before another job starts. | `needs: build` |
| Environment variable | Supplies non-sensitive configuration to workflow steps. | `AWS_REGION` |
| Secret | Stores sensitive values for use by workflows. | Deployment token. |
| Environment | Defines a deployment target and can apply secrets and protection rules. | `production` |
| Artifact | Stores workflow output for later download or use by another job. | Test report. |
| Cache | Reuses dependencies or build data to speed up later runs. | Cache npm packages. |
| Reusable workflow | Lets one workflow call another workflow. | `workflow_call` |
| Composite action | Packages multiple steps as one reusable action. | Shared setup action. |
| Concurrency | Controls overlapping workflow or job runs. | Cancel superseded deployments. |
| Permissions | Defines the access granted to the workflow token. | `contents: read` |
| `GITHUB_TOKEN` | An automatically generated token for supported GitHub API and repository operations. | Read repository contents. |
| OIDC | Allows a workflow to obtain short-lived cloud credentials through identity federation. | GitHub Actions → AWS IAM role. |

## 11. Advanced GitHub Actions

| Topic | Interview-ready answer | Example |
|---|---|---|
| Build pipeline | Automates compilation and packaging. | `npm run build` |
| Test pipeline | Runs automated tests to validate changes. | `npm test` |
| Deployment pipeline | Automates release to a target environment. | Deploy to EKS. |
| Multi-stage pipeline | Separates delivery into dependent stages. | Build → Test → Deploy. |
| Workflow call | Invokes a reusable workflow from another workflow. | `uses: org/repo/.github/workflows/ci.yml@v1` |
| Workflow inputs | Passes configurable parameters to a workflow. | `environment: staging` |
| Dynamic matrix | Builds matrix combinations from generated job outputs. | Test multiple services. |
| Conditional execution | Runs jobs or steps only when an expression is true. | `if: github.ref == 'refs/heads/main'` |
| Continue on error | Allows a step or job to continue despite a failure, where configured. | `continue-on-error: true` |
| Timeout | Sets a maximum execution duration for a job or step. | `timeout-minutes: 20` |
| Job outputs | Passes values from one job to dependent jobs. | Pass image tag to deploy job. |
| Artifacts between jobs | Shares files between jobs using upload and download artifact actions. | Share build output. |
| Docker build | Builds a container image in a workflow. | `docker build -t app:1.0 .` |
| Docker push | Publishes an image to a registry. | Push to Amazon ECR. |
| Helm deployment | Deploys or upgrades Kubernetes releases using Helm. | `helm upgrade --install` |
| Terraform pipeline | Automates formatting, validation, planning, and controlled apply. | `terraform plan` |
| Security scanning | Adds code, dependency, and image security checks to CI. | CodeQL and Trivy. |
| Approval gate | Requires authorized approval before a protected deployment proceeds. | Production environment approval. |
| Rollback | Restores a known-good application version after a failed release. | Redeploy previous image tag. |
| Pipeline optimization | Improves speed and reliability through caching, parallelism, and smaller jobs. | Dependency caching. |

## 12. GitHub Security and Governance

| Topic | Interview-ready answer | Example |
|---|---|---|
| Branch protection | Protects important branches with review and status-check requirements. | Protect `main`. |
| Repository rulesets | Applies centrally managed rules to branches and tags. | Prevent direct pushes. |
| CODEOWNERS | Identifies owners for specified paths and helps route reviews. | `infra/ @platform-team` |
| Dependabot | Detects vulnerable or outdated dependencies and can propose updates. | Update vulnerable npm package. |
| Secret scanning | Detects supported secret patterns exposed in repositories. | Find leaked API tokens. |
| Push protection | Blocks supported detected secrets from being pushed. | Prevent credential commit. |
| CodeQL | Performs semantic code analysis to identify security vulnerabilities. | Scan Java code. |
| SAST | Analyzes source code without executing the application. | Static code analysis. |
| DAST | Tests a running application for security weaknesses. | OWASP ZAP scan. |
| SCA | Checks third-party components for known vulnerabilities and license concerns. | Dependency scanning. |
| Least privilege | Grants only the permissions needed for a task. | `contents: read` |
| Fine-grained PAT | Provides scoped personal access tokens with granular permissions. | Read-only repository access. |
| SSH authentication | Uses SSH keys to authenticate Git operations. | `git@github.com:org/repo.git` |
| Environment protection | Adds deployment restrictions and approval requirements. | Production approval. |
| Audit log | Records organization and enterprise activity for governance and investigation. | Investigate permission changes. |

## 13. GitHub Administration

| Topic | Interview-ready answer | Example |
|---|---|---|
| Organization | A shared workspace for managing repositories, teams, and members. | Create a DevOps organization. |
| Team | A group of organization members that can be granted repository access. | Platform Engineering. |
| Collaborator | A user granted access to a repository. | Add a developer. |
| Repository roles | Define what users can do in a repository. | Read, Triage, Write, Maintain, Admin. |
| Enterprise account | Provides centralized governance across organizations. | Enterprise policies. |
| Enterprise Server | A self-hosted GitHub platform operated within an organization's infrastructure. | On-premises GitHub. |
| Enterprise Cloud | GitHub's cloud enterprise offering with centralized enterprise features. | Manage multiple organizations. |
| Webhook | Sends event payloads to an external endpoint. | Trigger Jenkins build. |
| GitHub App | An integration identity with granular permissions and installation-based access. | Automated PR bot. |
| GitHub API | Allows programmatic interaction with GitHub resources. | Create a repository through REST API. |
| IP allow list | Restricts access to configured network addresses where supported by the plan and feature. | Allow corporate egress IPs. |

## 14. DevOps Tool Integrations

| Integration | Interview-ready answer | Example |
|---|---|---|
| Git + Jenkins | Jenkins retrieves repository code to run CI/CD pipelines. | Jenkins Git SCM. |
| Git + Terraform | Infrastructure code is version-controlled and reviewed before changes are applied. | Store `.tf` files in GitHub. |
| Git + Docker | Dockerfiles and application code are version-controlled and used to build images. | Build from a commit. |
| Git + Kubernetes | Kubernetes manifests are version-controlled for repeatable deployments. | Store `deployment.yaml`. |
| Git + Helm | Helm charts are version-controlled to manage application releases. | Store chart templates. |
| GitOps | Git stores the declared desired state that automation reconciles with the environment. | Argo CD. |
| Git + Argo CD | Argo CD continuously reconciles Kubernetes resources against Git configuration. | Auto-sync manifests. |
| Git + Flux | Flux reconciles Kubernetes resources with declared sources such as Git repositories. | Deploy from Git. |
| Git + Ansible | Ansible playbooks are version-controlled for repeatable configuration management. | Store `site.yml`. |
| Git + AWS | GitHub Actions can deploy to AWS using federated identity and scoped IAM permissions. | OIDC + Terraform + EKS. |
| Git + DevSecOps | Security checks run during pull requests and CI/CD. | CodeQL + Trivy. |
| Git + SonarQube | Code is analyzed for maintainability, bugs, and security issues. | Quality gate in CI. |

## 15. Troubleshooting Scenarios

| Scenario | Short answer / solution |
|---|---|
| Committed the wrong files locally | Use `git reset --soft HEAD~1` to undo the commit while keeping changes staged; unstage unwanted files before recommitting. |
| Pushed incorrect code | Create a corrective commit with `git revert <sha>` and push it. |
| Push rejected because remote has new commits | Fetch, integrate remote changes using merge or rebase, resolve conflicts, then push. |
| Merge conflict | Inspect conflict markers, resolve the file, run tests, stage it, and finish the merge. |
| Deleted a branch accidentally | Check `git reflog`, locate the branch tip SHA, and recreate the branch. |
| Lost uncommitted changes | Check editor local history, filesystem backups, and stashes; Git cannot normally recover changes never recorded as Git objects. |
| Undo latest commit but keep changes | Use `git reset --soft HEAD~1` for a local, unpublished commit. |
| Remove a sensitive file from tracking | Use `git rm --cached <file>` and add it to `.gitignore`; rotate the exposed credential and assess history cleanup. |
| Committed a secret | Revoke or rotate it immediately; then remove it from current code and, where necessary, repository history. |
| Git authentication failed | Verify remote URL, SSH key or token, token scope, credential helper, and repository access. |
| Actions workflow did not trigger | Check workflow file location, event, branch/path filters, permissions, and repository settings. |
| Actions job is queued | Check runner availability, concurrency, job dependencies, and hosted-runner limits. |
| Actions cannot access AWS | Verify OIDC provider, IAM trust conditions, role permissions, audience, and repository/ref claims. |
| Workflow cannot read a secret | Check secret scope, environment selection, fork context, and whether the workflow is authorized to use it. |
| Docker image push failed | Verify registry login, repository existence, image tag, and push permissions. |
| Pipeline is slow | Use dependency caching, parallel jobs, smaller build contexts, and suitable runners. |
| Deploy only from main | Add branch filters and enforce protected deployment environments. |
| Prevent direct production changes | Protect production branches with required PR reviews and status checks. |
| Find the commit that introduced a bug | Use `git bisect` with a repeatable good/bad test. |
| Roll back failed production deployment | Redeploy a known-good immutable artifact or image and verify application health. |

## 16. Must-Know Commands

### Daily Git commands

```bash
git init
git clone <repository-url>
git status
git add .
git commit -m "commit message"
git push origin main
git pull origin main
git fetch origin
git branch
git switch -c feature/my-change
git merge feature/my-change
git log --oneline --graph
git diff
git stash push -m "work in progress"
git stash pop
git tag v1.0.0
```

### Advanced Git commands

```bash
git rebase origin/main
git rebase -i HEAD~3
git cherry-pick <commit-id>
git reset --soft HEAD~1
git reset --mixed HEAD~1
git reset --hard HEAD~1
git revert <commit-id>
git reflog
git bisect start
git blame app.py
git clean -nd
git fsck --full
```

### GitHub CLI commands

```bash
# Authenticate
gh auth login

# Clone a repository
gh repo clone OWNER/REPO

# Create a private repository
gh repo create my-project --private

# List pull requests
gh pr list

# Create a pull request
gh pr create

# View a pull request
gh pr view

# List workflow runs
gh run list

# View workflow logs
gh run view RUN_ID --log

# Trigger a workflow
gh workflow run deploy.yml

# List repositories
gh repo list
```

## 17. Sample GitHub Actions Pipeline

**Scenario:** Build a Docker image and push it to Amazon ECR using GitHub Actions and AWS OIDC.

Create `.github/workflows/ecr-build.yml`:

```yaml
name: Build and Push to ECR

on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main

permissions:
  contents: read
  id-token: write

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout code
        uses: actions/checkout@v4

      - name: Configure AWS credentials
        if: github.event_name == 'push'
        uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-south-1

      - name: Login to Amazon ECR
        if: github.event_name == 'push'
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build Docker image
        run: |
          docker build -t myapp:${{ github.sha }} .

      - name: Push Docker image
        if: github.event_name == 'push'
        env:
          REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          REPOSITORY: myapp
        run: |
          docker tag myapp:${{ github.sha }} \
            "$REGISTRY/$REPOSITORY:${{ github.sha }}"

          docker push \
            "$REGISTRY/$REPOSITORY:${{ github.sha }}"
```

**Interview explanation:** The workflow checks out code, builds a Docker image, and on pushes to `main`, obtains AWS credentials through OIDC, logs into ECR, and pushes an image tagged with the commit SHA.

**Production considerations:**

- Configure the AWS IAM OIDC provider and a trust policy restricted to the intended repository and branch or environment.
- Create the ECR repository and grant only the required ECR permissions.
- Use protected branches and production environments.
- Add image vulnerability scanning and test gates.
- Pin third-party actions to verified full commit SHAs for stronger supply-chain integrity.
- Separate build and deployment permissions where practical.
- Do not expose deployment credentials to untrusted pull-request code.

## 18. Senior-Level Interview Questions

1. Explain Git architecture and its internal object model.
2. What happens internally when you execute `git commit`?
3. Explain `git fetch` versus `git pull`.
4. Explain merge versus rebase with a real-world example.
5. What is the difference between reset, revert, and restore?
6. How do you recover a deleted branch?
7. How do you resolve complex merge conflicts?
8. What is the difference between squash merge and fast-forward merge?
9. How do you manage hotfixes in production?
10. How do you prevent developers from pushing directly to `main`?
11. Explain GitHub Flow versus Git Flow.
12. How do you implement branch protection and rulesets?
13. Explain GitHub Actions architecture.
14. What is the difference between GitHub-hosted and self-hosted runners?
15. How do you securely connect GitHub Actions to AWS?
16. Explain GitHub Actions secrets versus variables.
17. What is the difference between reusable workflows and composite actions?
18. How do you implement multi-environment deployments?
19. How do you optimize a slow GitHub Actions pipeline?
20. How do you prevent secrets from being committed?
21. How do you integrate SonarQube, Trivy, and CodeQL into CI?
22. How do you implement GitOps using Argo CD?
23. How do you manage Terraform code and state through Git-based workflows?
24. How do you handle failed production deployments?
25. How would you design enterprise GitHub governance, security, and CI/CD?

## 19. Hands-On Projects

| Project | What to implement |
|---|---|
| 1. Git branching workflow | Feature branches, merge, rebase, PRs, and conflict resolution. |
| 2. GitHub PR automation | Branch protection, CODEOWNERS, approvals, and automated checks. |
| 3. Docker CI pipeline | Build, test, tag, and push Docker images. |
| 4. Terraform CI/CD | Format, validate, plan, approval, and apply infrastructure. |
| 5. Kubernetes deployment | Build images and deploy an application to EKS. |
| 6. DevSecOps pipeline | Integrate SonarQube, Trivy, CodeQL, and dependency scanning. |
| 7. AWS OIDC integration | Deploy to AWS without long-lived AWS access keys. |
| 8. GitOps implementation | Configure Argo CD to deploy Kubernetes resources from Git. |
| 9. Multi-environment deployment | Implement Dev, QA, Staging, and Production workflows. |
| 10. Production rollback | Use immutable image tags and implement a tested rollback process. |

## 20. Revision Checklist

### Git fundamentals
- [ ] Git architecture and internal objects
- [ ] Repository, commit, staging, and working directory
- [ ] Git commands and remote operations
- [ ] Branching strategies
- [ ] Merge, rebase, and cherry-pick
- [ ] Reset, revert, restore, and reflog
- [ ] Stash, tags, and hooks
- [ ] Git troubleshooting

### GitHub
- [ ] Repositories and forks
- [ ] Pull requests and code reviews
- [ ] Branch protection and rulesets
- [ ] CODEOWNERS and repository permissions
- [ ] Organizations and teams
- [ ] GitHub API and CLI
- [ ] Webhooks and GitHub Apps
- [ ] Releases and Packages

### GitHub Actions
- [ ] Workflows, jobs, steps, and runners
- [ ] Events and triggers
- [ ] Matrix strategy and job dependencies
- [ ] Secrets and environment variables
- [ ] Artifacts and caching
- [ ] Reusable workflows and composite actions
- [ ] OIDC and AWS integration
- [ ] Multi-environment deployments
- [ ] Self-hosted runner security
- [ ] CI/CD troubleshooting

### DevSecOps
- [ ] SonarQube
- [ ] Trivy
- [ ] CodeQL
- [ ] Dependabot
- [ ] Secret scanning and push protection
- [ ] SAST, DAST, and SCA
- [ ] Least privilege and secure credentials
- [ ] Production deployment security

---

## Recommended Preparation Priority

| Priority | Topics | Target |
|---|---|---|
| P1 | Git commands, branching, merge, rebase, reset, revert | Must know |
| P2 | Pull requests, reviews, branch protection, conflict resolution | Must know |
| P3 | GitHub Actions architecture, runners, jobs, workflows | Must know |
| P4 | Secrets, OIDC, IAM, security, permissions | Must know |
| P5 | Reusable workflows, matrix, artifacts, caching | Advanced |
| P6 | GitOps, Argo CD, Terraform integration, production rollback | Senior |
| P7 | Enterprise governance, GitHub Apps, APIs, audit logs | Architect |

## End-to-End DevOps Delivery Lifecycle

```text
Developer writes code
        |
        v
Git commit -> Push -> GitHub
        |
        v
Pull Request -> Code Review -> Approval
        |
        v
GitHub Actions -> Build -> Test -> Security Scan
        |
        v
Docker Image -> ECR
        |
        v
Kubernetes / EKS Deployment
        |
        v
Production Monitoring -> Rollback if required
```

**Senior DevOps interview tip:** Do not just memorize Git commands. Be ready to explain how you manage code across multiple developers, protect production branches, integrate security into CI/CD, deploy infrastructure through GitHub Actions, and recover from production failures.

**The goal:** Explain the concept, demonstrate the command, and connect it to a real production DevOps scenario.
