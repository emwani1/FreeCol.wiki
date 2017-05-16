# Table of Contents
1. [Introduction](#1---introduction)
2. [Test Items](#2---test-items)
3. [Features to be Tested](#3---features-to-be-tested)
4. [Features not to be Tested](#4---features-not-to-be-tested)
5. [Approach](#5---approach)
6. [Pass/Fail Criteria](#6---pass-fail-criteria)
7. [Testing Process](#7---testing-processes)
8. [Environmental Requirements](#8---environmental-requirements)
9. [Change Management Procedures](#9---change-management-procedures)

# 1 - Introduction
**The Software Test Plan (STP) is designed to prescribe the scope, approach, resources, and schedule of all testing activities. The plan must identify the items to be tested, the features to be tested, the types of testing to be performed, the personnel responsible for testing, the resources and schedule required to complete testing, and the risks associated with the plan.**

Free Col is a turn based colonization game. The goal of the game is to develop a thriving colony on a newly discovered continent. Freecol is an open-source project written mainly in Java, and has been in development and revision for more than fourteen years.  FreeCol runs on Windows, Linux, and Mac. Although the project has been in development for so long, there is always room for improvement. Our main agenda is to inspect the code for any errors, test the code, and refactor it to make the program more efficient.

### 1.1 - Objectives
The objective of this project is to go through each package and determine which class we need to refactor. Create test cases to make sure there are no errors or glitch.

### 1.2 - Testing Strategy
**Testing is the process of analyzing a software item to detect the differences between existing and required conditions and to evaluate the features of the software item.**
- Identify classes with high average cyclomatic complexity and try to reduce the complexity by refactoring the methods in those classes. Overly complex methods make the code more difficult to understand and test. Priority will be given to the classes with the highest cyclomatic complexity.
- Generate unit tests for important classes and make sure those unit tests are effective through mutation testing. In this case, we have chosen to test classes from the common.model package, since the classes in that package drive the game.
- Identify any memory leaks or classes that use unnecessary amounts of memory.
- Assess the effectiveness of existing unit tests.
- Perform static analysis to find faults in the code.

### 1.3 - Scope
**Testing will be performed at several points in the life cycle as the product is constructed. Testing is a very 'dependent' activity. As a result, test planning is a continuing activity performed throughout the system development life cycle. Test plans must be developed for each level of product testing.**

The parts that we will be testing on are mainly the classes that are located on the net.sf.freecol.common.model and net.sf.freecol.common.mission. We will inspect the code and determine if there is any part that will need to be refactored such as any long methods. Also, we will run the test cases for the specific classes to see if the code coverage is satisfactory.

# 2 - Test Items

### 2.1 - Program Modules

### 2.2 User Procedures

# 3 - Features to be Tested
- The InGameController class - this is the class that handles all of the commands from the user.
- Classes in the model package
- Classes in the model mission package 

# 4 - Features not to be Tested
- Graphic User Interface Package
- Networking Package
- Sound Package 

# 5 - Approach

### 5.1 - Component Testing

### 5.2 - Integration Testing

### 5.3 - Interface Testing

### 5.4 - Security Testing

### 5.5 - Performance Testing

### 5.6 - Regression Testing

### 5.7 - Acceptance Testing

### 5.8 - Beta Testing

# 6 - Pass/Fail Criteria

### 6.1 - Suspension Criteria

### 6.2 - Resumption Criteria

### 6.3 - Approval Criteria

# 7 - Testing Processes

### 7.1 - Test Deliverables

### 7.2 - Testing Tasks

### 7.3 - Responsibilities

### 7.4 - Resources

### 7.5 - Schedule

# 8 - Environmental Requirements

### 8.1 - Hardware
- Computer

### 8.2 - Software
- Eclipse will be used for this project. Several of the tools we will be using are specific to Eclipse. 
- Slack will be used for communication between team members.

### 8.3 - Security
- No security requirements are necessary.

### 8.4 - Tools
- JUnit
- PIT Mutation
- Google CodePro
- Eclipse memory analyzer
- FindBugs
- PMD

### 8.4 - Risks and Assumptions

# 9 - Change Management Procedures