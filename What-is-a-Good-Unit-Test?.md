Before we talk about what makes a good unit test, let's be clear about something..

**Unit testing is not about finding bugs!**

Unit tests test only a single unit of code. It is more likely to find bugs when the application is run all together as it would be if it were in production.
Unit tests will not help to find out if your UI or API response is complete or correct. In general, both of these scenarios involve multiple units working together to create a final response. Unit tests will not be able to capture this aspect. Automation tests are much better in this situation.

But unit tests help you to test the DESIGN OF YOUR API. Such tests enable you to:
* get you a clearer perspective on the ideal API design.
* Document features: Test descriptions enshrine in code every implemented feature requirement.
* Test your developer understanding: Does the developer understand the problem enough to articulate in code all critical component requirements?

So, how do you identify a good Unit test?
* Easy to write
* Readable. The intent of a unit test should be clear. It should be easy to understand which scenario is being tested and — if the test fails — easy to detect how to address the problem.
* Reliable: Good unit tests should be reproducible and independent from external factors such as the environment or running order.
* Fast: If the unit tests are taking too long to execute, chances of them being used by devs decrease drastically. 
* Not trying to be an integration test: unit and integration tests have different purposes. Both the unit test and the system under test should not access the network resources, databases, file system, etc., to eliminate the influence of external factors.

