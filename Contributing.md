# Contributing to Async.Locks

We welcome and appreciate contributions from the community! Your involvement helps improve `Async.Locks` and makes it a valuable resource for .NET developers. This page provides guidelines and instructions for contributing to the project.

## Introduction

Contributing to `Async.Locks` can take many forms, including reporting bugs, suggesting features, improving documentation, or submitting code changes. Whether you're a seasoned developer or just getting started with open source, your contributions are valuable and make a difference.

## How to Contribute

Here's a step-by-step guide to contributing to `Async.Locks`:

1.  **Fork the Repository:**
    * Go to the [Async.Locks GitHub repository](https://github.com/yourusername/Async.Locks).
    * Click the "Fork" button in the top right corner.
    * This creates a copy of the repository in your GitHub account.

2.  **Clone Your Fork:**
    * Open a terminal or command prompt.
    * Navigate to the directory where you want to clone the repository.
    * Run the following command, replacing `yourusername` with your GitHub username:

        ```bash
        git clone [https://github.com/yourusername/Async.Locks.git](https://github.com/yourusername/Async.Locks.git)
        ```

3.  **Create a Branch:**
    * Navigate to the cloned repository directory.
    * Create a new branch for your changes:

        ```bash
        git checkout -b feature/your-feature-name
        ```

    * Or for bug fixes:

        ```bash
        git checkout -b fix/your-bug-fix-name
        ```

4.  **Make Your Changes:**
    * Implement your feature or bug fix.
    * Follow the [Guidelines](#guidelines) below.

5.  **Commit Your Changes:**
    * Add your changes:

        ```bash
        git add .
        ```

    * Commit your changes with a descriptive message:

        ```bash
        git commit -m "Add your feature or fix"
        ```

6.  **Push Your Changes:**
    * Push your changes to your fork:

        ```bash
        git push origin feature/your-feature-name
        ```

7.  **Submit a Pull Request (PR):**
    * Go to your fork on GitHub.
    * Click the "New Pull Request" button.
    * Ensure the base repository is `yourusername/Async.Locks` and the compare branch is your feature branch.
    * Add a descriptive title and detailed description of your changes.
    * Click "Create Pull Request".

## Guidelines

* **Coding Standards:**
    * Follow the existing coding style and conventions used in the project.
    * Write clean, readable, and well-documented code.
    * Adhere to .NET coding standards.
* **Commit Messages:**
    * Use clear and concise commit messages.
    * Follow the [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/) specification.
    * Example: `feat: Add support for custom queue strategies` or `fix: Handle timeout exceptions correctly`.
* **Documentation:**
    * Update the documentation to reflect your changes.
    * Provide clear and concise explanations.
    * Include code examples where applicable.
* **Testing:**
    * Write unit and integration tests to cover your changes.
    * Ensure all tests pass before submitting a PR.

## Issue Reporting

If you encounter a bug or have a feature request, please file an issue on GitHub:

1.  **Go to the [Issues](https://github.com/yourusername/Async.Locks/issues) page.**
2.  **Click "New issue".**
3.  **Choose a template:**
    * **Bug Report:** Use this template to report a bug.
    * **Feature Request:** Use this template to suggest a new feature.
4.  **Fill out the template with as much detail as possible.**
5.  **Click "Submit new issue".**

## Testing Contributions

Before submitting a PR, ensure your changes pass all tests and add new tests as necessary:

1.  **Build the project.**
2.  **Run the tests:**
    * In Visual Studio, use the Test Explorer.
    * From the command line, use `dotnet test`.
3.  **Add new tests:**
    * Write unit and integration tests to cover your changes.
    * Follow the existing testing conventions.
4.  **Ensure all tests pass.**

## Code of Conduct

Please review and adhere to the project's [Code of Conduct](CODE_OF_CONDUCT.md) to ensure a respectful and inclusive environment for all contributors.

## Resources

* **GitHub Issues:** [https://github.com/yourusername/Async.Locks/issues](https://github.com/yourusername/Async.Locks/issues)
* **GitHub Pull Requests:** [https://github.com/yourusername/Async.Locks/pulls](https://github.com/yourusername/Async.Locks/pulls)
* **API Reference:** [Link to API Reference]
* **Documentation:** [Link to Wiki Home]

Thank you for contributing to `Async.Locks`! Your efforts help make this project better for everyone.