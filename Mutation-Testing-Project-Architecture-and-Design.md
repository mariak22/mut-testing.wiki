This document provides a description of the technical design for a mutation testing project. This document’s primary purpose is to describe the technical vision for how mutation testing and evaluation of mutation testing techniques work. This document provides an architectural overview of the system to depict different aspects of the system and a detailed definition of the software components.

## Software architecture
The major software components are the mutator and the mutation analyzer. The mutator component takes mutation operator, path to source code to modify as input and the path to the corresponding test file. The mutator then applies the necessary mutations to the source and generates the mutant code in a target package. The mutator then runs the given unit tests against the mutated code to generate a test output in the location where the mutated code exists.
The mutation analyzer component parses the test output to generate a mutation score. This process is repeated for various mutation operators.

![Picture1](https://user-images.githubusercontent.com/104254126/171269492-dbc2b8e9-906c-4109-b979-7bca737b5d0c.jpg)

## Alternate design
Pre-create mutations in source file: Another way of approaching mutation testing is instead of dynamically changing the source file is to potentially create a source file that contains the original and various branches of mutant code. Specific branches of the mutant code can be tested with the help of environment variables.

## Pros
1.	All mutations for various supported operations are pre-created so execution time is much faster than dynamically mutating source files on the fly
## Cons
1.	Lacks readability
2.	Not maintainable. One small change to the logic necessitates a wider refactor across all mutation variants

## Mutator component interface
```
Main () {
    Mutator m = new Mutator (“/src/abcd.txt”, “/tst/abcd_test.txt”, ARITH);
    String mut_code_test_report = m.mutate();
    MutationsAnalyzer.analyze(mut_code_test_report);
}
```

This interface contains functions that mutate the source code with specific operation types, such as arithmetic operators, conditional operators, and loop expressions.

```
public interface MutatorOp {
    // mutates code with arithmetic operators for example a + b -> a - b
    public void arithmeticOperatorMutator();

    // mutates code with conditional operators for example  ==  -> !=
    public void logicalExpressionMutator();

    // mutates code with loop expressions
    public void loopExpressionMutator();
}
```

Valid supported mutation operations.

```
public enum MutantOperation {
    ARITH,
    LOGICAL,
    LOOP
}
```

Mutator class that represents the mutator component where the class variables are the paths to the source code, test suite and the mutant operation to be applied

```
public class Mutator implements MutatorOp {
    String src_path;
    String test_path;
    MutantOperation mo;

    public Mutator(src, tst, mutantOp) {
        ….
    }

    // Mutates src file with mutantOp and
    // generates mutated src file. Runs the test against
    // mutated code to generate test output.
    // Returns the location of the test report.
    public String mutate();
}
```

Mutation analyzer is the component responsible for calculating the score based on the number of mutants. The goal is to achieve a high mutation score.

```
public class MutationsAnalyzer {
    public static void analyze(String test_res_file_path) {
        // Generate mutation score on mutants killed/survived
        // Output written to console.
    }
}
```

## Coding Guidelines
1.	Every class file has comments (class docs) describing functionality of the file, design and expected outcomes
2.	Column limit in code does not exist 80 characters
3.	Use descriptive and appropriate names for identifiers (variables, method names, class names, constants, etc)
4.	Class names start with an upper case letter
5.	Variable names start with a lower case letter
6.	Method names start with a lower case letter
7.	Multi-word identifiers are internally capitalized
8.	Do not use hyphens or underscores to separate multi-word identifiers (except for constants, which have all upper case letters)

## Process description
### Risk Assessment
1. Unpredictable complexity while parsing src file to generate mutations
    -  Likelihood: medium
    -  Impact: high
2. Design flaws during implementation
    - Likelihood: medium
    - Impact: high
3. Individually performing project with less brainstorming ability
    - Likelihood: medium
    - Impact: low
4. Peer review of source code for implementation and positive feedback loop
    - Likelihood: medium
    - Impact: high
5. Time management with schedule
    - Likelihood: medium
    - Impact: low

### Project schedule
1. *Milestone 1*: Bootstrap src file with mutation operators and create skeleton implementation of Mutator class
2. *Milestone 2*: src file mutation logic implementation and generation
3. *Milestone 3*: Run tests against mutated src file and generate test report
4. *Milestone 4*: Implementation of mutation analyzer and output mutation score

## Test plan & bugs
### Unit Test
1. Test pre-validation steps for Mutator class
    - Valid src file, test file and mutation operation
2. Diff match mutated src file with an expected mutated file
3. Assert mutator always produces a src file in the target directory
4. Assert pre-validation steps for Mutant Analyzer
    - Valid test report file
5. Assert mutation score with expected mutation score for a mutated src file

### Integration Test
1. End to end test with a given src, tst and mutation operation resulting in a mutation score output from the mutation analyzer which is asserted with an expected mutation score

### Usability Test
1. Identify 2 different groups of people that can use the mutation framework based on a README
2. Measure the time taken to perform the full test from a given users src file to generating a mutation score
3. Optimize #2 to be comparable between both groups
