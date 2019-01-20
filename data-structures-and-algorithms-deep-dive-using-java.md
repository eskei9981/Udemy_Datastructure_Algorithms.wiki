# Udemy course study note

## Bubble Sort
In-place algorithm  
O(n^2) time complexity - quadratic  
It will take 100 steps to sort 10 items,  
10,000 steps to sort 100 items,  
1,000,000 steps to sort 1000 items 
Algorithm degrades quickly . 


## Selection Sort  
  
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


## Insertion Sort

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


## Shell Sort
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

### Knuth Sequence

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

  
