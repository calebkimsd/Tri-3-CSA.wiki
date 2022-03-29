# Calculator using Stacks, ArrayLists

- In mathematics, an expression or mathematical expression is a finite combination of symbols that is well-formed according to rules that depend on the context.

## What is even RPN ?
- RPN stands for Reverse Polish Notation
- A mathematical notation where operators follow their operands. 

If a orginal expression is: 
```
200 % 300 + 5 + 300 / 200 + 1 * 100
```
The RPN would be:
```
[200, 300, %, 5, +, 300, 200, /, +, 1, 100, *, +]
```


## PowerMath
- First we need to define the operator:
```
OPERATORS.put ("^" , 2);
```
- Then we add the case: "^":
private void tokensToReversePolishNotation () {
        // contains final list of tokens in RPN
        this.reverse_polish = new ArrayList<>();

        // stack is used to reorder for appropriate grouping and precedence
        Stack tokenStack = new Stack();
        for (String token : tokens) {
            switch (token) {
                // If left bracket push token on to stack
                case "(":
                    tokenStack.push(token);
                    break;
                case ")":
                    while (tokenStack.peek() != null && !tokenStack.peek().equals("("))
                    {
                        reverse_polish.add( (String)tokenStack.pop() );
                    }
                    tokenStack.pop();
                    break;
                case "+":
                case "-":
                case "*":
                case "/":
                case "%":
                case "^":


- Finally, we use rpntoResult and set our if statement to the "^" symbol:

```
              if (token.equals("^")) {
                 answer = Math.pow(number0 , number1);
```

## Square Root Function:
- Experienced difficulty is putting in the same file with the power function. --> ? 
- Maybe because there cannot be two math functions. 

- Because of this, I had to create CalculatorSqrt.java and copy code with only the "sqrt" case in the code. 

```
if (token.equals("sqrt")) {
                  answer = Math.sqrt(one);

              }
```

## Input/Output Option

- Seperate menu tab to access the input/output functionality.

```
Scanner sc = new Scanner(System.in);
       System.out.println("Enter Orginal Expression: ");
       String normal = sc.nextLine(); 
       Calculator type = new Calculator(normal);
       System.out.println(type); 
``` 

- Using the Calculator.java code and also the use of Java Scanner to be able to input a expression, and then print it out in RPN, Tokenized Form, and the answer to the solution like a calculator would. 