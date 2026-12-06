#DSA #Sorting #Algorithms

[Link To Code Camp Merge Sort](https://www.freecodecamp.org/news/merge-sort-algorithm-python-and-java-examples-with-time-complexity/)

![[Divide&Conquer-img.png]]
# How to use MergeSort
``` java
public class MergeSort {
  public static void main(String[] args) {

    int[] numbers = {4, 10, 6, 14, 2, 1, 8, 5};

    mergeSort(numbers); 

    System.out.println("Sorted array:");
    for (int i = 0; i < numbers.length; i++) {
      System.out.println(numbers[i]);
    }
  }

  private static void mergeSort(int[] inputArray) {
      We check the arrayLength
      We check if arrayLength<2; if
      true, means we have one value already which shows that we have completed the Divide part (END)
    
    
      we get the midpoint = arraylength/2  
      We split into two arrays:
    
      LeftArray[] = new int[midPoint]  (This is to init the size of the array, not the index value)
      RightArray[]= new int[ArrayLength - midpoint]

      We iterate through Left via :
      For i=0;i<midpoint;i++
        LeftArray[i]=inputArray[i]

      We iterate through right via:
      for i=midpoint;i<arrayLength;i++
        RightArray[i-midpoint]=inputArray[i];

      Since now, we have split the array, but we have yet confirm if it is already 1 element, we will recusively call:
      mergeSort(leftArray)  
      mergeSort(RightArray) 

      if the result of both left & right array is complete, eg. after lefrArray[0] = 4 and rightArray[0]=10
      We will then do the merge via:
     
      merge(inputarray, leftArray,rightArray)
  }

  private static void merge (int[] inputArray, int[] leftArray, int[] rightArray) {
   we get the length of both left & right 
   leftLen = 2
   rightLen = 2

   we initiliaze the 2 pointer approach: 
   x = 0 for left
   y = 0 for right
   z for the inputArray Length expansion

   we check via While:
   while (x<leftLen && y=rightLen)
      if (leftLen[x] <= rightLen[y]){ (We check if the leftArray is lesser then right)
        We then allocate inputArray[z]=leftArray[x]
        then we move pointer x++ and increase z++;

      else 
        we allocate inputArray[z]=rightArray[y]
        then we move pointer y++ and increase x++

  
   If the while loop is already unfulfilled cause one array has no remaining elements because its index has reached its length.
   we do a split handling by allocating the leftArray first
   while (x<leftLen){
     inputArray[z]=leftArray[x]
     then we move pointer x++ and increase z++;
  
   then we do the remaining rightArray:

   while (y<rightLen){
     inputArray[z]=rightArray[x]
     then we move pointer y++ and increase z++;
  
   [Done]

}
```