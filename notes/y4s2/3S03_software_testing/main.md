# 3S03 Software Testing

## info

Dr Istvan David
- email - istvan.david@mcmaster.ca
- site - istvandavid.com

## recommended textbook

xUnit test patters
refactoring test code

## course overview

- introduction to software testing and development
    - mathematical theory
    - engineering practice
    - emphasis on techniques used in industry
    - anecdotes about necessity and inadequacy of testing

## topics

1. intro and basics
2. validation
    - unit tests, integration tests, test doubles, TDD, mocking
3. measuring things like an engineer
    - goals and metrics to guide test development
4. reviews and evaluation
5. reification
6. model-based testing and verification by formal methods
    - petri nets, timed automata, LTL, CTL, CTL*
7. test plan and strategy
    - risk, plans, process improvement
8. software and project metrics
9. non-functional testing
    - UI/UX, security testing
10. testing complex systems
    - AI, CPS

## marks

item | weight | date
---|---|---
A1: group work | 13.3% |
A2: individual | 13.3% |
A3: group work | 13.3% |
midterm | 25% | feb 10 5pm PGCLL
exam | 35% |

## midterm

- Three or four multi-choice questions
- Select every true statement for maximum points
- Probably something from the flipped classroom contents (we had two of those, find them under "Content" here, on A2L)
- Question(s) about test doubles (define this, contrast with that, etc)
- Question(s) about lifecycle models in relation to the role of testing
    - e.g., why is testing hard to do in the waterfall model?
    - e.g., what does TDD achieve by turning around the usual code->test process?
- Equivalence partitioning
    - Definition, intuition, benefits, etc
    - Calculate it for an example method
    - Prove that a specific equivalence relation is not sound. Explain the consequences.
- Coverage subsumption, calculate MC/DC, branch coverage, condition coverage, etc
    - Definitions, calculations, explanations, arguments
- Reviews in software engineering (Module 4, coming this Thursday)

## exam

- 6 multi-choice questions, each giving you a one-sentence situation that you have to interpret and answer, e.g., what problem this situation indicates most likely, which response best addresses the situation, etc.
    - test planning
    - user logs "whatever"
    - not about definitions
- Two tasks in which we explain a situation in a few sentences and a proposed testing approach/solution, and you have to evaluate whether the proposal is reasonable. (Basically, turning the midterm questions around and instead of asking you to, e.g., produce the MC/DC test suite, we give you a test suite and may ask you to assess whether it's good enough.)
    - test doubles
    - GIVEN a program and output AI agent makes
    - ! foundation coverage, branch coverage, MC/DC
    - ! asked to decide if its a good test suite in terms of branch coverage and mc/dc
        - not asked to do a table, calculate etc
- One question about assertion-style checking of Java programs + proof obligations. Through a concrete example.
- One question about Hoare pre/post conditions. We may ask you to calculate the weakest precondition or strongest postcondition.
    - expression given, asked to calculate hoare logic
- One question about Petri nets, because everyone loves those. Super simple net; we'll ask you to write a CTL formula that verifies the requirement given in plain text.
- One question about drawing the CFG of a simple program and based on this, some engineering tasks, e.g., assessing the number of tests, deriving equivalence classes, etc.
    - minimum number of tests required for branch coverage, JUSTIFY the answer
    - no marks if u don't justify

skip latest topics
security is NOT part of it
AI topic is NOT part of it