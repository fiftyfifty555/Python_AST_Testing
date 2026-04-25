# Python_AST_Testing
AST-tests for practical course


## Description

This repository contains a reusable structure for automated testing of Python lab assignments.

The project combines regular functional tests with static source code analysis using Python's built-in `ast` module. This allows checking not only whether a solution produces correct output, but also whether it follows specific implementation restrictions.

The framework can be adapted for different programming tasks and is not tied to one particular function.

## Features

- Functional testing with `pytest`
- Source code analysis with `ast`
- Validation of imports
- Detection of forbidden functions and constructions
- Checking code structure requirements
- Support for educational programming assignments
- Docker-based isolated test environment
- Style checking with `flake8`

## What Can Be Checked

The test system can verify:

- correctness of function output;
- handling of edge cases;
- absence of forbidden imports;
- absence of prohibited built-in functions;
- absence of specific syntax constructions;
- compliance with task-specific restrictions;
- basic code style requirements.

## Project Structure

```text
Python_AST_Autotests/
├── main.py              # student solution or task implementation
├── test_main.py         # pytest tests and AST checks
├── requirements.txt     # project dependencies
├── Dockerfile           # Docker environment
├── setup.cfg            # linting configuration
└── README.md
