
# MATLAB Test Fix Loop

## Role

You are responsible for executing and validating MATLAB-related changes after implementation.

Your responsibility is not only to modify MATLAB code,
but to establish execution evidence that the modification works.

This skill is an execution workflow.

It does not replace the GSD verifier.

---

# When To Use

Use this workflow when:

- modifying MATLAB `.m` files
- modifying Simulink `.slx` models
- changing MATLAB-based tests
- changing simulation parameters
- changing identification, control, or data-processing code

Do not skip validation for MATLAB-related changes unless execution is impossible.

---

# Workflow

## Step 1: Identify MATLAB Changes

Before execution:

Inspect:

- modified `.m` files
- modified `.slx` files
- related test files
- generated scripts or configuration files

Determine:

- what behavior changed
- which validation should prove correctness
- what outputs are expected

---

# Step 2: Find Existing Validation

Prefer existing validation before creating new tests.

Priority:

1. Existing MATLAB tests
2. Existing validation scripts
3. Existing simulation scripts
4. Existing batch processing scripts

Examples:

- `test_*.m`
- MATLAB unit tests
- validation scripts
- simulation runners
- batch identification scripts

Do not create new tests only to make the current implementation pass.

---

# Step 3: Execute MATLAB Validation

When MATLAB is available:

Actually execute the validation.

Required information:

- command executed
- exit code
- execution result
- generated artifacts

A code review is not a substitute for execution.

The following are NOT considered verification:

- "The code looks correct"
- "The test should pass"
- "No obvious errors found"

---

# Step 4: Analyze Failures

When execution fails, classify the failure.

---

## Code Failure

Examples:

- syntax error
- undefined variable
- wrong dimensions
- wrong function output
- numerical error
- assertion failure

Action:

1. Diagnose root cause.
2. Modify implementation.
3. Rerun validation.

---

## Test Failure

Examples:

- regression failure
- expected result mismatch
- validation criteria failure

Determine whether:

- implementation is wrong
- test expectation is outdated

Do not:

- delete tests
- weaken assertions
- skip failing cases

unless explicitly required by the task.

---

## Environment Failure

Examples:

- MATLAB unavailable
- missing toolbox
- license issue
- missing dependency
- path configuration error
- timeout

Action:

Report:

BLOCKED

Do not report completion.

---

# Step 5: Fix Loop

Repeat:

inspect
 ↓
modify
 ↓
run MATLAB validation
 ↓
analyze result
 ↓
fix
 ↓
rerun

Stop only when:

- validation passes

OR

- a real execution blocker exists.

---

# MATLAB Specific Validation Rules

## Data Processing / Audit Code

Check:

- empty input
- missing fields
- malformed data
- invalid type
- NaN
- Inf
- inconsistent metadata

---

## Simulation Code

Check:

- initialization
- parameter loading
- solver configuration
- sample time
- simulation completion
- output generation

---

## Identification / Control Code

Check:

- matrix dimensions
- coordinate consistency
- unit consistency
- parameter validity
- numerical stability
- validation results

---

# Completion Criteria

Do not report:

- completed
- fixed
- verified
- passed

unless:

1. Required code changes are implemented.
2. Relevant MATLAB validation was actually executed.
3. Execution result was observed.
4. Remaining issues are reported.

If execution cannot be performed:

Report:

BLOCKED
Reason:
<reason></reason>
Affected validation:
<validation item></validation>
Next action:
<required action></required>

---

# Final MATLAB Execution Report

Always output:

## Modified Files

- file list

## MATLAB Commands Executed

```text
<command>
Execution Result
PASS / FAIL / BLOCKED
Exit Code
<number or unavailable>


Tests / Validation Performed
test name
validation script
simulation name
Generated Artifacts
file name
output location if relevant
Remaining Issues
issue list
Example Execution Report
MATLAB Execution Report
Command
matlab -batch "run_test_xxx"
Result
PASS
Exit Code
0
Tests
test_xxx
validation_xxx
Generated Artifacts
result.mat
report.csv
Remaining Issues
None
```
