# Addressing Feedback

## Sprint Planning
Our sprint meeting notes were created but not fully populated and descriptive. We updated our meeting notes to have sections outlining what will be done and what has been done.

## Unit and UI Tests
Unit and UI tests for part #3 deliverables were lacking. We have updated the tests to utilize GitHub Actions Android CI/CD as well as provided more tests. Please note that for the `MainActivityTests` and `StartupActivityTest` may be variable in whether they pass or not, this is due to the difficult nature of our SessionManager and how context is emulated in a testing environment, this is not a demerit to the developers of these tests (Tony Yang and Hanss Rivera respectively) - this is an oversight on my part (Michael Tran) as we had a major development change nearing the end of the project and did not have sufficient time to debug and address these problems. However, these tests were passing prior to the development change.

## UML Refactor
No notes were given on the UML, but it has been refactored to be more concise and easier to read.

## Code Packaging
Our classes and functionality were all under a single package, making it difficult to maintain and read code. We changed the structure to use the Model, View, Component (MVC) file structure.

## Backlog
We updated our backlog to include issues for the new user stories, as well as the updated ones.

## Pull Requests
New pull requests have proper descriptions and names.

# UML Diagram
![UML Diagram](https://github.com/cmput301-w25/project-bytebandits/blob/main/images/UML.png)
