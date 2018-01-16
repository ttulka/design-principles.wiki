- Cloud is a kind of deployment, must be decoupled.

## Cloud Native 
- Store config in environment, not in properties files (they're code); use properties (yaml) only to create a hierarchical abstraction.

## Pillars 

### Resilience 
- Everything which can fail, fails.
- Instead of bringing the entire system down, each component should be designed to gracefully degrade. For example (Netflix): during traffic surges instead of showing a list of movies personalized to the user, a static content is shown.

## Amazon Web Services (AWS)