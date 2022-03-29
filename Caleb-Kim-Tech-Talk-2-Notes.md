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