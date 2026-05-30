Dependency Injection (DI)
What is DI?

A class receives its dependencies from outside instead of creating them itself.

Without DI
UserRepository repo = new UserRepository();

Problem:

Tight coupling
Hard to test
Difficult to replace implementations
With DI
@Service
class UserService {

    private UserRepository repo;

    public UserService(UserRepository repo) {
        this.repo = repo;
    }
}

Spring creates and injects the dependency.

Benefits
Loose coupling
Easier testing
Easier maintenance
Spring manages object creation
2. Controller → Service → Repository
Controller

Handles HTTP requests.

@RestController
class UserController {
    private final UserService service;
}
Service

Contains business logic.

@Service
class UserService {
    private final UserRepository repo;
}
Repository

Interacts with database.

@Repository
class UserRepository {
}

Flow:

Client
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database
3. Why Use private for Dependencies?

Example:

private UserService userService;

Reasons:

Encapsulation
Prevents external modification
Better OOP design
Safer refactoring

Spring can inject into:

private
protected
public

But private is preferred.

4. Interface Variables

Every variable in an interface is automatically:

public static final

Example:

interface Demo {
    int MAX = 100;
}

Compiler sees:

public static final int MAX = 100;
Not Allowed
int count; // Error

Interfaces cannot have instance variables.

5. Abstract Class Variables

Abstract classes can have all kinds of variables.

abstract class Vehicle {

    int speed;
    private String model;
    protected int wheels;
    static int count;
    final int MAX = 120;
}
Difference
Feature	Interface	Abstract Class
Instance Variables	❌	✅
Private Variables	❌	✅
Constructors	❌	✅
Object State	❌	✅
6. Default Methods
interface Vehicle {

    default void start() {
        System.out.println("Started");
    }
}
Purpose

Provide common behavior to implementing classes.

Features
Has implementation
Inherited
Can be overridden
7. Static Methods in Interfaces
interface Vehicle {

    static void info() {
        System.out.println("Vehicle Info");
    }
}

Usage:

Vehicle.info();
Purpose

Utility/helper methods related to the interface.

Features
Not inherited
Cannot be overridden
Called using interface name
8. Default vs Static Method
Feature	Default	Static
Has Implementation	✅	✅
Inherited	✅	❌
Overridden	✅	❌
Called by Object	✅	❌
Called by Interface Name	❌	✅
Memory Trick

Default Method

Common behavior for all implementing classes.

Static Method

Utility/helper method belonging to the interface itself.
