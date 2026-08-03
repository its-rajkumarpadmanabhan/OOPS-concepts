In Python, OOP stands for Object-Oriented Programming. It is a programming paradigm that organizes code using classes and objects, making programs more modular, reusable, and easier to maintain.

| **OOP Concept**              | **Definition**                                                                  | **Example**                                          |
| ---------------------------- | ------------------------------------------------------------------------------- | ---------------------------------------------------- |
| **Class**                    | A blueprint for creating objects.                                               | `class Student:`                                     |
| **Object**                   | An instance of a class.                                                         | `s1 = Student()`                                     |
| **Constructor (`__init__`)** | A special method that initializes object attributes when an object is created.  | `def __init__(self, name): self.name = name`         |
| **Attribute**                | A variable that stores data inside an object.                                   | `self.name = "Alice"`                                |
| **Method**                   | A function defined inside a class that describes an object's behavior.          | `def greet(self): print("Hello")`                    |
| **Encapsulation**            | Bundles data and methods together and restricts direct access to data.          | `self.__balance`                                     |
| **Inheritance**              | Allows one class to inherit properties and methods from another class.          | `class Dog(Animal):`                                 |
| **Polymorphism**             | Allows the same method name to perform different actions for different objects. | `dog.sound()` → `"Bark"`<br>`cat.sound()` → `"Meow"` |
| **Abstraction**              | Hides implementation details and exposes only essential functionality.          | Using `ABC` and `@abstractmethod`                    |

| **Concept**   | **Purpose**                                         |
| ------------- | --------------------------------------------------- |
| Class         | Blueprint for objects                               |
| Object        | Real-world instance of a class                      |
| Constructor   | Initializes object data                             |
| Attribute     | Stores object information                           |
| Method        | Defines object behavior                             |
| Encapsulation | Protects and hides data                             |
| Inheritance   | Reuses code from parent classes                     |
| Polymorphism  | Enables one interface with multiple implementations |
| Abstraction   | Hides complexity and shows only essential features  |
