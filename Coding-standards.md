
## Source File Structure

- **File Naming**: Name source files to reflect the top-level class they contain. The file name must match the class name and have a `.java` extension.
- **Encoding**: Use UTF-8 encoding for all Java source files.
- **Indentation**: Use spaces for indentation, with a standard indent size of 4 spaces. Do not use tabs.
- **Line Length**: Limit lines to a maximum of 100 characters to ensure code readability across various environments.
- **Whitespace**: Use whitespace judiciously to separate logical blocks of code for readability.

## Naming Conventions according to [Java naming conventions](https://www.oracle.com/java/technologies/javase/codeconventions-namingconventions.html)

## Code Organization

- **Class Structure**: Organize class members in the following order: static fields, instance fields, constructors, methods. Group methods logically rather than strictly by visibility.
- **Access Modifiers**: Use the least permissive access level necessary for class members. Prefer `private` over `public` unless there's a clear need for broader access.
- **Static Members**: Access static members using the class name, not an instance reference.

## Coding Practices

- **Brace Style**: Use the "K&R" style where opening braces are on the same line as the method or control statement and closing braces align vertically with the opening statement.
- **Null Checks**: Prefer Optional or similar mechanisms over returning null from methods.
- **Exception Handling**: Catch only those exceptions that can be handled meaningfully. 
- **Specific Exceptions**: Use specific types of exceptions rather than generic `Exception`.

## Comments and Documentation

- **Use Javadoc**: Document all public classes and methods with Javadoc, including a description of the purpose, parameters, return values, and any exceptions thrown.
- **Inline Comments are forbidden**: All documentation should be prepared out of the executed code to explain "why" behind non-obvious logic, not "what" the code is doing.

## Version Control and branching strategy

- **Commit Messages**: Write clear, concise commit messages that explain the "why" behind the change, not just "what" was changed. How to name git commits: https://cbea.ms/git-commit/

## Testing

- **Unit Tests**: Write unit tests for all new code and bug fixes. Strive for comprehensive coverage but focus on testing the behavior rather than implementation details.
- **Optional testing**: Classes and methods with prevailing foreign logic (from imported libraries etc.) can be omitted.

## Continuous Integration

- **Code Analysis Tools**: Integrate static code analysis tools into the build process to automatically enforce these standards where possible.

## Enforcement

- **Code Reviews**: Enforce these standards through diligent code [Code Review Standards](/Documentation/Code Review Standards).

