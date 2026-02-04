# 3S03 Concepts

## intro and basic concepts

no single classification/taxonomy for testing exists - so we study everything

testing shouldn't be exhaustive

important question: what is the ideal level of testing, considering the tradeoffs (development time, coverage, ect.)

### what is software testing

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

