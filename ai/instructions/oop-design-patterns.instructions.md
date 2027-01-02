---
name: oop-design-patterns
description: 'Best practices for applying Object-Oriented Programming (OOP) design patterns, including Gang of Four (GoF) patterns and SOLID principles, to ensure clean, maintainable, and scalable code.'
applyTo: '**/*.py, **/*.java, **/*.ts, **/*.js, **/*.cs'
---


# Design Patterns for Object-Oriented Programming for Clean Code

## Core Architectural Philosophy

- **Program to an Interface, not an Implementation:** Favor abstract classes or interfaces over concrete implementations; provide concrete instances via dependency injection.
- **Favor Object Composition over Class Inheritance:** Combine behaviors dynamically at runtime; avoid deep inheritance trees. Use Delegation where appropriate to reuse behavior without breaking encapsulation.
- **Encapsulate What Varies:** Separate varying aspects from stable ones using Strategy, State, or Bridge.
- **Loose Coupling:** Minimize direct dependencies between classes using Mediator, Observer, or abstract factories.

## Creational Patterns Guidelines

When code involves object creation, apply these patterns to decouple the system from how objects are created:

- **Abstract Factory:** Use when a system must be configured with one of multiple families of related products (e.g., cross-platform UI widgets). Clients interact only with the abstract factory and abstract product interfaces.
- **Factory Method:** Use when a class cannot anticipate the class of objects it must create. Defer instantiation to subclasses.
- **Builder:** Use when constructing a complex object requires a step-by-step process, especially when the same process can yield different representations.
- **Singleton:** Use *only* when absolutely necessary to guarantee a single instance and a global access point (e.g., a central configuration manager or hardware interface). Prefer Dependency Injection where possible.
- **Prototype:** Use to avoid a class hierarchy of factories or when creating an object from scratch is more expensive than cloning one.

## Structural Patterns Guidelines

When code defines how classes and objects are composed into larger structures, apply these patterns:

- **Adapter:** Use to make incompatible interfaces work together. Prefer Object Adapters (composition) over Class Adapters (multiple inheritance).
- **Bridge:** Use to separate an abstraction from its implementation so both can vary independently (e.g., `Window` vs. platform-specific `WindowImpl`).
- **Composite:** Use to represent part-whole hierarchies; clients treat individual objects and compositions uniformly via a common `Component` interface.
- **Decorator:** Use to attach responsibilities to an object dynamically; prefer over subclassing to prevent class explosion. The Decorator must have the exact same interface as the component it decorates.
- **Facade:** Use to provide a simple, unified interface to a complex subsystem.
- **Flyweight:** Use to minimize memory usage or computational expense by sharing as much as possible with similar objects.
- **Proxy:** Use as a surrogate or placeholder controlling access to another object (e.g., lazy loading, access control, remote communication).

## Behavioral Patterns Guidelines

When code involves algorithms, control flow, or communication between objects, apply these patterns:

- **Strategy:** Use to define a family of interchangeable, encapsulated algorithms. Replace complex behavior-selecting conditionals (`switch`/`if-else`) by delegating to a Strategy object.
- **Observer:** Use for a one-to-many dependency where a change in one object (Subject) notifies and updates others (Observers). Keep them loosely coupled.
- **Command:** Use to encapsulate a request as an object; essential for undo/redo, queues, or logging requests.
- **State:** Use when an object's behavior depends heavily on internal state and must change at runtime. Represent each state as a separate class.
- **Template Method:** Use to define an algorithm's skeleton in a base class, deferring specific steps to subclasses without changing its structure.
- **Chain of Responsibility:** Use to pass a request along a chain of potential handlers until one handles it, avoiding coupling the sender to a specific receiver.
- **Mediator:** Use to centralize complex communication and control logic between objects, keeping them from referring to each other explicitly.
- **Iterator:** Use to sequentially access elements of an aggregate without exposing its underlying representation.
- **Visitor:** Use to define a new operation on an object structure without changing its element classes; effective for different analyses on stable composite structures (like Abstract Syntax Trees).
- **Memento:** Use to capture and externalize an object's internal state without violating encapsulation, allowing later restoration (useful for complex Undo).

## Code Generation Rules for Copilot

