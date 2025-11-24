### Java Arrays & Strings — Quick Micro Notes (Interview Refresher)

#### Arrays

##### Initializing an array with known values
```
    int[] arr = new int[]{0, 1, 3};
```
##### Converting Collection to Array
```
    Foo[] foos = list.toArray(new Foo[list.size()]);
```
##### Copying a sub-array
```
    int[] sub = Arrays.copyOfRange(arr, start, end + 1);   // end is exclusive
```
---

##### Sorting

```
    Arrays.sort(arr);
```

- Sorts in-place — no reassignment needed.

##### Sorting a 2D array (e.g., intervals)

```    
Arrays.sort(intervals, (a, b) -> a[0] - b[0]);

or

    Arrays.sort(intervals, Comparator.comparingInt(a -> a[0]));
```
#### Sorting char[] vs Character[]

##### Sorting primitive char[]
```
    Arrays.sort(charArray);   // only natural ordering, no custom comparator
```
##### Sorting Character[] with a Comparator
```
    Arrays.sort(charObjArray, Comparator.reverseOrder());
```
- Primitive arrays use a different implementation internally and do not support custom comparators.
- Object arrays (Character[]) do support comparators.

---

#### char[] and Character[] to String

##### char[] to String
```
    char[] arr = {'c', 'a', 't'};
    String s = new String(arr);   // "cat"
```

---

#### new String(char[]) vs Arrays.toString(char[])

##### Summary Table

| Operation                 | Result      | Usage                    |
|---------------------------|-------------|--------------------------|
| `new String(char[])`      | `"cat"`     | Proper joined string     |
| `Arrays.toString(char[])` | `[c, a, t]` | Debug-print of the array |

##### Example
```
    char[] arr = {'c', 'a', 't'};
    String s1 = new String(arr);        // "cat"
    String s2 = Arrays.toString(arr);   // "[c, a, t]"
```
##### Character[] to String (via unboxing)
You can apply `Arrays.toString(character[])` to get a result described above -  `[c, a, t]`, but if you want a result same as
`new String(char[])` , then you need to unbox it  
```
    Character[] boxed = {'c', 'a', 't'};
    char[] unboxed = new char[boxed.length];
    for (int i = 0; i < boxed.length; i++) {
        unboxed[i] = boxed[i];
    }
    String s = new String(unboxed);
```

---

#### String Utilities

##### Common operations
```
    String.valueOf(x);     // number -> string
    s.toCharArray();       // string -> char[]
```

##### Reverse a String
```
    String reversed = new StringBuilder(s).reverse().toString();
```

---

#### Useful Arrays Utilities

##### Common methods
```
    Arrays.fill(arr, value);         // fill array with value
    Arrays.equals(a, b);             // equality for 1D arrays
    Arrays.deepEquals(a, b);         // equality for nested arrays
    Arrays.toString(arr);            // pretty print 1D array
    Arrays.deepToString(arr);        // pretty print nested arrays
```
---

