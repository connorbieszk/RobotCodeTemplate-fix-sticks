# Contributing

## Quick Links

 - [Preamble](#preamble)
 - [Code Format](#code-format)
    - [Style](#style)
    - [Comments](#comments)
 - [Commits](#commits)
    - [Individual Branches](#to-individual-branches)
    - [Main Branch](#to-the-main-branch)
 - [PRs and Issues](#prs-and-issues)
    - [Tags](#tags)
    - [Issues](#issues)
        - [Exception](#the-exception--robot-code-only-)
    - [PRs](#prs)
        - [Emergency PRs](#emergency-prs--robot-code-only-)
 - [Branches and Forks](#branches-and-forks)
 - [AI](#ai)

## Preamble
This document is a guide on how to properly contribute to the project.

It is designed to be a resource on what is expected from contributors and team members, depending on project context.

It is also meant to be a style guide, as the style code is written in matters. Contributors are asked to follow this style as closely as possible.

Certain parts of this document only pertain to robot code specifics and will be designated with the `[ Robot Code Only ]` label.

Failure to follow what is described here may result in:
- PRs being declined
- Fixes required before PRs can be merged
- **[For Team 3197 Members]:** A re-explanation of how we work together

## Code Format
Code should be formatted in accordance with this document and the [Google Java Style Guide](https://github.com/google/styleguide/blob/gh-pages/javaguide.md).

### Style
Highlighted sections of the Google Java Style Guide—these are mistakes often seen:

__Variables & Constants:__
 - Variables must have clear, useful names (avoid single-letter names in public methods)
 - Declare only **one** variable per line (e.g., `int a, b;` is not allowed)
 - Declare local variables close to where they are first used, not all at the top of a method
 - Use proper access modifiers (`private`, `protected`, `public`)—do not make everything `public`!
 - Only use `UPPER_SNAKE_CASE` for true constants (`static final` fields that are completely immutable)

__Naming:__
 - **UpperCamelCase** (Classes, Interfaces, Enums): `<ins>F</ins>irst<ins>S</ins>econd`
 - **lowerCamelCase** (Methods, Variables, Parameters): `<ins>f</ins>irst<ins>S</ins>econd`
 - **UPPER_SNAKE_CASE** (Constants): `FIRST_SECOND`
 - **lowercase** (Packages, no underscores): `frc.robot.subsystems`
 - **Acronyms:** Treat acronyms like normal words in camel case (e.g., `GyroIo` or `limelightId`, **not** `GyroIO` or `limelightID`)

__Formatting Rules:__
 - **Braces:** Always use curly braces `{}` for `if`, `else`, `for`, `while`, and `do` blocks—even for single-line statements
 - **Imports:** Never use wildcard imports (e.g., `import edu.wpi.first.wpilibj.*;`)
 - **Annotations:** Always include `@Override` whenever overriding or implementing a method

[Full Google Java Style Guide](https://github.com/google/styleguide/blob/gh-pages/javaguide.md)

### Comments
Every class, public/protected method, and complex piece of logic needs comments.

#### Javadocs (Classes/Methods)
Every visible class, interface, and every method must have a Javadoc comment (`/** ... */` ) placed directly above its declaration. This allows VSCode to show helpful tooltips when hovering over methods in other files.

- Start with a brief **summary fragment** (a noun or verb phrase, not a full sentence, ending with a period) describing **what** the class or method does (e.g., `Calculates the target flywheel velocity.`)
- Include block tags in the strict order: `@param`, `@return`, `@throws`, `@deprecated`
- Explain units (meters, radians, volts, etc.) in `@param` and `@return` descriptions when applicable
- Trivial getters, setters, and `@Override` methods do not need Javadocs unless their behavior isn't obvious
  - For `@Override` methods, the original method must have Javadoc comments, and it's expected behaviour must not be changed, in order to skip the comment

Example:
```java
/**
 * Calculates the target flywheel velocity based on distance to the speaker.
 *
 * @param distanceMeters distance from the robot to the target in meters
 * @return target flywheel speed in rotations per second (RPS)
 */
public double calculateShooterSpeed(double distanceMeters) {
  // ...
}
```

#### Inline Comments (Complex Logic)
Use single-line comments (`//`) inside methods to explain **why** complex logic is written a certain way, rather than just repeating what the code already says.

- Place the comment on the line directly above the code it explains
- Explain math formulas, state machine transitions, hardware quirks, or workarounds
- Do not comment obvious lines (e.g., `// Increment counter` above `counter++;`)

Example:
```java
// Apply a deadband to prevent joystick drift from moving the drivetrain
if (Math.abs(speed) < 0.05) {
  speed = 0.0;
}
```

## Commits

### To Individual Branches
Commit messages in individual branches need to be descriptive about what changes were made. This makes it so people viewing PRs, issues, and forks can quickly understand what you did and why.

Examples of good commit messages:
- `"Fixed the null return on getLeftMotorTemp() in SubsystemIoReal.java"`
- `"Added proper documentation for the new Climber subsystem"`

Examples of bad commit messages:
- `"Fixed Issue"`
- `"Added Docs"`

Due to how Git works, it is not easy to change commit messages in VSCode or GitHub. In the case of bad commit messages, you may be asked to explain each commit rather than being asked to redo the code or having the code thrown out, as commit messages do not reflect on code quality.

### To the Main Branch
Commits in the `main` branch reflect code on the robot. No code in the `main` branch is to be untested or unapproved.

Because of this, code added to the main repository must be made in a [fork](#branches-and-forks) and added via [PRs](#prs-and-issues).

## PRs and Issues
Pull Requests (PRs) are the **only** way code can be added to the main repository. Under no circumstances should code be committed directly into the `main` branch. PRs should come from issues.

Issues are the best way to track bugs, changes, or additions needed in the code. They describe what needs to change or be added without needing code already written.

### Tags
PRs and issues need labels to quickly identify the types of changes being made or requested. Multiple labels can be added to PRs and issues.

Labels we use:
 - **Enhancement** - New features are added
 - **Bug** - Issues are fixed
 - **Documentation** - No code is added, just explanation or documentation of code
 - **Emergency [ Robot Code Only ]** - Code written the week of or at a competition that needs to go on the robot ASAP

### Issues
Issues are the precursors to PRs, with one **major** exception. They describe an addition, change, or fix without needing code to be written. This makes tracking tasks much easier and allows non-programmers to more easily request changes or bug fixes.

#### The Exception [ Robot Code Only ]
Emergency code does not require an issue, unlike every other type of code.

### PRs
The proper format to create a PR is as follows:

```md
# {Title of PR}
A general description of the changes

## Changes
A more detailed description of changes

## Testing
A detailed description of what testing happened
```

#### Emergency PRs [ Robot Code Only ]
Emergency PRs designate code that needs to be put on the robot ASAP in order to properly compete. This may mean rapid subsystem changes, additions, or bugfixes that the robot needs before a match.

They do not need the level of testing that normal PRs require; **however**, they **must** be tested post-competition.

## Branches and Forks
When you begin to work on an issue, you must make a fork of the repository, then create a branch in that fork.

Branch names should be in the format of:
```text
{Label}/{Main-Idea}
```
*(Example: `bug/fix-climber-null-return` or `enhancement/add-auto-align` — avoid spaces in Git branch names)*

## AI
GenAI _can_ be used, however, the following conditions must be met:
 - AI does not write the majority of the code in any commit
 - Code written by an AI must be understood, and reviewed, by the author of the PR.
 - Any code that is written by AI must have a single line comment, and must include the model
```java
// Method was written by Gemini 4 Neon
/**
 * Calculates the target flywheel velocity based on distance to the speaker.
 *
 * @param distanceMeters distance from the robot to the target in meters
 * @return target flywheel speed in rotations per second (RPS)
 */
public double calculateShooterSpeed(double distanceMeters) {
  // ...
}
```
```java
// Apply a deadband to prevent joystick drift from moving the drivetrain
if (Math.abs(speed) < 0.05) { // This if statement was written by ChatGPT Astra
  speed = 0.0;
}

```
 - Documentation __must__ be written by hand
   - Documentation can be refactored by a model, but must also have the disclaimer
      - An example can be found at the bottom of this document
 - AI can be used to help search documentation and other code
   - When AI assists in explaining, or finding documentation, but code is written by hand still, no disclaimer is required

> Disclaimer: This document was written by a person (@connorb923), but was refactored by a LLM (Gemini 4 Neon) to fix errors/improve clarity.
