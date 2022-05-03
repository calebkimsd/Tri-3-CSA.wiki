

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

## Question 22

 - Correct Answer: 4 Times
 - Line 12 is executed each time the variable sm is updated because a new smallest value is found. When j has the value 0, sm is updated for "day" and "of". When j has the value 1, sm is updated for "of". When j has the value 4, sm is updated for "year". When j has any of the values 2, 3, or 5, sm is not updated. Line 12 is executed four times.

## Question 23

- Correct Answer:
-
```
 for (int[] j : arr)
{
   for (int k : j)
   {
      System.out.print(k + " ");
   }
}
```
- The outer for loop stores each row of the two-dimensional array in j, a one-dimensional array. The inner for loop stores each element of j in k and prints k.

## Question 24

- Correct Answer: 14
- Since y is declared as a static variable, it is associated with the class and all objects of the class share the single variable y. Each time a new SomeClass object is instantiated, the value of y is incremented by 1. After the third object is instantiated, the value of y is 3. The call to incrementY with no parameter increments the value of y by 1, and the call to incrementY with a parameter value of 10 adds 10 to the value of y, resulting in 14.

## Question 33

- Correct Answer:
F J

G K

H L
- The code segment performs a column-major traversal of the array, beginning with the second column and the second row. For each column, all values in that column after the value in the first row are printed on a single line. The println method call causes data from subsequent columns to appear on new lines in the output.

## Question 37 

- Correct Answer: The sum of all integers from num2 to num3 - 1, inclusive
- Each iteration of the while loop adds num2 to num1 and then increments num2. The last value assigned to num2 and added to num1 is num3 - 1. Since each value of num2 is added to num1, the code segment computes the sum of the integers from num2 to num3 - 1.

## Question 40

- Correct Answer: The statement in line 3 will cause a compiler error because the message method for obj1 cannot be found.
- At compile time, methods in or inherited by the declared type determine the correctness of a non-static method call. In line 1, obj1 is declared as an object of type A. Therefore, at compile time, there must be a message method in class A or its superclass. If the message method in class A is removed, the statement in line 3 will no longer compile.