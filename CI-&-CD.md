## Continuous Integration vs Delivery vs Deployment

![Continuous Integration vs Delivery vs Deployment](https://raw.githubusercontent.com/ttulka/design-principles/master/assets/release_processes_levels.png)

## Continuous Integration

## Continuous Delivery

**Deployment pipeline** - automated implementation of the applications's build, deploy, test, and release process.
- Every change made to an application's configuration, source code, environment, or data, triggers the creation of a new instance of the pipeline (every change is a release candidate).
- If the release candidate passes all the tests, i can be released (on a button click).
- Deployment should tend towards being fully automated.
- All aspects of each of your testing, staging, and production environments, specifically the configuration of any third-party elements of your system, should be applied from version control through an automated process.
- A working software application can be usefully decomposed into four components: executable code, configuration, host environment, and data.
- Feedback must be received as soon as possible.
- When something needs doing, it is the responsibility of the whole team to stop what they are doing and decide on a course of action.
