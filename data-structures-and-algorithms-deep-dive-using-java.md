# Udemy course study note

## Sort Alrogithms
### Stable vs Unstable Sort
This concept comes When you have a duplicated value in the array.  
When we sort the array, the original order of 9 will be preserved?  

Unstable Sort . 
Unsorted:  

|0  |1   |2   |3   |4   |5  |   
----|----|----|----|----|----  
5   |9   |3   |9(*)|8   |4   


There two 9.  
9 is located before 9(*)  

Sorted:  

|0|1 |2 |3 |4   |5 |  
--|--|--|--|----|--  
3 |4 |5 |8 |9(*)|9


In unstable sort, the 9's relative ordering is not preserved.  
9(*) came before 9.  


Stable Sort
Unsorted:  

|0|1 |2  |3   |4 |5 |  
--|--|---|----|--|--  
5 |9 |3  |9(*)|8 |4

There two 9.  
9 is located before 9(*)  

Sorted:  

|0|1 |2 |3 |4 |5   |  
--|--|--|--|--|----  
3 |4 |5 |8 |9 |9(*)


In stable sort, the relative ordering of 9 is preserved.  
9 came before 9(*)  


Stable sort is preferable to unstable sort.  
Integer, it does not really matter, but in Object, such as name, address,.. will be matter.  

Bubble sort is a stable sort algorithm.  

In a nutshell, stable sort algorithms copy the relative ordering of same value, while unstable sort algorithms do not.  


### Bubble Sort
In-place algorithm  
O(n^2) time complexity - quadratic  
It will take 100 steps to sort 10 items,  
10,000 steps to sort 100 items,  
1,000,000 steps to sort 1000 items 
Algorithm degrades quickly . 


### Selection Sort  
  
|0|1 |2  |3 |4 |5 |6|  
--|--|---|--|--|--|--  
20|35|-15|7 |55|1 |-22  

lastUnsortedIndex = 8  
this is the last index of the unsorted partition.  

largest = 0  
index of largest element in unsorted partition  
(Initialize the largest element to 0.  
In the beginning of the sorting, we only know index 0 and assume it as the largest) 

i = 1   
index used to traverse the array from left to right   

* In-place algorithm  
* O(n^2) time complexity - quadratic  
* It will take 100 steps to sort 10 times,  
10,000 steps to sort 100 items,  
1,000,000 steps to sort 1000 items  
* Doesn't require as much swapping as bubble sort 
* Unstable algorithm 


### Insertion Sort

|0|1 |2  |3 |4 |5 |6|  
--|--|---|--|--|--|--  
20|35|-15|7 |55|1 |-22  


i = 0   
index used to traverse the sorted partition from right to left 

firstUnsortedIndex = 1   
this is the first index of he unsorted partition 

newElement = 35     
the value we want to insert into the sorted partition - array[firstUnsortedIndex] 

* In-place algorithm  
* O(n^2) time complexity - quadratic 
* It will take 100 steps to sort 10 items,  
10,000 steps to sort 100 items,  
1,000,000 steps to sort 1000 items 
* Stable algorithm  


### Shell Sort
* Variation of Insertion Sort  
* Insertion sort chooses which element to insert using a gap of 1  
* Shell Sort starts out using a larger gap value  
* As the algorithm runs, the gap is reduced  
* Goal is to reduce the amount of shifting required    

* As the algorithm progress, the gap is reduced  
* The last gap value is always 1  
* So, the algorithm does some preliminary work (using gap values greater than 1), and then becomes insertion sort  
* By the time we get to insertion sort, the array has been partially sorted, so there's less shifting required  
* About how to select the initial gap, there're several approaches, and which one you choose will affect to the  time complexity.  

#### Knuth Sequence

|k| Gap(interval)|  
--|---------------  
1 | 1  
2 | 4  
3 | 13  
4 | 40  
5 | 121   

* Gap is calculated using (3^k - 1) / 2  
* We set k based on the length of the array  
* We want the gap to be as close as possible to the length of the array we want to sort, without being greater than length  


### Factorial Algorithm
1. If num is equal to 0, the factorial is 1.  
Stop.  
We have the result.  
2. Set multiplier to 1.  
3. Set factorial to 1.  
4. While multiplier is not equal to num, do steps 5 and 6.  
5. Multiply factorial by multiplier and assign the result to factorial.  
6. Add 1 to multiplier.  
7. Stop. The result is factorial.  


### Merge Sort
* Divide and conquer algorithm  
* Recursive algorithm  
* Two phases : Splitting and Merging  
* Splitting phase leads to faster sorting during the Merging phase  
* Splitting is logical. We don;t create new arrays  
* NOT an in-place algorithm  
* O(nlogn) - bases 2. We're repeatedly dividing the array in half during the splitting phase  
* Stable algorithm  

#### Splitting Phase
* Start with an unsorted array.  
* Divide the array into two arrays, which are unsorted.  
The first array is the left array, and the second array is the right array.  
* Split the left and right arrays into two arrays each  
* Keep splitting until all the arrays have only one element each - these arrays are sorted  

#### Merging Phase
* Merge every left/right pair of sibling arrays into a sorted array  
* After the first merge, we'll have a bunch of 2-element sorted arrays  
* Then merge those sorted arrays (left/right silblings) to end up with a bunch of 4-element sorted arrays  
* Repeat until you have a single sorted array  
* Not in-place. Uses temporary arrays    


  
  

 
