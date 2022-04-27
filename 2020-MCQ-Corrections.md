

## Question 2

- Correct Answer: When num is a positive even integer, "A" is printed; when num is a positive odd integer, "B" is printed; otherwise, nothing is printed. (D).
- This is the correct answer because when num is positive and even, "A" is printed. When num is positive and not even (odd), "B" is printed. When num is not positive, nothing is printed.

## Question 4

- Correct Answer: YY (c)
- Since a < 10 evaluates to true, the body of the if statement is executed. Since b < 10 evaluates to false, "X" is not printed; "Y" is printed. Since c < 10 evaluates to true, the body of the if statement is executed, and since b > 10 evaluates to true, "Y" is printed.

## Question 5 

- Correct Answer:
 
```
public Bird(String col, String str, boolean cf)

{

species = str;

color = col;

canFly = cf;

}
```

-  This constructor has the same signature as the existing constructor (String, String, boolean). A compiler error will occur.

## Question 7

- Correct Answer: boolean b2 = (num < -100) || (num > 0 && num < 100); (E)
- In the body of the first if clause in the code segment, b1 retains the value true if num is between 0 and 100, exclusive. In the body of the else clause, b1 retains the value true if num is less than -100. The statement assigns true to b2 if the num is less than -100 or between 0 and 100, exclusive.

## Question 8

- Correct Answer: In lines 14 and 15, the variables n1 and n2 are not defined. (D)
- The variables n1 and n2 are not instance variables of the Points class, nor are they defined in the incrementPoints method. The instance variables num1 and num2 should have been used instead of n1 and n2.

## Questions 10

- Correct Answer: printSome(20, 5) (C)
-  The for loop iterates from i = 0 to i = 19. The expression i % num2 == 0 evaluates to true when i is divisible by 5 and the expression i % 2 == 0 evaluates to true when i is even. The only values in the range 0 to 19, inclusive, that are both divisible by 5 and even are 0 and 10, so the statement prints "0 10 ".