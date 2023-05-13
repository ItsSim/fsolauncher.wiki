This page is dedicated to ensuring smooth cross-platform code contributions, even if you don't have access to a Mac for testing purposes (which is the case for most people). By using the pull request workflow, you can be somewhat confident that the app works as intended across multiple platforms.

## Pull Request Workflow for macOS Compatibility

If you can't test the app on a Mac, the pull request workflow is a practical way to ensure compatibility. Here's a step-by-step guide:

1. **Fork the repository**: Fork the main repository to create a copy on your GitHub account.
2. **Create a feature branch**: On your forked repository, create a new branch for the specific feature or bugfix you are working on.
3. **Make the changes**: Implement your changes in the new branch. As long as your changes do not deal with platform-specific functionality, it is unlikely that they will cause compatibility issues.
4. **Commit and push**: Commit your changes to the feature branch and push the branch to your forked repository.
5. **Open a pull request**: Create a pull request from your feature branch to the main repository's development branch. Once created, the pull request workflow will run (via GitHub Actions) and will make sure that your code is buildable, passes the linter, and it at least boots on every supported platform.
6. **Request a review**: If you are not sure if your changes will work on macOS, ask a team member with access to a Mac to review your pull request and test the app on their machine.
7. **Incorporate feedback**: If there are any issues or suggestions, incorporate them into your code and update the pull request.
8. **Merge the changes**: Once the reviewer approves the pull request and confirms the app works as expected on macOS, the changes can be merged into the main repository's development branch.

By following this workflow, you can ensure your changes are compatible with macOS, even if you don't have direct access to a Mac.

## General Guidelines for Cross-Platform Compatibility

To minimize compatibility issues across different operating systems, consider the following guidelines when making changes:

- Avoid using platform-specific APIs or libraries, unless absolutely necessary. If you must use them, make sure to provide fallbacks or alternatives for other platforms.
- Use widely supported Node.js modules and APIs, which are designed to work across platforms.
- Test your changes on the platforms you have access to, and rely on the pull request workflow to confirm compatibility on the remaining platforms. If after this there is still doubt, work with a maintainer to test further.
- Follow established best practices and conventions in your code, as these often help ensure cross-platform compatibility.

By following these guidelines and using the pull request workflow, you can be confident that the app will run smoothly on macOS and other platforms.