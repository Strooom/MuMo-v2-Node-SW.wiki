This application is developed with the Test-Driven Design methodology. This means that every piece of software is tested in isolation. Am important implication is that you need to think about 'how will I test this', 'what exactly should it do' beforehand, and that you will write smaller, more independent modules.

The tests consists of two groups:
* hardware independent tests (called generic). They will be run from the CI/CD workflow on any commit.
* hardware dependent tests (running on the target). They are not yet automated, as some of them require manipulations which are hard to automate.

Whenever possible and useful, the generic tests use 'mocks' to emulate the hardware, to maximize the test coverage of the generic tests.

On every workflow run, the test-coverage is collected into 2 dashboards:
* codecov : focuses on coverage
* sonarcloud : focuses on static code checking, but can also take coverage criteria to monitor code quality