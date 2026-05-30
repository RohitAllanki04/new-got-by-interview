# Spring Boot & Java Revision Notes

## 1. Dependency Injection (DI)

### What is DI?
Dependency Injection means a class receives its dependencies from outside instead of creating them itself.

### Without DI

```java
UserRepository repo = new UserRepository();
```

### Problems
- Tight coupling
- Hard to test
- Difficult to replace implementations

### With DI

```java
@Service
class UserService {

    private UserRepository repo;

    public UserService(UserRepository repo) {
        this.repo = repo;
    }
}
```

Spring creates and injects the dependency.

### Benefits
- Loose coupling
- Easier testing
- Easier maintenance
- Spring manages object creation and lifecycle

---

## 2. Controller → Service → Repository Architecture

### Controller Layer
Handles HTTP requests and responses.

```java
@RestController
class UserController {

    private final UserService service;

    public UserController(UserService service) {
        this.service = service;
    }
}
```

### Service Layer
Contains business logic.

```java
@Service
class UserService {

    private final UserRepository repo;

    public UserService(UserRepository repo) {
        this.repo = repo;
    }
}
```

### Repository Layer
Handles database operations.

```java
@Repository
class UserRepository {
}
```

### Request Flow

```text
Client
  ↓
Controller
  ↓
Service
  ↓
Repository
  ↓
Database
```

### Why Separate Layers?
- Controller → Handles requests
- Service → Business logic
- Repository → Database access

Each layer has a single responsibility.

---

## 3. Why Use `private` for Dependencies?

Example:

```java
private UserService userService;
```

### Reasons
- Encapsulation
- Prevents external modification
- Better OOP design
- Easier maintenance and refactoring

### Note
Spring can inject into:
- private
- protected
- public

But `private` is preferred.

### Recommended Modern Approach

```java
@RestController
public class UserController {

    private final UserService userService;

    public UserController(UserService userService) {
        this.userService = userService;
    }
}
```

Constructor Injection is preferred over field injection.

---

## 4. Interface Variables

Every variable declared inside an interface is automatically:

```java
public static final
```

Example:

```java
interface Demo {
    int MAX = 100;
}
```

Compiler treats it as:

```java
public static final int MAX = 100;
```

### Usage

```java
System.out.println(Demo.MAX);
```

### Not Allowed

```java
interface Demo {
    int count; // Compile-time error
}
```

Interfaces cannot have instance variables.

---

## 5. Abstract Class Variables

Abstract classes can contain all types of variables.

```java
abstract class Vehicle {

    int speed;

    private String model;

    protected int wheels;

    static int count;

    final int MAX = 120;
}
```

### Why?
Abstract classes can store object state and behavior.

### Example

```java
abstract class Animal {

    protected String name;

    public Animal(String name) {
        this.name = name;
    }

    abstract void makeSound();
}
```

---

## Interface vs Abstract Class

| Feature | Interface | Abstract Class |
|----------|-----------|---------------|
| Instance Variables | ❌ | ✅ |
| Static Variables | ✅ | ✅ |
| Final Variables | ✅ | ✅ |
| Private Variables | ❌ | ✅ |
| Constructors | ❌ | ✅ |
| Object State | ❌ | ✅ |

---

## 6. Default Methods in Interfaces

### Syntax

```java
interface Vehicle {

    default void start() {
        System.out.println("Started");
    }
}
```

### Purpose
Provide common behavior to implementing classes.

### Features
- Has implementation
- Inherited by implementing classes
- Can be overridden

### Example

```java
class Car implements Vehicle {
}
```

```java
Car car = new Car();
car.start();
```

---

## 7. Static Methods in Interfaces

### Syntax

```java
interface Vehicle {

    static void info() {
        System.out.println("Vehicle Info");
    }
}
```

### Usage

```java
Vehicle.info();
```

### Purpose
Provide utility/helper methods related to the interface.

### Features
- Belongs to the interface
- Not inherited
- Cannot be overridden
- Called using interface name

---

## 8. Default Method vs Static Method

| Feature | Default Method | Static Method |
|----------|---------------|--------------|
| Has Implementation | ✅ | ✅ |
| Inherited | ✅ | ❌ |
| Can Override | ✅ | ❌ |
| Called Using Object | ✅ | ❌ |
| Called Using Interface Name | ❌ | ✅ |
| Belongs To | Implementing Object | Interface |

### Example

```java
interface Vehicle {

    default void start() {
        System.out.println("Started");
    }

    static boolean isValidSpeed(int speed) {
        return speed >= 0;
    }
}
```

Usage:

```java
Car car = new Car();

car.start();

Vehicle.isValidSpeed(50);
```

---

## Quick Revision Summary

### Dependency Injection (DI)
- Spring injects dependencies.
- Promotes loose coupling.
- Easier testing and maintenance.

### Controller → Service → Repository
- Controller → HTTP requests
- Service → Business logic
- Repository → Database access

### Private Dependencies
- Encapsulation
- Prevent external access
- Better design

### Interface Variables
- Always `public static final`
- No instance variables allowed

### Abstract Class Variables
- Can contain normal variables
- Can store object state

### Default Methods
- Shared behavior
- Inherited
- Can be overridden

### Static Methods
- Utility methods
- Belong to interface
- Not inherited

### Memory Trick

**Default Method**
> Shared behavior for all implementing classes.

**Static Method**
> Utility/helper method belonging to the interface itself.
