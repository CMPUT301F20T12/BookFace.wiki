# Welcome to the BookFace wiki!
Here you will find the names and CCIDs of all team members, project deliverables, and our sprint history

## The Team

| Name            | CCID       |
| --------------- |------------|
| Michelle Lee    | mlee1      |
| Patricia Zafra  | pzafra     |
| Kanishk Chawla  | kanishk    |
| Poulomi Ganguly | poulomi    |
| Ashwin Mahesh   | amahesh    |
| Nishtha Pant    | pant1      |

## Project Deliverables
### Project Part 4
**Outstanding Features**
- At this time we were not able to implement the push notifications story

**Addressing Feedback**
- Paul provided us feedback on our usage of Firestore and how we might be able to optimize it and make the code more readable and reusable. Unfortunately, we found it too difficult to do a refactor of our Firestore calls because we used it throughout the entire project and it was too late for us to refactor and test.
- Paul also noted that the code documentation of the model classes can be improved. We worked on this by adding more javadoc comments to our classes. The link to the compiled javadocs can be found under `Code Documentation`

**Code Base of Prototype**
- See `main` branch

**Code Documentation**
- Our code follows javadoc style documentation. The compiled docs can be found [here](https://github.com/CMPUT301F20T12/BookFace/tree/main/doc/javadoc).

**Test Cases**
- We implemented junit test cases for our classes, and a few intent test cases for our activities, see in `main` branch

**Object-Oriented Design**
- We modified the UML diagram to include the rest of our activities, as well as modifying any classes that might have changed since the last checkpoint.
- [UML diagram](https://github.com/CMPUT301F20T12/BookFace/wiki/UML-Class-Diagrams#as-of-project-part-4-submission)

**Product Backlog**
- The product backlog is maintained under the [projects](https://github.com/CMPUT301F20T12/BookFace/projects/1) tab

**User Interface Mockups and Storyboard Sequences**
- See [here](https://github.com/CMPUT301F20T12/BookFace/wiki/UI-Mockups#as-of-project-part-4-submission) for the updated UI mockups for this checkpoint

**Sprint Planning and Reviews**
- Our sprint history can be found below under [Sprint History](https://github.com/CMPUT301F20T12/BookFace/wiki#sprint-history)

**Demonstration**
- The demo video was prepared by Patricia, since she doesn't have an Android device to do the testing for various features that require a real device
- [Link](https://drive.google.com/file/d/1pJ0QdJwdlpxCseV2Ne83w3ASFUeuq7f3/view?usp=sharing) to our demo video

### Project Part 3
**Addressing Feedback**
- Our UML class diagram has been modified to address Paul's feedback:
```
How do you model user profile picture and book picture, isbn scanner, geolocation, borrower and owner?
```
We modified the UML diagram to include dependencies on other classes such as `Location`, `Image` for user profile picture and book picture, and `IntentIntegrator` for the ISBN scanner. The diagram also notes that the `User` class captures borrower and owner. The link to the updated UML diagram can be found under `Object-Oriented Design`

**Code Base of Prototype**
- See `main` branch

**Code Documentation**
- Our code follows javadoc style documentation

**Test Cases**
- We implemented junit test cases for our classes, and a few intent test cases for our activities

**Object-Oriented Design**
- [UML diagram](https://github.com/CMPUT301F20T12/BookFace/wiki/UML-Class-Diagrams#as-of-project-part-3-submission)

**Product Backlog**
- The Product backlog is constantly maintained under the [projects](https://github.com/CMPUT301F20T12/BookFace/projects/1) tab

**User Interface Mockups and Storyboard Sequences**
- Our UI Mockups have not changed since Project Part 2

**Sprint Planning and Reviews**
- Our sprint history can be found below under [Sprint History](https://github.com/CMPUT301F20T12/BookFace/wiki#sprint-history)

### Project Part 2
- [Product backlog](https://github.com/CMPUT301F20T12/BookFace/projects/1)
- [UI mockups](https://github.com/CMPUT301F20T12/BookFace/wiki/UI-Mockups#as-of-project-part-2-submission)
- [UML diagram](https://github.com/CMPUT301F20T12/BookFace/wiki/UML-Class-Diagrams#as-of-project-part-2-submission)

## Sprint History
**Project Part 3 Checkpoint**
- [Sprint #1](https://github.com/CMPUT301F20T12/BookFace/milestone/1): October 22 - October 29
- [Sprint #2](https://github.com/CMPUT301F20T12/BookFace/milestone/2): October 29 - November 5

**Project Part 4 Checkpoint**
- [Sprint #3](https://github.com/CMPUT301F20T12/BookFace/milestone/3): November 10 - November 19
- [Sprint #4](https://github.com/CMPUT301F20T12/BookFace/milestone/4): November 20 - November 30