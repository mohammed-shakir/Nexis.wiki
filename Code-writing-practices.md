# Code writing practices

This page explains the best code writing practice when working on this project.

This document outlines the best coding practices for the Nexis Flutter project to ensure consistent code quality, maintainability, and readability. All contributors must follow these guidelines while working on the project.

## Project Structure
Organize your project files in a clear and logical structure. The recommended structure for a Flutter project is as follows:
* Place the main entry point of the app, main.dart, in the root of the project.
* Use the pubspec.yaml file to manage the app's dependencies, metadata, and assets.
* Organize your app's main screens and pages inside the pages directory. For each page, create a separate Dart file and give it a descriptive name.
* Store reusable components and lower-level widgets in the widgets directory. Group related widgets into subdirectories, if necessary.
* Place all the source files, such as models, services, and utilities, inside the src directory. Use a hierarchical structure to organize files based on their functionality and purpose.
* Store all theme-related files, such as colors, typography, and custom themes, inside the theme directory.

## Consistent Naming Conventions
Following consistent naming conventions is crucial for maintaining a clean and easy-to-understand codebase. Follow the Dart naming conventions as specified in the [Dart Style Guide](https://dart.dev/guides/language/effective-dart/style).

* Use lowerCamelCase for variable, parameter, and function names.
* Use UpperCamelCase for type names (classes, enums, typedefs).
* Use lowercase_with_underscores for file names.
* Use SCREAMING_CAPS for constant names.
* Use clear, descriptive, and concise names for variables, functions, and classes.
* Avoid abbreviations unless they are widely accepted.
* Use all lowercase letters for package and directory names.
* Use descriptive names for variables, functions, and classes to convey their purpose clearly.

Examples:
* Use PascalCase for class and enum names:
```
class UserProfile {}
enum Status { active, inactive }
```
* Use camelCase for variable, method, and function names:
```
void fetchData() {}
final userName = 'John Doe';
```
* Use snake_case for file names:
```
user_profile.dart
```
* Write descriptive names for variables, functions, and classes:
```
// Class with a descriptive name
class AuthenticationService {
  // Method with a descriptive name
  Future<User> authenticateUser(String email, String password) async {
    // ...
  }
}
```

## Comments and Documentation
To make your code more understandable and maintainable, always document your code with comments and docstrings.
* Write descriptive comments for complex or non-obvious code sections.
* Don't write excessive comments, only write comments where the code is not self-explanatory, so that someone that is working on this project should have a general understanding of what that snippet of code does.
* Keep comments and documentation up-to-date when modifying the code.

## Code Formatting and Style
To maintain a consistent and clean code style, follow these guidelines:
* Use the flutter plugin in vscode to automatically format your code according to the [Dart Style Guide](https://dart.dev/guides/language/effective-dart/style).
* Use trailing commas for better code formatting, especially for long lists and widget trees.
* Limit the line length so that a line of code is not absurdly long.

Examples:
* Make the code easy too read:
```
// Using trailing commas for improved readability
Widget build(BuildContext context) {
  return Column(
    children: [
      Text('Hello, World!'),
      SizedBox(height: 10),
      Text('Welcome to Nexis!'),
    ],
  );
}
```

## Modularization
Creating modular code is essential for building maintainable and scalable applications. Consider the following tips to improve modularity:
* Break down large and complex classes or functions into smaller, more manageable pieces.
* Use a single responsibility principle, ensuring each function or class has only one responsibility.
* Group related functionality into cohesive modules, organized by directories.

## Dependency Management
To manage the app's dependencies effectively, follow these guidelines:
* Use the pubspec.yaml file to manage dependencies.
* Always specify dependency versions to avoid breaking changes and ensure reproducible builds.
* Regularly update dependencies to the latest stable versions.
* Avoid using deprecated or unmaintained packages.

## Version Control
Version control is essential for managing code changes and collaborating with other team members. Follow these best practices when working with Git and GitHub:
* Make sure to commit often, so that you don't lose any code.
* Don't make big pushes to branches, this will make it more difficult to review your code and understand it, so try to keep your pull requests pretty small (its average :'(   ).
* Write clear and descriptive commit messages.

## Testing
Testing is crucial for ensuring the reliability and stability of your app. Follow these guidelines when writing tests:
* Test your code thoroughly before you push it, make sure that everything works as it's supposed to. This also means testing other parts of the code that your code might affect.
* Aim for high test coverage to catch bugs early and ensure your app works as expected.
* Use the built-in debug tool in vscode, this is a very helpful yet underrated tool that I think many developers don't use. This way, you will catch bugs before they end up in production :).

## Performance and Optimization
To ensure the app performs well and provides a smooth user experience, follow these best practices:
* Prefer const constructors for widgets and other objects when possible to avoid unnecessary object creation, this will help with performance.
* Minimize the use of global variables and singletons to reduce memory usage and improve modularity.

## Error Handling
Proper error handling is crucial for building robust and reliable applications. Follow these guidelines when handling errors:
* Gracefully handle errors and exceptions, ensuring the app remains stable in case of unexpected issues.
* Use appropriate error handling techniques, such as try-catch blocks, and display user-friendly error messages.
* Use custom exception classes to provide more context and better error reporting.
* Log errors and exceptions to help with debugging and troubleshooting.

Examples:
* Use try/catch blocks to handle exceptions and prevent crashes:
```
try {
  int result = divide(4, 0);
} catch (e) {
  print('Error: $e');
}
```

## Code Reusability
Writing reusable code can improve the app's maintainability and reduce the overall development time. Consider these tips to promote code reusability:
* Write reusable code by creating utility classes and functions for common tasks.
* Reuse widgets for common UI elements, such as buttons, input fields, and headers, don't create new ones if they already exist.
* Avoid duplicating code by extracting it into separate functions or classes.

## Threading and Asynchrony
Managing threading and asynchrony is essential for building responsive and efficient apps. Follow these guidelines when working with asynchronous code:
* Use asynchronous programming techniques, such as async, await, and Future, to perform time-consuming tasks without blocking the UI.
* Avoid using async and await inside the build method, as it can lead to performance issues and unexpected behavior.

Examples:
* Use async/await and Future to handle asynchronous operations without blocking the UI thread:
```
Future<void> fetchData() async {
  final response = await http.get(url);
  // ...
}
```

Following these best practices will help ensure that the project is well-organized, maintainable, and of high quality. By adhering to these guidelines, all contributors will be able to collaborate effectively and create a successful application.