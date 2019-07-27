# Coding Guidelines

The following is an exhaustive set of rules that we need to respect in order to code effectively.

## 1. One branch = One development 

Every single developments that we make to the app has to be on a separate branch.

The name of the branch should be **understandable** and the type of development should be specified in the name of the branch as follow: `type_of_branch/module_name/development_name`

For example we could have:

`feature/player/play_button`
`feature/modula/drag_and_drop`
`bugfix/play_queue_does_not_automatically_update`

## 2. Tests are mandatory

Every single developments committed to the `master` branch has to be paired with the corresponding set of tests.

Tests can either be **Unit Test** or **Instrumented Tests** depending on the situations.

Test has to be exhaustive. In other words, they need to cover every possibilities.

**JUnit** and **Espresso** are our dedicated test libraries.

## 3. Comment a line, save a life

**Comment as much as possible.**

To comment a line use: `// Line comment`

To comment several lines use: `/* Block comment */`

Comments should be:
- Short and concise
- Provide value
- Warning or amplification of importance
- Clarify code

I **highly** recommend watching [this video](https://youtu.be/ZpFwlwt7PNo) about good comment practice.

## 4. Quality assessment (QA)

Before merging a pull request into the master branch, the code has to go through a **quality assessment (QA)** process.

The code will have to:
- Pass a batch of non regression test
- **Code review** and validation from another member of the team

*Note: The QA process regarding the non regression tests, build tests and code smells audit could be automated.*

## 5. Naming convention

Anything added to the code has to be properly named.

For the sake of  consistency across the app, we will observe the following conventions:


|   Element   |            Convention             |            Examples             |
|    :---:    |              :---:                |             :---:               |
| Class       | Pascal case                       | `MyClassName` , `MainActivity`  |
| Function    | Camel case                        | `myFunctionName` , `getCancer`  |
| Variable    | Camel case                        | `myVariableName` , `songTitle`  |
| Constant    | Uppercase separated by underscore | `MAX_COUNT` , `FILE_KEY`        |

For an exhaustive explanation about naming convention, see the [Kotlin documentation](https://kotlinlang.org/docs/reference/coding-conventions.html).
