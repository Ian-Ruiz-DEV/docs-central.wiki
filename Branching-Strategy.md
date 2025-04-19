<a name="top"></a>

# 📁 Introduction

This practical guide will show you how to install and use **[git](https://git-scm.com/)** easily. Also, it includes the git branching strategy in my repositories and my standards.

## Table of Contents:
- [Branches](#branches)
  - [Permanent](#permanent)
  - [Temporary](#temporary)
- [Branch Relationships](#branch-relationships)
- [Branch Posfix Naming Conventions](#branch-posfix-naming-conventions)
  - [Special posfix for multiple test cases](#special-posfix-for-multiple-test-cases)
- [Visual Representation of Branches](#visual-representation-of-branches)
- [Git Commit Conventions](#git-commit-conventions)
- [Development Workflow](#development-workflow)
- [Useful resources](#useful-resources)
  - [Commits](#commits)
- [Feedback area](#feedback-area)
    
## Branches

Description

### Permanent

There are **only 2** permanent branches that will **always** exist within the project:
- `main` - This branch represents the latest stable version of our system and has versioning (i.e _v1.0, v2.0, etc.._) and is exposed to the end consumer of our system
- `develop`  - This branch is used for developing our system. This branch is created from our ``main`` branch. This branch is exclusively exposed to developers or team members who participate in changes to the system/project

### Temporary

The following is a list of branches that are created **temporarily** with a specific purpose  
- `comp` - Any task that has to do with the creation, deletion or modification of a **component** of our system. 
-  `testcase` - Any task that has to do with the creation, deletion or modification of a **test case** in our system. 
- `hotfix`  - This branch is created when a bug has been found in the **stable version of our system which is already being consumed by end user in a production environment**. This branch is intended to stem out from, and only from, `main` and is used for fixing any urgent bug as quickly as possible.
- `bugfix` -  This branch is created when a bug has been detected in the ``develop`` branch and is going to be fixed

<p align="right"><a href="#top">back to top</a></p>

## Branch relationships

Description 

``main``
- Has no ancestor 
- Is only created **once** in the lifetime of a project and never merges to any other branch
- Branches allowed to be created from ``main`` are:
  - ``develop`` **only once**
  - ``hotfix`` as many times as needed
- Can receive merges only from ``hotfix``
  
``hotfix`` 
- Is created as many times as needed from ``main``
- Does not receive any merges from other branches
- Creating a branch from here is not allowed unless it is **local**
- Can merge to ``main``
- Once merged, branch should be deleted from remote
 
``develop``
- Is created from ``main``
- Is only created **once** in the lifetime of a project
- Can pull updates from ``main`` in case there was a hotfix, so that the developers are up to date with the latest working version of the system
- Branches allowed to be created from ``develop`` are:
  - ``task`` as many times as needed
  - ``bugfix``  as many times as needed

``comp``
- Is created from ``develop``
- Is created as many times as needed from ``develop``
- Can pull updates from ``develop`` in case there was a bugfix or if other developers have modified the state of the system
- **Creating a branch** from here is **not allowed** unless it is **local**
- Once merged, branch should be deleted from remote

``testcase``
- Is created from ``develop``
- Is created as many times as needed from ``develop``
- Can pull updates from ``develop`` in case there was a bugfix or if other developers have modified the state of the system
- **Creating a branch** from here is **not allowed** unless it is **local**
- Once merged, branch should be deleted from remote

``bugfix``
- Is created from ``develop``
- Is created as many times as needed from ``develop``
- Can pull updates from ``develop`` in case there was a bugfix or if other developers have modified the state of the system
- **Creating a branch** from here is **not allowed** unless it is **local**
- Once merged, branch should be deleted from remote

<p align="right"><a href="#top">back to top</a></p>

## Branch Posfix Naming Conventions

When creating one of the allowed temporary branches (``testcase``,``comp``,``bugfix``, ``hotfix`` ) a tag or identifier must always be added and seperated with a ``/``  upon the creation of the remote branch. 

For example:

```
testcase/tc001-test-case
comp/02-login
bugfix/fix-something
hotfix/security-patch
```

### Special posfix for multiple test cases 

Sometimes you will be tasked to create more than one test case within a branch. In this case you write the range of test cases as a posfix and append the test suite name. In the example below you have as a task to write the tests number `10` through `12` in the `authentification` test suite. 

***Note:*** the prefix is still `testcase/` even though there are multiple test cases to be created.

```
testcase/10-12-ts01-authentification
```

<p align="right"><a href="#top">back to top</a></p>

## Visual Representation of Branches

image

<p align="right"><a href="#top">back to top</a></p>

## Git Commit Conventions

One of the main benefits of following a Git commit message convention is that it helps to improve the readability and understandability of commit messages. When commit messages are well-written and follow a consistent format, it is easier for developers to quickly understand the changes that were made in a commit

The conventions used are:

- ``test``: This prefix explicitly indicates that the commit is related to tests or test automation.
- ``script``: If your changes involve scripting or automation scripts, this prefix can be appropriate.
- ``refactor``: Use this prefix when you’re refactoring or improving existing code or test suites.
- ``doc``: For commits related to documentation updates or improvements in your test suite.
- ``chore``: Use this for general maintenance tasks or changes that don’t fit into other categories.
- ``fix``: When you’re fixing bugs or issues in your test suite or automation scripts.
- ``update``: For updates or enhancements to existing tests or automation functionality.
- ``add``: When adding new tests, test cases, or automation functionality.

- Example of commit messages:

```
test:      add login validation test cases
script:    update automation script for user registration
refactor:  refactor test suite structure for readability
doc:       update README with instructions for running tests
fix:       fix failing test case for password reset functionality
update:    update data validation checks in test suite
add:       add new test case for user profile management
```

<p align="right"><a href="#top">back to top</a></p>

## Development Workflow

Here’s a typical development workflow:

**1. Create a Branch:** Start by creating a new branch for your work. Branch names should be descriptive and indicate the purpose of the changes you’re making.

```
git checkout -b testcase/cp003-user-profile
```

**2. Add Commits**: Make your changes within the branch, and commit them regularly as you progress. Each commit should represent a single logical change or set of related changes.

```
git commit -m "test: add login validation test cases"
git commit -m "test: add test case for invalid login credentials"
```

**3. Open a Pull Request (PR)**: Once your changes are ready for review, open a pull request from your branch to the corresponding branch. In the pull request description, provide details about the changes, the purpose of the pull request, and any relevant information for reviewers.

**4. Discuss and Review**: Collaborate with your team members by discussing the changes in the pull request. Reviewers can provide feedback, ask questions, and suggest improvements to the code.

**5. Make Updates**: Based on the feedback received during the review process, make any necessary updates to your code within the same branch. Remember to commit your changes regularly as you address the feedback.

```
git commit -m "test: update login validation test case with id 004"
git commit -m "test: fix login validation test case with id 023"
```

**6. Merge the Pull Request**: Once the changes have been reviewed and approved, merge the pull request into the corresponding branch (``develop`` or ``main``) depending on your ticket. 

**7. Repeat:** Continue the process by creating new branches for additional features, fixes, or improvements. Follow the same workflow of creating pull requests, reviewing changes, and merging them into the corresponding branch.

<p align="right"><a href="#top">back to top</a></p>

## Useful resources

### Commits

- [Conventional Commits Style Guide](https://www.conventionalcommits.org/en/v1.0.0/)

<p align="right"><a href="#top">back to top</a></p>

## Feedback area

If you have any comments on the documentation you just read and want me to add or update some information, let me know with a [new issue](https://github.com/Ian-Ruiz-DEV/docs-central/issues). Use the documentation template and fill in with the requested information, I will work on it ASAP!

Best regards.

***Ian Alexander Ruiz González*** - _QA Automation Tester_

<p align="right"><a href="#top">back to top</a></p>
