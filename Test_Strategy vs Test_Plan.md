What is a Test Strategy?
--------------------------
A Test Strategy is a high-level document that defines the overall testing approach for a project or organization. 
It describes the overall testing philosophy, standards, tools, and processes that the QA team will follow.

It answers the question:

"How are we going to test this project?"

What is a Test Plan?
---------------------
A Test Plan is a detailed document that explains how testing will be executed for a specific release or project.
It is a detailed document describing the testing activities, schedule, resources, scope, and deliverables for a specific project or release.

It answers the question:

"What exactly are we going to test, when, who will do it, and how?"

Contents of a Test Strategy
-----------------------------
A typical Test Strategy includes:

Testing objectives
Testing scope
Types of testing (Functional, Regression, Performance, Security, etc.)
Test levels (Unit, Integration, System, UAT)
Test environments
Automation strategy
Risk management approach
Entry and Exit Criteria
Defect management process
Tools to be used

Contents of a Test Plan
-----------------------------
A Test Plan typically includes:

Project name
Features to be tested
Features not to be tested
Test schedule
Resource allocation
Test environment details
Test deliverables
Roles and responsibilities
Entry and Exit Criteria
Risks and mitigation plans
Test estimation
Real Project Example

Imagine you're testing a Food Delivery App.

Test Strategy

The QA Manager defines:

Selenium for UI automation
REST Assured for API testing
JMeter for performance testing
Regression before every release
Risk-Based Testing approach
Critical defects must be fixed before release

This applies to the whole project.

Test Plan (Sprint 5)

The QA Lead prepares:

Test Login
Test Search Restaurants
Test Add to Cart
Test Online Payment
Two testers assigned
Testing starts Monday
Regression on Thursday
Release on Friday

This is specific to one sprint or release.

Who Creates Them?
------------------
Test Strategy:	QA Manager, Test Manager, Senior Test Architect
Test Plan:	QA Lead, Test Lead, Senior QA Engineer

In smaller teams, the same person may prepare both.

Which Comes First?

The sequence is:

Requirements
Test Strategy
Test Plan
Test Cases
Test Execution
Defect Reporting
Test Closure

Interview Questions
Q1: What is the difference between Test Strategy and Test Plan?

A good answer:
"A Test Strategy is a high-level document that defines the overall testing approach, standards, tools, and methodologies for a project or organization. 
A Test Plan is a detailed document for a specific project or release that describes the scope, schedule, resources, responsibilities, and execution plan.

The strategy explains how testing will be approached, while the plan explains what will be tested, who will test it, and when."

Q2: Which document changes more often?

Answer: Test Plan.

Why?
Requirements change
Timelines change
Resources change
Features move between releases

The Test Strategy is relatively stable.

Q3: Is Test Strategy mandatory?

Not always.

In Agile teams:

Many organizations don't maintain a separate Test Strategy document.
The strategy may be part of the Test Plan or documented in a QA process guide.
Large enterprises and regulated industries are more likely to have a formal Test Strategy.
Common Interview Mistakes

❌ Saying they are the same document.

❌ Saying Test Strategy contains test cases.

❌ Saying Test Plan is created before the Test Strategy.

❌ Saying Test Strategy changes every sprint.

Test Estimation
---------------------
What is Test Estimation?

Test Estimation is the process of predicting the time, effort, cost, and resources required to complete testing activities.

Why is Test Estimation Important?

Imagine your manager asks:

"We have a new feature. How many days do you need for testing?"

You can't simply say "5 days."

Instead, you should estimate based on:

Scope
Complexity
Resources
Risks
Dependencies

Good estimation helps with:

Project planning
Resource allocation
Release scheduling
Budget planning
Stakeholder expectations
What Do We Estimate?

A QA team estimates effort for activities such as:

Requirement analysis
Test planning
Test case design
Test data preparation
Environment setup
Test execution
Defect reporting
Regression testing
Automation
Test closure
Inputs Required for Estimation

Before estimating, gather information such as:

Requirement documents
User stories
Number of features
Complexity
Team size
Project timeline
Historical project data
Risks
Dependencies



Interview Questions
Q1. How do you estimate testing effort?

A good answer:

"I first analyze the requirements and identify testing activities such as test design, execution, regression, and defect verification.
I then break the work into smaller tasks using a Work Breakdown Structure, estimate each task based on complexity and historical data, 
and add a contingency buffer for risks such as requirement changes or environment issues."

Q2. Which estimation technique have you used?

If your experience is mostly functional testing, a truthful answer could be:

"In my projects, we primarily used expert judgment supported by task breakdown. We estimated effort based on feature complexity,
historical data from similar releases, team capacity, and planned regression activities."

Q3. Why do estimates differ from actual effort?

Possible reasons include:

Changing requirements
More defects than expected
Environment instability
Delays from dependent teams
Resource availability
Scope changes

-----------------------------------------------------------------------------------------------------------------------------------------------
Defect Leakage
---------------
What is Defect Leakage?

