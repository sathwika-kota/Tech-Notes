### MULTI-DIMENSIONAL & JAGGED ARRAYS :
A **3D array** is an **array of 2D arrays**.  
It is accessed using **three indices**: `arr[i][j][k]`

- `i` → array number (depth)
- `j` → row
- `k` → column
![[jaggedArrays.png]]

```java
int[][][] arr = new int[x][y][z];

```

#### Declaration & Initialization
```java
int[][][] arr = {
    { {1,2}, {3,4} },
    { {5,6}, {7,8} }
};

```

#### Dimensions
| Expression       | Meaning               |
| ---------------- | --------------------- |
| arr.length       | Number of 2D arrays   |
| arr[0].length    | Rows in each 2D array |
| arr[0][0].length | Columns in each row   |
#### Traversing a 3D Array
```java
for (int i = 0; i < arr.length; i++)
  for (int j = 0; j < arr[i].length; j++)
    for (int k = 0; k < arr[i][j].length; k++)
        System.out.print(arr[i][j][k] + " ");

```

#### Representation of 3D Array (Concept)
- Viewed as **table of tables**
- Stored as **arrays of references** (not true matrices)
- Memory allocated dynamically in **heap**

## Jagged Array
#### Definition
A **Jagged Array** is a **2D array with unequal column sizes**.
Also called **Array of Arrays**

#### Why Jagged Array?

- Saves memory
- Flexible row sizes
- Better performance when data is uneven

```java
//Declaration
int[][] arr = new int[rows][];

// Initialization (Step-by-Step)
int[][] arr = new int[3][];
arr[0] = new int[2];
arr[1] = new int[4];
arr[2] = new int[3];

// Initialization 

int[][] arr = {
    {10, 20, 30},
    {40, 50},
    {60, 70, 80, 90}
};

// Traversing jagged Array 
for (int i = 0; i < arr.length; i++) {
  for (int j = 0; j < arr[i].length; j++)
    System.out.print(arr[i][j] + " ");
  System.out.println();
}

```

####  Alternative Initialization Ways
| Method              | Example                        |
| ------------------- | ------------------------------ |
| Using `new int[][]` | new int[][] { {1,2}, {3,4,5} } |
| Using literals      | { {1,2}, {3,4,5} }             |

### Jagged Array with User Input
```java
Scanner sc = new Scanner(System.in);
int[][] jagged = new int[n][];

for (int i = 0; i < n; i++) {
    int size = sc.nextInt();
    jagged[i] = new int[size];
    for (int j = 0; j < size; j++)
        jagged[i][j] = sc.nextInt();
}

```

#### Advantages of Jagged Array
| Advantage          | Reason              |
| ------------------ | ------------------- |
| Dynamic allocation | Rows can vary       |
| Space efficient    | No wasted memory    |
| Flexible           | Different row sizes |
| Faster             | Faster              |
#### Normal 2D vs Jagged Array
| Feature     | Normal 2D | Jagged   |
| ----------- | --------- | -------- |
| Columns     | Fixed     | Variable |
| Memory      | More      | less     |
| Flexibility | Low       | High     |

