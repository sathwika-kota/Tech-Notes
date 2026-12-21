1. Single Dimensional Array
2. Multi-Dimensional Array 

##### Single-Dimensional Array
```java
int[] a = {1, 2, 3};

```

##### Multi-Dimensional
```java
int[][] matrix = {
    {2, 7, 9},
    {3, 6, 1},
    {7, 4, 2}
};

```

⚠ Java **does NOT store a real matrix**  
It stores **array references inside another array**

![[2darray.png]]

```java
int[][] arr = new int[3][3];

arr.length       // rows → 3
arr[0].length    // columns → 3

```

```java
for(int i = 0; i < arr.length; i++) {
    for(int j = 0; j < arr[i].length; j++) {
        System.out.print(arr[i][j] + " ");
    }
    System.out.println();
}

```

#### Passing Array to a Method :
```java
static void sum(int[] arr) {
    int sum = 0;
    for(int x : arr)
        sum += x;
    System.out.println(sum);
}

int[] a = {1, 2, 3, 4, 5};
sum(a);

```

#### Returning Array from a Method :
```java
static int[] getArray() {
    return new int[]{1, 2, 3};
}

int[] arr = getArray();

```
