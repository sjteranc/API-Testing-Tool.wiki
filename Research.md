Welcome to the API-Testing-Tool wiki!

We are going see some concepts

### GitFlow

GitFlow is a branching model for Git, a version control system. It helps teams manage their work on a project.

#### Main Branches:
- **Master:** The stable, production-ready code. (Black)
- **Develop:** The latest code being worked on. (Green)

#### Supporting Branches:
- **Feature:** For new features. Created from Develop and merged back into Develop. (Blue)
- **Release:** For preparing a new version. Created from Develop and merged into both Master and Develop. (Purple)
- **Hotfix:** For urgent fixes. Created from Master and merged into both Master and Develop. (Red)

![](https://www.codeproject.com/KB/architecture/1081285/git-workflow-release-cycle-4maintenance.png)


### CI/CD

CI/CD stands for Continuous Integration and Continuous Deployment.

#### Continuous Integration (CI):
- Developers frequently merge their code changes into a shared repository.
- Each merge triggers automated tests to catch issues early.

#### Continuous Deployment (CD):
- After passing tests, the code is automatically deployed to production.
- Ensures the software is always in a releasable state.
![](https://cms-cdn.katalon.com/banner_6_3cc61378b6.png)