-Never trust requirements blindly.
-Communicate early with developers.
-Functional understanding is more important than tool knowledge.
-Automation doesn't replace critical thinking.
-Ask "Why?" before writing test cases.


1) What is Risk-Based Testing?
Risk-Based Testing is the process of prioritizing testing activities based on the probability of failure and the impact of that failure on the business.

2) How is RBT done?

A typical process looks like this:

Understand requirements.
Identify risks.
Analyze probability and impact.
Assign risk levels (High/Medium/Low).
Prioritize test cases.
Execute high-risk tests first.
Review and update risks throughout the project.

3) Risk Formula

The most common formula is
Risk = Probability × Impact
Where

Probability:
How likely is the feature to fail?

Factors:

-Complex code
-New functionality
-Frequent changes
-Many integrations
-Poor developer experience
-Historical defects

Impact:
If the feature fails,
How much damage does it cause?
Examples:
Revenue loss
Security issues
Customer dissatisfaction
Regulatory violations
Brand reputation damage
 
 Types of Risks:
1. Business Risk

If the feature fails, business suffers.

Examples:
1. Payment failure
2. Checkout failure
3. Banking transaction failure
   
2. Technical Risk: Risk due to technology.
Examples

1. API failures
2. Database corruption
3. Memory leaks
4. Performance issues

3. Project Risk: Risks affecting project delivery.

Examples

Lack of resources
Requirement changes
Tight deadlines
Dependency on another team
Risk Identification

QA teams usually identify risks during planning.

Questions asked include:

Which module is most critical?
Which modules changed recently?
Which modules have many defects?
Which modules have complex logic?
Which modules integrate with external systems?
Which modules involve financial transactions?

Risk Assessment Matrix

A common way to classify risks is with a matrix:

Impact	Probability	Risk Level
High	High	Critical
High	Medium	High
High	Low	Medium
Medium	

Real Interview Scenario
------------------------

Interviewer:

You have only two days left before release. What will you do?

A strong answer would be:

"I would use a Risk-Based Testing approach. First, I'd identify business-critical and high-impact functionalities such as login, payments, and order placement. I'd prioritize test execution based on risk by considering factors like recent code changes, historical defects, integration points, and customer impact. High-risk scenarios would be executed first, followed by medium-risk areas if time permits. I would also communicate any untested low-risk areas and their associated risks to stakeholders before the release decision.

Real Time Experience: 
-----------------------

Critical Payment Module Before Release
What happened?

We were preparing for a production release of an e-commerce application. Due to a last-minute requirement change, we had only two days left for testing.

What was the problem?

The application had over 400 regression test cases, but there wasn't enough time to execute all of them. Testing everything equally would have delayed the release.

How did you solve it?

I proposed using Risk-Based Testing. Together with the QA Lead and Business Analyst, we identified high-risk features such as Login, Add to Cart, Checkout, Online Payment, and Order Confirmation. These were executed first, followed by medium-risk modules. Low-risk features like Profile Update and Wishlist were tested only if time allowed.

What did you learn?

I learned that not every feature needs the same level of testing. Prioritizing based on business risk helps ensure the most critical functionality is validated even when time is limited.



