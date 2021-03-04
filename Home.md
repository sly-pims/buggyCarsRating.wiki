# **Testing Approach**

Note: the testing approach depicted below is to reflect the overall idea. Not all section have been implemented due the the nature of the exercise.

## **Main testing strategy**
The testing of this application should be done in steps. 
> The first step would be to ensure the main workflows are covered with unit tests (developer) and
UI automation tests (QA). The objective of the first step would be to cover those workflow with shallow and wide coverage.
> The second step would be to increase the coverage of the area that can be automated and cover as much as possible of the application with the automation.
> Finally once the framework is ready and the application is adequately cover with shallow and wide tests, the tests can be improve to cover the application deeper.


## # **Testing types & tools**
### Testing types
Multiple type of testing will need to be taken in consideration when doing the automation.
> The main focus should be the functional and usability testing. The application should be usable by any users that access it, otherwise the application serves no purpose and the investment, time and money, was lost.  Users should be able to quickly understand how to use the application and actually be able to use it, such as registering or login in.
> Another area of focus should be the non-functional testing of the application. Load, performance and security testing. The user  should not see any, or as little as possible, change in the application response regardless of the number of users using it simultaneously. Users should also be confident that the application is secure to the standard expected for web application. It should not be easy for a malicious user to get into the account of any user or to access the data stored in the application. Security testing is increasingly important due to an increased trend in hacking over the globe.

> Many tools are available to create UI automation tests for all sorts of application. Cypress was chosen due to the easiness of use and the relative simplicity to set up the tests. Cypress is widely used for UI automation for web application and has great documentation as well as community support. It also easily integrates in pipelines for better CI/CD. 
> The code base would be stored in any git like repository. Here Github was chose because it is free to use and widely used, but Gitlab or AzureDevOps could also have been used.


## **Testing levels**
### Shallow and Wide
> The shallow and wide level of testing, or initial review, main goal is to cover most of the application in a quick fashion. This will contain only positive path test cases and will allow to start a rapid feedback loop to the development team.

### Detailed testing
> From the shallow and wide testing, issues were found and are being addressed accordingly (depending of the impact and priority). This is giving feedback only on the positive path cases. It is now required to ensure the negative path test cases are also covered to make sure the application is robust and would not break or get in a bad state due to an unforeseen workflow.


### Roles and responsibilities
> The QA team will be responsible for the testing of the application. The team will also have  the responsibility to document any findings as well as to create issues in the issue tracking system of choice. And the team will be responsible for the test of the issues being fixed to ensure the fix works and does not bring regression to the application. The team will have a say in the triage and prioritization of the issues but the final say belongs with the product owner.
> The development team will be responsible for the development of the application, writing the unit tests and addressing issues found by the QA team.

### High level testing procedure
> An issue is discover by a member of the team and raised in the tracking system.
> The issue is selected to be addressed and the developers start the implementation of the fix, as well as unit test. In the mean time the testers are refactoring the tests to match the changes discussed and also create new tests to cover the changes.
> The testers test the fix for the issue, raise any defect found, if any, and the developers address the defects and include unit test. Again the tester write new tests to cover the defect.
> Once the work is completed, the pull request is approved and merge in master. From the CI/CD pipeline, the automation suite is run on the merge to ensure everything still works. 
> When merged, the changes is deployed to a copy of the production environment where smoke testing is done. If no issues are found, the change is deployed to the production environment.
