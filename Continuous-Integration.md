It’s always a good idea to run tests (unit/integration) on your local machine. Nevertheless, we want to make sure that the software that resides inside the our repos works (aka you can start it without errors). To satisfy this promise, we’re using Continuous Integration (CI). Whenever a developer pushes to a Github repo, CI is triggered. We're using [Snap-CI](https://orca.snap-ci.com/) as a CI Provider.

CI will start from an empty project, install all the dependencies, run checks (like linting the code), run unit and integration tests, calculate a code coverage and upload it to a third party WebApp - [Coveralls](https://coveralls.io/), as well as much more. Whenever there’s a failure, you will be notified in one of our slack channels.

![Continuous Integration](https://raw.githubusercontent.com/slidewiki/slidewiki.github.io/master/assets/images/Integration.png)

Basically, all the CI does is to execute little scripts (like the following) and look for return status codes. 0 - everythings fine, everything else - failure.

```
npm install
npm run lint
npm run test:unit
npm run test:integration
...
```

#### Coverage ####
We’re calculating a code test coverage based on all the tests inside a project. After that, the results are uploaded and published at [Coveralls](https://coveralls.io/). This is a handy WebApp, where you can easily get information on overall coverage, as well as file coverage. You’ll be told there which files you have to look at, which commit degraded or increased coverage and which lines of code you’ve missed.

[This]() is a example for our [deck-service](https://github.com/slidewiki/deck-service).

#### Deployment ####

Have a look at the [Continuous Deployment wiki page](https://github.com/slidewiki/slidewiki.github.io/wiki/Continuous-Deployment).