Defect Leakage is the number of defects that were not found during testing but were found after the product was released (usually by customers or in production).

Example:

Suppose your QA team finds 90 defects during testing.

After release, customers report 10 more defects.

These 10 are called leaked defects.

Formula
Defect Leakage (%)= 
Defects found before release + Defects found after release
Defects found after release×100

Example Calculation
--------------------
Before release = 90 defects
After release = 10 defects
Total defects = 100
Defect Leakage= (10 / 100) × 100= 10%

Why Does Defect Leakage Happen?
--------------------------------
Some common reasons are:

Incomplete test coverage
Missed test scenarios
Requirement misunderstandings
Lack of regression testing
Time constraints
Environment differences
Poor communication between teams

What is DRE?

DRE measures how effective the QA process was at removing defects before release.

It answers:

"Out of all defects that existed, how many did we catch before customers did?"

Formula
DRE (%)=
Defects found before release + Defects found after release
Defects found before release×100
--------------------------------------------------------------------------------------------------------------------------------------------------------
Entry Criteria & Exit Criteria
-------------------------------------
What is Entry Criteria?

Entry Criteria are the preconditions that must be satisfied before testing can begin.

It answers the question:

"Are we ready to start testing?"

If the entry criteria are not met, testing should ideally not begin because the results may not be reliable.

Example:

Imagine you're testing a food delivery application.

Before QA starts testing, the following should be available:

Requirements are approved.
Development is complete.
Build is deployed successfully.
Test environment is ready.
Test data is available.
Test cases are prepared and reviewed.

Only after these conditions are met should testing begin.

What is Exit Criteria?

Exit Criteria are the conditions that must be met before testing is considered complete.

It answers the question:

"Can we stop testing and recommend the product for release?"



Common Exit Criteria
Exit Criteria	Example
All planned test cases executed	100% execution or agreed percentage
Critical defects closed	No open Critical defects
High-severity defects resolved or accepted	Based on business approval
Regression testing completed	No major regressions found
Test summary report prepared	Results communicated to stakeholders
Required test coverage achieved	Functional and risk-based coverage completed
Business approval received	Product Owner/UAT sign-off

Real Project Example
-------------------
Project: Online Banking Application

Entry Criteria:
Requirements approved
Build deployed
Test environment ready
Test data created
APIs available
Smoke test passed

QA can now begin testing.

Exit Criteria:
100% P1 and P2 test cases executed
No Critical defects open
High defects fixed or accepted
Regression testing completed
Test Summary Report shared
Business Owner approves release

Interview Questions:

Q3. What happens if Entry Criteria are not met?

A good answer:

"Testing may be delayed, or the team may proceed with limited testing after discussing the risks with stakeholders.
Starting without meeting important entry criteria can lead to inaccurate results, rework, and missed defects."

Q4. What happens if Exit Criteria are not met?

A good answer:

"The QA team should communicate the remaining risks to stakeholders.
Depending on the severity of the unmet criteria, the release may be postponed or proceed with formal business approval after documenting the known risks."


What is RTM?

"A Requirement Traceability Matrix is a document that maps requirements to test cases to ensure complete test coverage. 
It helps verify that every requirement has been tested and supports impact analysis when requirements change."


Q2. Why is RTM important?

A good answer:

"RTM helps ensure no requirements are missed, improves test coverage, supports requirement change analysis, simplifies regression planning, and provides 
traceability during audits."

Q3. What are the types of RTM?

Answer:

Forward Traceability
Backward (Reverse) Traceability
Bidirectional Traceability

Q4. What happens if a requirement has no test case?

A good answer:

"That indicates a coverage gap. The QA team should create appropriate test cases before execution begins to ensure the requirement is validated."

RTM in Agile

Many Agile teams don't maintain a formal Excel RTM.

Instead, traceability is often maintained through tools like:

Jira (User Story ↔ Test Cases)
Azure DevOps
TestRail
Xray
Zephyr

The concept remains the same—link requirements to testing artifacts.

1. Stakeholder Communication
What is Stakeholder Communication?

Stakeholder Communication is the process of sharing the right information with the right people at the right time throughout the project. It is about is keeping everyone involved in the project informed about testing progress,
risks, defects, blockers, and release readiness.


What is RCA?

Root Cause Analysis is the process of identifying the actual reason why a defect occurred. It is a systematic approach to finding the underlying cause of a problem so that it can be prevented from happening again.

It answers:

"Why did this defect happen?"

Not:

"Who made the mistake?"

Common Interview Scenario

Interviewer:

"A critical defect escaped to production. What will you do?"

A strong response:

"First, I would assess the business impact and coordinate an immediate fix or workaround. After the issue is stabilized, I would conduct a Root Cause Analysis with the development, QA, and business teams. I'd identify whether the root cause was related to requirements, development, testing, environment, or process, and then define preventive actions such as improving test coverage, strengthening reviews, or updating our testing strategy."
