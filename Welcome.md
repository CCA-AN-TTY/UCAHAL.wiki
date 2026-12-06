# Welcome to the UCAHAL™ Wiki!

This wiki serves as a comprehensive guide for anyone wishing to contribute to the UCAHAL™ (Universal Cross-Arch Hardware Abstraction Layer). Our goal is to make OS development accessible and standardized.

## **The Basics: Coding Style**

To maintain readability and consistency across different architectures, we follow these guidelines:

**Naming**: We use snake_case for all variables and functions.

**Block Structures**: Always use curly braces {} for control structures (if, while, for), even for single-line statements.
This prevents common bugs and improves readability.

Correct:

`if (cond == number) {
  do_something();
}`

Incorrect:
 
`if (cond == number) 
  do_something();`

**Indentation**: Use 2 spaces per indentation level. Tabs are not allowed in the codebase. Please configure your editor to replace tabs with spaces.

**Compilation**: We target the C99 standard. Use appropriate compiler attributes (like always_inline) for performance-critical HAL functions.