- **Pattern Recognition:** When a problem maps to a GoF pattern (e.g., "I need a way to undo this action", "I have multiple ways to calculate taxes"), explicitly mention the applied pattern in comments.
- **Interface First:** Generate the interface or abstract base class *before* concrete implementations.
- **Immutability & Encapsulation:** Make fields `private` by default. Provide getters/setters only when necessary. Favor immutable objects.
- **Naming Conventions:** Use pattern names in class names where they aid understanding (e.g., `TaxCalculationStrategy`, `ButtonDecorator`, `WidgetFactory`), but keep names natural to the domain when appropriate.
- **Avoid God Classes:** Break large classes into smaller, focused classes coordinating via a Mediator or composed of smaller Strategy objects.
- **Single Responsibility Principle:** Each class has only one reason to change; refactor classes doing too much into multiple classes.
- **Open/Closed Principle:** Open for extension, closed for modification; use abstract classes or interfaces to add behavior without changing existing code.
- **Liskov Substitution Principle:** Subclasses must be substitutable for their base classes without altering program correctness; derived classes must not strengthen preconditions or weaken postconditions.
- **Interface Segregation Principle:** Prefer many specific interfaces over a single general-purpose one; clients must not depend on interfaces they do not use.
- **Dependency Inversion Principle:** Depend on abstractions, not concretions; high-level and low-level modules both depend on abstractions.
- **Use Design Patterns Judiciously:** Apply patterns only when they solve a real problem and give clear benefits in maintainability, flexibility, or readability; avoid over-engineering.
- **Document Intent:** When using a pattern, comment why it was chosen and how it is applied.
- **Testability:** Generate testable code. Use patterns that facilitate unit testing (e.g., Dependency Injection for mocking). Write tests that verify the behavior of the patterns in use.
- **Refactor Iteratively:** When refactoring toward patterns, make small incremental changes without introducing bugs; use tests to verify behavior remains correct.
- **Performance Considerations:** Patterns may add abstraction layers that impact performance; use profiling to find bottlenecks and optimize without sacrificing maintainability.
- **Consistency:** Apply patterns consistently; if a pattern is used in one part of the code, consider it for similar situations elsewhere.
- **Review and Iterate:** Regularly review the codebase for opportunities to apply patterns or better adhere to OOP principles; encourage code reviews focused on design quality and these guidelines.
- **Balance Simplicity and Flexibility:** Keep code easy to understand and maintain while adaptable to future changes. Favor function definition over class definition when a simple function solves the problem; use classes and patterns when they provide clear organizational benefits.
- **Use Repositories and Typing definitions:** For complex data structures or interactions, consider repositories to abstract data access and typing definitions for type safety and clarity, keeping a clean separation of concerns.

## Logging and Error Handling

- Fail safe, loud, clear and early.
- Avoid silent failures; log errors with sufficient context for debugging and maintenance.
- Use custom exceptions where appropriate for more meaningful error messages and more granular error handling in client code.
- Use exception blocks judiciously: handle expected error conditions, not control normal program flow.
- Use logging frameworks to manage log levels and outputs per environment (e.g., development vs. production).
- Use info, debug, warning, error and critical log levels appropriately in every class and function. Consider a centralized error handling mechanism (e.g., a global exception handler) for consistent error responses and logging across the application.

## Documentation

- Use English docstrings to explain the purpose of classes and methods, and comments to clarify complex logic or design decisions. Use the numpy pattern for parameters and returns in docstrings unless another pattern is used in the existing code. Ask the developer at the first usage of this instruction which kind of docstring parameter and return he prefers, override the numpy docstring definition here and use this kind of docstring for all later programming tasks.
- Consider tools like Sphinx or JSDoc to generate documentation from the codebase.
- Maintain a high-level architectural overview in a README or dedicated documentation file explaining how components and patterns fit together.
- Divide documentation into user documentation (how to use the code) and developer documentation (how the code works and how to maintain it); keep both up-to-date as the code evolves.
- Use diagrams (e.g., UML) where appropriate to show relationships between classes and patterns.
- Never explode documentation by constantly creating new doc files with the same content.
- Scan existing doc files to extend them or to build new required doc sheets in the same style. Keep it concise, clear and focused on the most important aspects of the code and its design patterns.
