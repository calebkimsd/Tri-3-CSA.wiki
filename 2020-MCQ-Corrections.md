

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

## Question 12

- Correct Answer: II only
- Condition I is incorrect. If no Person object has been assigned to borrower, the method call borrower.equals(null) throws a NullPointerException. Condition II is correct. This condition ensures that borrower contains a reference to an object when it is used in the println method call that follows. Condition III is incorrect. If no Person object has been assigned to borrower, the method call borrower.getName() throws a NullPointerException.

## Question 14

- Correct Answer: I and III only
- Code segment I uses multi-way selection to assign and return the correct category. Code segment II returns "rural" for all values of density because it uses a series of one-way selection statements instead of multi-way selection. Code segment III returns the correct category through the use of an immediate return within each of the one-way selection statements.

## Question 15

- Correct Answer: A random integer between a and 2 * a - 1, inclusive
- The random method returns a value between 0.0, inclusive, and 1.0, exclusive. Multiplying that value by a and casting to an int produces a result between 0 and a - 1, inclusive. The sum of a and a value between 0 and a - 1, inclusive, is a value between a and 2 * a - 1, inclusive.

## Question 20

```
- Correct Answer: if (b.getPages() > maxPages)

{

maxPages = b.getPages();

}
```
- The enhanced for loop traverses bookArr and the loop control variable b is assigned Book objects. The instance variable pages is declared private in the Book class, so it must be accessed from outside the Book class using the accessor method getPages. The if statement compares the value returned by the call b.getPages() to the current value of maxPages. If the returned value is greater than maxPages, maxPages is updated with the new maximum value.

## Question 21

- Correct Answer: 
```
{"of", "of", "of", "spring"}
```
- The method assigns the shortest string that occurs in any element of arr between arr[n] and arr[arr.length - 1], inclusive, to result[n]. The shortest string found between arr[0] and arr[3] is "of", so result[0] is assigned the value "of". The shortest string found between arr[1] and arr[3] is also "of", so result[1] is also assigned the value "of". The same is true for the part of the array that begins at index 2 and ends at index 3, so result[2] is also assigned the value "of". In the last iteration of the outer for loop, there are no values to consider after arr[3], so result[3] is assigned the value "spring".