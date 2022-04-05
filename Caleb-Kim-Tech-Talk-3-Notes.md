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

![bubble](https://files.catbox.moe/wbsu4e.jpg)

- From my sort, I can see that bubble sort is very inconsistent in the time that it takes to finish. 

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

![selection](https://files.catbox.moe/2mqw38.jpg)

 - We search for the lowest element and arrange it to the proper location. We swap the current element with the next lowest number.
- Every iteration of selection sort, an element is picked from the unsorted subarray and moved to the sorted subarray.


## What is Insertion Sort?
- The array is virtually split into a sorted and an unsorted part. Values from the unsorted part are picked and placed at the correct position in the sorted part.
- In general, the Insertion sort technique compares each element with all of its previous elements and sorts the element to place it in its proper position.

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
![Insertion](https://files.catbox.moe/budh12.jpg)

- Insertion is good for small elements only because it requires more time for sorting large number of elements.
- It then traverses the unsorted partition and inserts each element in their relative correct place in the sorted array.
- Useful in sorting linked list data structures.

![Insertion2](https://files.catbox.moe/dp6cri.jpg)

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

![Merge](https://files.catbox.moe/sjcv31.jpg)

- Hardest to create out of the 4 sorts as it takes the longest, but.... it is the most rewarding in terms of time. 
- Steps go like:
1) Divide the unsorted list into two sublists of about half the size
2) Sort each of the two sublists
3) Merge the two sorted sublists back into one sorted list
- Make use of the __Merge__ function in Java. 

# Big 0 Notation Comparison / Implementation

![Summary](https://files.catbox.moe/sik3dn.jpg)

## Bubble

- Worst Case: O(n^2)
- Best Case: O(n)
- Built into the menu with a individual file that is dedicated to Bubble sorting. 
- Recording the average time, while also throwing the High and also the Low. 
- Even with throwing away the High and Low, the sort is inconsistent with the timing where at times its can take multiple seconds (9+ sec) while at times it is just as fast as selection and insertion with are both O(n)^2. 
- When looking at bubble sorts, it seems that when the array elements are few and the array is nearly sorted, bubble sort is effective and efficient.
- On average, the time complexity seems to fall around O(n)^2. 

## Selection
- Big O notation: O(n^2) ; 2 different arrays are used
- Built into the menu with a individual file that is dedicated to Bubble sorting. 
- Recording the average time, while also throwing the High and also the Low.
 
![Selection](https://files.catbox.moe/jvjm49.jpg)
- This is the average time for the Selection sort without the high/low in seconds. It compares to Insertion sorting --> but Merge is still far superior in terms of time complexity. 

## Insertion
- Big O notation: O(n^2) 
- This O(n) directly means that the sort is proportional to the # of elements that are being sorted. 
- Worst Case: O(n^2) where it is > than O(n).

![Insertion](https://files.catbox.moe/vsltzs.jpg)

```
for (int i = 1; i < list.size(); i++) {
          Integer current = list.get(i);
          int j = i-1;
        
          while ((j > -1) && (list.get(j) > current)) {
              list.set(j+1, list.get(j));
              j--;
          }
        
          list.set(j+1, current);
```
- Insertion sort performs two operations: it scans through the list, comparing each pair of elements, and it swaps elements if they are out of order. Each operation contributes to the running time of the algorithm.

## Merge
- Big O notation: O(nlog(n))
- This is faster than O(n) and O(n^2) because we end up multiplying N with Log(n) which would inherently produce a faster time. --> Making this the fastest out of the 4 sorts.
- Follows O(nlog(n)) such as Heap sorting (could be O(log(n) where it specialized tree-based data structure.
![merge](https://files.catbox.moe/dk70uu.jpg)

```
//create new arrayLists
    public static void sort (ArrayList<Integer> whole) {
        ArrayList<Integer> left = new ArrayList<Integer>();
        ArrayList<Integer> right = new ArrayList<Integer>();
        int center;
```
- Creating the two arrayLists here as left and right and using them to mergeSort. 

# Conclusion

- Conclusion and Main Takeaways: 

- Merge Sort is the fastest out of all 4 Sorts: Because it has O(nlog(n)) where N is mulitpled to log(n) which will produce a smaller time than O(n)^2 and O(n). 

- Insertion / Selection follow similar time complexity where they follow O(n)^2 rather than O(n) and O(nlog(n)).

- From my sorting anaylsis, Bubble Sort is also super duper slow sometimes which shows the inconsistency --> not as efficent as other sort methods. 


