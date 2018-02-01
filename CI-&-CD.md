## Continuous Integration vs Delivery vs Deployment

![Continuous Integration vs Delivery vs Deployment](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/release_processes_levels.png)

## Continuous Integration

The goal of continuous integration is that the software is in a working state all the time.

## Continuous Delivery

**Deployment pipeline** - automated implementation of the applications's build, deploy, test, and release process.
- Every change made to an application's configuration, source code, environment, or data, triggers the creation of a new instance of the pipeline (every change is a release candidate).
- If the release candidate passes all the tests, i can be released (on a button click).
- Deployment should tend towards being fully automated.
- All aspects of each of your testing, staging, and production environments, specifically the configuration of any third-party elements of your system, should be applied from version control through an automated process.
- A working software application can be usefully decomposed into four components: executable code, configuration, host environment, and data.
- Feedback must be received as soon as possible.
- When something needs doing, it is the responsibility of the whole team to stop what they are doing and decide on a course of action.
- The earlier you catch defects, the cheaper they are to fix.
- If testing is left to the end, it will be too late.
- Everybody on the delivery team is responsible for the quality of the application all the time.
- Feature is only done when it is delivering value to users.

**Configuration Management** (synonym for version control) - process by which all artifacts relevant to your project, and the relationships between them, are stored, retrieved, uniquely identified, and modified.
- Create a repository for your organization containing approved versions of libraries to use.
- The desire to achieve flexibility may lead to the common antipattern of “ultimate configurability” which is, all too frequently, stated as a requirement for software projects. It is at best unhelpful, and at worst, this one requirement
can kill a project. It frequently leads to analysis paralysis, in which the problem seems so big and so intractable that the team spends all of their time thinking about how to solve it and none of their time actually solving anything. The system becomes so complex to configure that many of the benefits of its flexibility are lost.
- Configurable software is not always the cheaper solution it appears to be. It’s almost always better to focus on delivering the high-value functionality with little configuration and then add configuration options later when necessary.
- Passwords and other sensitive information should not be checked in to version control at all.
- It should always be cheaper to create a new environment than to repair an old one.
- Production environment should be completely locked down.
