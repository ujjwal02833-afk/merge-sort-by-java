# merge-sort-by-java
Question 1 (Easy):
A university's Training and Placement Cell have successfully completed its annual placement drive. 
The placement department has collected the salary packages (in LPA) offered to students by different 
companies. However, the records were entered in the order they were received, resulting in an 
unsorted list of package values.
Before publishing the placement statistics report, the department wants all package values arranged 
in ascending order. Since the university plans to handle placement data for thousands of students in 
the coming years, they want a sorting technique that is efficient for large datasets.
Your task is to implement the Merge Sort algorithm to sort the package values in increasing order. 
Merge Sort follows a divide-and-conquer approach by dividing the dataset into smaller subarrays, 
sorting them recursively, and then merging them back together.
The final sorted list will help the university identify minimum, median, and maximum packages while 
generating analytical reports.
Input
• First line contains an integer N, representing the number of placed students. 
• Second line contains N space-separated integers, representing package values (multiplied by 
100 to avoid decimals). 
Output
Print the package values in ascending order.
Constraints
• 1 ≤ N ≤ 100000 
• 100 ≤ Package ≤ 10000 
Example
Input:
6
450 1200 800 650 300 1500
Output:
300 450 650 800 1200 1500




import java.util.*;

public class Main {

    static void mergeSort(int[] arr, int left, int right) {
        if (left < right) {
            int mid = left + (right - left) / 2;

            mergeSort(arr, left, mid);
            mergeSort(arr, mid + 1, right);

            merge(arr, left, mid, right);
        }
    }

    static void merge(int[] arr, int left, int mid, int right) {
        int n1 = mid - left + 1;
        int n2 = right - mid;

        int[] L = new int[n1];
        int[] R = new int[n2];

        for (int i = 0; i < n1; i++)
            L[i] = arr[left + i];

        for (int j = 0; j < n2; j++)
            R[j] = arr[mid + 1 + j];

        int i = 0, j = 0, k = left;

        while (i < n1 && j < n2) {
            if (L[i] <= R[j]) {
                arr[k++] = L[i++];
            } else {
                arr[k++] = R[j++];
            }
        }

        while (i < n1) {
            arr[k++] = L[i++];
        }

        while (j < n2) {
            arr[k++] = R[j++];
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        System.out.print("enter the no. array you want to sort");

        int N = sc.nextInt();
        int[] arr = new int[N];

        for (int i = 0; i < N; i++) {
            arr[i] = sc.nextInt();
        }

        mergeSort(arr, 0, N - 1);

        for (int i = 0; i < N; i++) {
            System.out.print(arr[i]);
            if (i != N - 1)
                System.out.print(",");
        }
    }
}
