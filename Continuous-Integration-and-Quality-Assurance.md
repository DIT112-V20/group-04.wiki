## Description
The project implements manual and automated continues testing to assure the high quality of the product. The automated tests are part of the Continuous Integration framework run on Travis CI. By applying the principles below, the codebase will be kept in good condition. This assures the high quality of the application.

## Quality Assurance 
- Refactor the codebase so it follows the SOLID principles
- Apply the common design patterns to improve reusability and testability
- Use of a 3-D shell to protect the inner hardware parts

## Continuous Integration
- Introduce a Travis CI framework to the project
- Use Travis CI to verify the builds on each pull request
- Introduce automated test for the main use cases of the application
- integrate Codecov automated coverage and complexity report with Travis-CI

## Example
The development team uses automated tests to run regression tests and to verify the base functionality of the system. By applying established coding principles and design patterns the development team increases the reuse of modules and makes maintainability easier. The code reviews are much easier since the Travis-CI runs the tests and confirms that the new code does not affect existing features. The Codecov report gives the development team a clear overview of the modules and complexity.