# Shell Sort
1. [Description](#Description)
2. [Complexity](#Complexity)
3. [Implementation in Java](#Implementation-in-Java)
4. [Shell Sort Algorithm Example](#Shell-Sort-Algorithm-Example)
***
## Description
Shellsort, also known as Shell sort or Shell's method, is an in-place comparison sort. It can be seen as either a generalization of sorting by exchange (bubble sort) or sorting by insertion (insertion sort). Shell sort is based on the Insertion sorting algorithm, and it belongs to the group of very efficient algorithms. In general, the algorithm breaks an original set into smaller subsets and then each of those is sorted using Insertion sort.

But, how it makes the subsets is not straightforward. It doesn’t choose neighboring elements to form a subset as we might expect. Rather, shell sort uses the so-called interval or gap for subset creation. For example, if we have the gap I, it means that one subset will contain the elements that are I positions apart.

Firstly, the algorithm sorts the elements that are far away from each other. Then, the gap becomes smaller and closer elements are compared. This way, some elements that aren’t in a correct position can be positioned faster than if we made the subsets out of the neighboring elements.

![picture](https://upload.wikimedia.org/wikipedia/commons/d/d8/Sorting_shellsort_anim.gif)



***
## Complexity
Generally, the Shell sort algorithm is very efficient with medium-sized lists. The complexity is difficult to determine since it depends a lot on the gap sequence, but the time complexity varies between O(N) and O(N^2).

The worst-case space complexity is O(N) with O(1) auxiliary space.

***
## Implementation in Java
Let’s now take a look at the implementation. We’ll use Shell’s original sequence for interval increments:
> N/2, N/4, …, 1 (continuously dividing by 2)

The implementation:

public void sort(int arrayToSort[]) {

    int n = arrayToSort.length;
    for (int gap = n / 2; gap > 0; gap /= 2) {
        for (int i = gap; i < n; i++) {
            int key = arrayToSort[i];
            int j = i;
            while (j >= gap && arrayToSort[j - gap] > key) {
                arrayToSort[j] = arrayToSort[j - gap];
                j -= gap;
            }
            arrayToSort[j] = key;
        }
    }
}

We first created a gap sequence with a for loop and then did the insertion sort for each gap size.

***
## Shell Sort Algorithm Example
An example of the Shell Sorting algorithm can be seen in the video:

[![IMAGE ALT TEXT](http://img.youtube.com/vi/1yDcmjLTWOg/0.jpg)](http://www.youtube.com/watch?v=1yDcmjLTWOg "Video Title")
