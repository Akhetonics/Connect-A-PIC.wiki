# Contribution Guidelines for Connect-A-PIC

Thank you for considering contributing to Connect-A-PIC! We're excited to welcome new ideas and improvements from the community. To ensure a smooth collaboration process, please follow these guidelines.

## Workflow and Branching Strategy

- **Branches:** Our project uses a `main`, `develop`, and feature branch model (`feature/myfeature`). Currently, `main` and feature branches are most actively used. `develop` branch exists but is less frequently used at this stage.
- **Feature Branches:** Please base your work on feature branches (`feature/your-feature-name`) branched off `main`. Once completed, submit a pull request (PR) to merge back into `main`.
- **Pull Requests:** Ensure your PRs are detailed, explaining the changes made and any specific considerations or instructions needed for testing.

## Testing and Coverage

- **Unit Testing:** We use xUnit and GoDotTest for unit testing and have a spellcheck in place. All contributions should pass existing tests, and new features should include corresponding tests to maintain or improve our current coverage levels (59% unit test coverage and 30% branch coverage).
- **GoDot Tests:** While GoDot tests must be run as a whole and cannot be selectively executed, their use is encouraged for appropriate test scenarios. Efforts to improve this aspect are welcome.
- **Test Coverage:** Strive to improve or at least maintain current test coverage levels. While not every scenario can be covered, significant features and functionality should include tests.

## Architecture and Coding Standards

- **Clean Architecture:** Adherence to clean architecture principles is crucial. We use the Model-View-ViewModel (MVVM) pattern to separate the model from the Godot engine and ensure a clean separation of concerns.
- **FileDataAccessor and CAP-DataAccess:** Utilize the FileDataAccessor CAP-DataAccess project for abstracting file storage and reading operations. This helps in maintaining separation from the hard drive's direct access.
- **Small Files Principle:** Aim for smaller, more manageable files instead of large monoliths. This approach helps in maintaining code clarity and adherence to the separation of concerns principle.
- **Threading:** Use `Task.Run` for threading but ensure that threads have their own classes and are used with caution. Always return to the main thread upon completion.
- **View and ViewModel Separation:** The View should remain unknown in the ViewModel to maintain abstraction. This separation is crucial for the MVVM architecture.
- **Undoable Actions:** Actions that need to be undoable (e.g., using Ctrl+Z) must be implemented using the command pattern. This ensures that any action affecting components in the grid can be reversed as needed.
- **Naming Variables** name your variables, classes and methods properly so that they precisely describe what they do.

## Final Notes

- **Code Reviews:** All contributions will go through a code review process. Feedback is aimed at ensuring high-quality and consistent codebase. Be open to suggestions and willing to make requested adjustments.
- **Communication:** If you have questions or need clarification on tasks, don't hesitate to open a discussion or ask in your pull request. Collaboration and communication are key to a successful project.

Thank you for contributing to Connect-A-PIC. Your efforts are greatly appreciated and contribute to the continuous improvement of this project. Together, we can build something amazing!

