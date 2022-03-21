## Data Structures

- A method of organizing data / helps us become more algorithmic in coding
- Data structures and algorithms combine and allow programmers to build whatever computer programs they’d like.

Example: 

```
public static Animal[] animalData() {
	return new Animal[]{
	        new Animal("Lion", 8, "Gold"),
	        new Animal("Pig", 3, "Pink"),
		new Animal("Robin", 7, "Red"),
		new Animal("Cat", 10, "Black"),
		new Animal("Kitty", 1, "Calico"),
		new Animal("Dog", 14, "Brown")
	};
}
```

Example of Hash-Map data structure: 

```
private final Map<String, Integer> OPERATORS = new HashMap<>();
    {
        // Map<"token", precedence>
        OPERATORS.put("*", 3);
        OPERATORS.put("/", 3);
        OPERATORS.put("%", 3);
        OPERATORS.put("+", 4);
        OPERATORS.put("-", 4);
    }

```

## Paradigms

- A paradigm is an approach or a methodology or a strategy to be followed for writing software applications.
- Imperative programming focuses on describing "how" a program code works.
- Object-Oriented Programming (OOP) is a programming paradigm that relies on the concept of classes and objects. It is used to structure a software program into simple, reusable pieces of code blueprints (usually called classes), which are used to create individual instances of objects.

- Defining Classes with a Constructor and Instance variables
- Protecting information through Encapsulation (setters, getters)
- Extending Classes to maximize code reuse
- Creating subclass-specific behavior through polymorphism



