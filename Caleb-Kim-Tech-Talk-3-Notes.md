# Sorts!

## What is Bubble Sort?

- Bubble Sort is the simplest sorting algorithm that works by repeatedly swapping the adjacent elements if they are in wrong order.

```
package src.Week3; 
import java.util.*; 

public class Bubble {

  public static void sort (List<Integer> list) {

    Int temp;
    boolean sorta = false; 

    while (!sorta) {

      sorta = true;
      for (int i = 0; i <list.size()-1; i++) {
        if (list.get(i).compareTo(list.get(i + 1))> 0 ) {
          list.set(i, list.get(i + 1)); 
          list.set(i + 1, temp); 
          temp = list.get(i);

          sorted  = false; 
        }
      }
    }
  }
}

```
- Whole pass is then performed to ensure that the array is fully sorted, and the algorithm knows to stop.


## What is Selection Sort?
- The selection sort algorithm sorts an array by repeatedly finding the minimum element (considering ascending order) from unsorted part and putting it at the beginning. The algorithm maintains two subarrays in a given array.

```
package src.Week3;
import java.util.*;


public class Selection {  
  
    public static void sort (ArrayList<Integer> arr) {  
      
        for (int i = 0; i < arr.size() - 1; i++)  
        {  
            int index = i;
          
            for (int j = i + 1; j < arr.size(); j++){  
                if (arr.get(j) < arr.get(index)){  
                    index = j; 
                  
                }  
            }  
          
            int SmallestNumber = arr.get(index);   
            arr.set(index, arr.get(i)); 
            arr.set(i,SmallestNumber);  
        }  
    }  
}
```

## What is Insertion Sort?
- The array is virtually split into a sorted and an unsorted part. Values from the unsorted part are picked and placed at the correct position in the sorted part.

```
package src.Week3;
import java.util.*;

public class Insertion {
  public static void sort (List<Integer> list) {
    
      for (int j = 1; j < list.size(); j++) {
          Integer current = list.get(j);
          int i = j-1;
        
          while ((i > -1) && (list.get(i) > current)) {
              list.set(i+1, list.get(i));
              i--;
          }
        
          list.set(i+1, current);
      }
  }
}

```

## What is Merge Sort?
 It divides the input array into two halves, calls itself for the two halves, and then merges the two sorted halves. The merge() function is used for merging two halves.
```
while (leftIndex < left.size() && rightIndex < right.size()) {
            if ( (left.get(leftIndex).compareTo(right.get(rightIndex))) < 0) {
                whole.set(wholeIndex, left.get(leftIndex));
                leftIndex++;
            } else {
                whole.set(wholeIndex, right.get(rightIndex));
                rightIndex++;
            }
            wholeIndex++;
```
# Big 0 Notation Comparison / Implementation 

## Bubble

- Worst Case: O(n^2)
- Best Case: O(n)
- Built into the menu with a individual file that is dedicated to Bubble sorting. 
- Recording the average time, while also throwing the High and also the Low. 

## Selection
- Big O notation: O(n^2) ; 2 different arrays are used
- Built into the menu with a individual file that is dedicated to Bubble sorting. 
- Recording the average time, while also throwing the High and also the Low. 

## Insertion
- Big O notation: O(n^2) 
- This O(n) directly means that the sort is proportional to the # of elements that are being sorted. 
- Worst Case: O(n^2) where it is > than O(n).

## Merge
- Big O notation: O(nlog(n))
- This is faster than O(n) and O(n^2) because we end up multiplying N with Log(n) which would inherently produce a faster time. --> Making this the fastest out of the 4 sorts.

# Conclusion

- Conclusion: Merge Sort is the fastest out of all 4 Sorts/n Why? --> Because it has O(nlog(n)) where N is mulitpled to log(n) which will produce a smaller time than O(n)^2 and O(n). Bubble Sort is also super duper slow sometimes --> not efficent!
