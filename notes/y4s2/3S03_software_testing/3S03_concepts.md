# 3S03 Concepts

## intro and basic concepts

no single classification/taxonomy for testing exists - so we study everything

testing shouldn't be exhaustive

important question: what is the ideal level of testing, considering the tradeoffs (development time, coverage, ect.)

### what is software testing

- Testing consists of evaluating software in order to derive an estimate of whether or not it meets some criteria

- "program testing can be used to show the presence of bugs, but never to show their absence" - Dijkstra

- testing is an estimate of whether your system meets some property

### proper analysis of software can bring huge benefits

- Ariane 5 disaster
    - $400m cost
    - inertial reference system is kept running
    - horizontal bias was measured as 64 bit float and converted to 16 bit signed int
    - ariane 4 tests always fit into that int
    - ariane 5 had different trajectory
        - exception was thrown with nothing to catch it
        - sri crashes
        - all computers crash
- mars climate orbiter
    - craft when into lower altitude than expected
    - craft burned due to atmospheric friction
    - small forces produced a file in imperial units used by another team that works in metric
    - lander had leg sensors that sent spurious signals and control software shut down thrusters too early

### testing types

- **dynamic** - executing code
- **static** - testing without executing

- **functional testing** - checks whether the program provides some specific functionality
- **non-functional testing** - assesses the program for something other than the functionality provided

- **acceptance testing** - evaluating a software system to ensure it meets the specified business requirements and user needs before it is released
    - designed by domain experts
    - often performed by potential users

- **smoke testing** - tests to check basic functionality, ensure major features work as expected

- **regression testing** - re-running previous tests to ensure software still performs as expected

### visibility

- **black-box testing** - testing without any knowledge of software implementation
- **grey-box testing** - testing that exploits knowledge of the system to design tests
- **white-box testing** - testing that systematically exploits knowledge of the system to design tests

### consequences

`... fault ---activation--> error ---propagation--> failure ---causation--> fault ...`

- **fault** - stable property of program, can cause an error
- **error** - bad state of a running program, can lead to a failure
- **failure** - software does something *observably* bad

### what to test

- **unit testing** - testing smallest meaningful part (unit) of code
    - precise, can be created by the programmer of the underlying code
- **system testing** - testing the system as a whole
    - can find faults with respects to design intent
    - can test functional and non-functional requirements
    - helps understand non-explicit requirements
    - can be done by a specialist team
    - imprecise
- **integration testing** - different parts of the application are tested as a combined entity
    - approaches: big bang (everything together), top-down (test from entry points, integrated progressively) bottom-up (progressively integrated and tested from the most elementary parts)
    - can test interactions unit tests can't
    - easier to control and track than a system test
    - knowledge of components and intent can help

## testing techniques and lifecycle models

### testing techniques

- **Exploratory Testing** - Simultaneous learning, test design, and test execution
- **Specification-based Testing** - Testing software against all the explicit claims made about it in the specification
- **Model-based Testing** - Using models of expected behavior to produce test-case specifications that can reveal discrepancies between actual program behavior and the model

- **Fuzz Testing** - Testing by feeding in random inputs until the program crashes or violates assertions
- **Partition Testing** - Testing by partitioning the input domain (based on their significance for the program) and selecting input values from those partitions
- **Boundary Testing** - Testing by choosing inputs that are on semantically significant boundaries

- **Coverage-based testing** - Testing until some measure of coverage reaches a pre-agreed target
    - **Statement coverage** - White box testing technique that ensures that all the statements of the source code are executed at least once
    - **Branch coverage** (decision coverage) - White box testing technique that ensures each branch (equivalently, each decision) is executed at least once during testing
    - **Condition coverage** - (predicate coverage) - White box testing technique that ensures each condition is executed to both True and False evaluations
        - **Combinatorial Coverage** - A test suite achieves combinatorial coverage if it results in all the conditions in each branching instruction being tried in all combinations of truth values
    - **Path coverage** - White box testing technique that ensures each linearly independent path in the control graph is executed

- **MC/DC** (modified condition/decision coverage)
    - 100% branch and condition coverage
    - each entry/exit is exercised
    - each condition affects behavior independently

- **Fault Injection** - Testing by deliberately introducing faults into the software

### formal treatment of equivalence partitioning

## reviews and evaluating testing methods

## static analysis

### code quality analysis

- **code quality analysis** - automated checking of source code for patterns that are often indicators of errors
    - compiler warnings - valid/deprecated code that is often a mistake, warning issued on compilation
        - compilers don't implement every warning to stay efficient
    - linters - static analyzer that checks code
        - can produce lots of output, sometimes warning about something intended, leads to human issues of ignoring warnings
        
