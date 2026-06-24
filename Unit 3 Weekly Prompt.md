Object-Oriented Programming (OOP) bundles data and behaviour together in single units known as **objects**. This setup makes it easy to follow the **S.O.L.I.D.** principles for a clean code:



* "S" stands for **Single Responsibility** where a class should do only a job. (e.g., a 'Receipt' class only formats text, while a 'Database' class saves it)
* "O" stands for **Open/Closed** where the user can add features by creating a new subclass (extending) instead of rewriting existing, tested code. (e.g., extending a "Shape" class into "Circle" or "Square" without changing the original code)
* "L" stands for **Liskov Substitution** where child classes must seamlessly  replace parent classes without breaking the app. (e.g., a "Elephant" class should not inherit from "MarineAnimals" if it cannot swim)
* "I" stands for **Interface Segregation** where small and specific interfaces are created so classes don't have to implement methods they don't use. (e.g., don't force a "Scanner" class to implement a "print()" method)
* "D" stands for **Dependency Inversion** where classes should depend on abstractions (interfqaces0, not concrete tools, making code flexible and easy to change. (e.g., The "Car" class is stuck using only a "GasEngine", but the "Car" depends on a general "Engine" interface. Thus, the user can now pass any engine into the car without changing its code.

