# Overview
The backlog serves as a scratchpad for ideas. To improve its readability it has been divided into a few categories. Once the ideas get materialized as 'issues' they shall be removed from here.

## Refactor
This section spots solutions to be reworked. Just to make things better or more flexible.

1. The names of the signals as well as other properties are stored with every signal's instance. They could be grouped so as to reduce the memory usage. Two solutions were discussed:
  * A separate container for every signal (makes merging more difficult)
  * A pointer to a signal descriptor goes with every signal [Planned for v3.0.1]

2. Exception handling code is duplicated for vcdMaker and vcdMerge. It shall be common. [Planned for v3.0.1]

3. Warnings could be enumerated so as it would be easier to refer to them in the user manual.

4. Parsing sources could be parallel (let's use C++ enhancements). It leads to another problem: synchronizing the output information on the standard output.

## Quality
Quality related item and actions.

1. Unit tests are needed. The UT framework needs to be selected (e.g. Catch) and applied. [Planned for v3.0.1]

2. Functional tests. Python scripts shall be updated. See the [proposal](https://github.com/WojciechRynczuk/vcdMaker/wiki/New-comparison-tests). [Planned for v3.0.1]

3. Ctest usage. Unit tests as well as functional tests to be executed by ctest(cmake). [Planned for v3.0.1]

4. Code documentation. Let's create some diagrams using PlantUML. [Planned for v3.0.1]

5. Independent Doxygen documentation. E.g. use markdown as in Eigen.

6. Static Analysis. E.g. Scan Coverity. [Planned for v3.0.1]

## New features
The future of the vcdMaker!

## Updates
Items required to be done before creating a new release.