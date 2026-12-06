#DSA #Sorting #Algorithms

[Link to Code Camp Quick Sort](https://www.freecodecamp.org/news/quick-sort-algorithm-time-complexity-with-cpp-and-java-code])
### What is Quick Sort : 
A sorting algorithm that helps to sort to ASC Order 
Follows the Divide & Conquer principle as well 

### Steps on how Quick Sort works

1. An array of numbers if given
2. One number/element is chose from the array as the ***Pivot***
3. Numbers lower than the pivot move left side of the pivot
4. Numbers higher than the pivot move right side of the Pivot
5. Array is then broken down into 2 arrays, right array and left array of the pivot
6. Steps #2 - #5 are then repeated for each array until every element has been sorted in ascending order

### How it works using visuals & iterations: 

Given an array with `[9,4,8,3,7,1,6,2,5]`

We declare the following:
- pivot = last Index of the array
- y = the initial that starts at index 0 of the array to be used for comparison with the pivot
- x = Used as the tail for swapping when `y<pivot` 

**Logic operation (for loop):** 
- If the value of `y` is greater than the pivot, increment `Y`.
- If the value of `y` is less than or equal to the pivot, increment `X`, and swap the `x` with `y` and then increment `y`

![[Pasted image 20261011142919.png|305]]

#### Iteration #1
Pivot = 5.  
Y = 9.

Is Y less than or equal to the pivot? No.

Increment Y.
![Image|304](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort1.png)

#### Iteration #2
Pivot = 5.  
Y = 4.

Since Y < pivot, we need to swap(arr,X,Y) 
###### Step #1 - Increment X
![Image|305](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort2.png)
###### Step #2 - Swap the value of X and Y
![Image|306](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort2i.png)
###### Step #3 - Increment Y
![Image|314](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort2ii.png)

##### Iteration #3
Pivot = 5.  
Y = 8.

Since Y > pivot increment index Y 
![Image|313](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort3.png)
#### Iteration #4
Pivot = 5.  
Y = 3.

Since Y < 5, we need to swap(arr , X , Y)
###### Step #1 - Increment X
![Image|290](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort4.png)

###### Step #2 - Swap the value of X and Y
![Image|289](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort4i.png)

###### Step #3 - Increment Y
![Image|291](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort4ii.png)

#### Iteration #5
Pivot = 5.  
Y = 7.

Since Y > pivot, increment index Y 
![Image|287](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort5.png)

#### Iteration #6
Pivot = 5.  
Y = 1.

Since Y < pivot, we need to increment & swap 
###### Step #1 - Increment X
![Image|289](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort6.png)
###### Step #2 - Swap the value of X and Y
![Image|292](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort6i.png)
###### Step #3 - Increment Y
![Image|294](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort6ii.png)

#### Iteration #7
Pivot = 5.  
Y = 6.

Since Y> pivot, increment Y 
![Image|292](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort7.png)

#### Iteration #8
Pivot = 5.  
Y = 6.

Since Y > pivot, increment index Y 
###### Step #1 - Increment X
![Image|294](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort8.png)
##### Step #2 - Swap the value of X and Y
![Image|296](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort8i.png)
##### Step #3 - Increment Y
![Image|295](https://www.freecodecamp.org/news/content/images/2022/11/quick-sort8ii.png)

#### Iteration #9

Pivot = 5.  
Y = 5.

***This is when the loop ends, we will need to manually swap and return a new partition***  
###### Step 1: Increment index of X (x+1)

###### Step 2 : Swap value of X & Y 
![[Pasted image 20261011151326.png|295]]

Code from below :
```java
    # increment index x 
    int temp = array[x + 1];  
    
    # swapping
    array[x + 1] = array[high];   
    array[high] = temp;
    
    # return new partition to be used for splitting left & right 
    return (x + 1);  
```


### Code with my own comments 

```java
class Quicksort {
    # method for swapping elements x and y

    static void swap(int[] arr, int x, int y) {

        # Here we need to put value of x in a temporary place first
        # then we assign the new value of x with value of y that is < pivot
        # then we give y the value of x to be used for comparison

        int temp = arr[x];
        arr[x] = arr[y];
        arr[y] = temp;
    }

  # partition method
  static int partition(int array[], int low, int high) {
    # we use the last index of the array as the pivot
    # using the formula : pivot = (array.length - 1) to get last Index
    int pivot = array[high];

    # we allocate value of x as the head of the array
    int x = (low - 1);

    # this is where the iteration approach happens,
    # Logic operation as follows:
    # pivot = last Index of the array
    # y = the initial that starts at index 0 of the array to be used for comparison with the pivot

    # x = Used as the tail for swapping when `y<pivot`
    for (int y = low; y < high; y++) {

      if (array[y] <= pivot) {
        x++;
        swap(array, x, y);
      }
    }

    # After y has reached index of the pivot  
    # where we have reached the end of the for loop   
    # we will then increment the value of x
    # use the index of high which is the pivot value  
    # and then swap the pivot with the index value of x
    # then we will return the partition to the original caller
  
    # increment x
    int temp = array[x + 1]; 
    # Swap 
    array[x + 1] = array[high];   
    array[high] = temp;
    
    # return new partition to be used 
    return (x + 1);  
  }

  static void quickSort(int array[], int low, int high) {
    if (low < high) {
      int array_partition = partition(array, low, high);

      # quick sort elements on the left array recursively
      quickSort(array, low, array_partition - 1);

      # quick sort elements on the right array recursively
      quickSort(array, array_partition + 1, high);
    }
  }
}

class Main {

  public static void main(String args[]) {
    int[] my_array = { 9,4,8,3,7,1,6,2,5 };
    int size = my_array.length;
    Quicksort.quickSort(my_array, 0, size - 1);

    System.out.println("Sorted Array: ");
    System.out.println(Arrays.toString(my_array));
    // Sorted Array: [1, 2, 3, 4, 5, 6, 7, 8, 9]
  }
}
```


## Notes

1. Pivot can be chosen anywhere, the note here is just choosing the pivot as the last index , this method that author used for writing how to partition is called *Lomuto partitioning*
2.  There are other ways we can partition such as 
	1. Naive Partition
	2. Hoare's Partiton
	
	This sample code is just using Lomuto as it is easiest to understand on how Quick Sort works	   
	 Geeks for Geeks talks about this in depth [Quick Sort][https://www.geeksforgeeks.org/dsa/quick-sort-algorithm/]