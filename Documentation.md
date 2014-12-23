
## toArray()

**Returns** an array of the current enumerable.

    new Enumerable([1, 2, 3]).toArray();
    // This returns [1, 2, 3]
    
    var e = new Enumerable([4, 5, 6]);
    var a = e.toArray();
    a.pop(); // This returns 6
    e.toArray(); // This returns [4, 5]
    console.log(e.toArray() === a); // true
    // Because an internal array of an enumerable and an output of toArray() method is the same reference

## toImmutableArray()

**Returns** a copy of an array of the current enumerable.

    var a = [1, 2, 3];
    var e = new Enumerable(a);
    e.toImmutableArray(); // This returns [1, 2, 3]
    console.log(a === e) // false

**Sees**  
[[toArray()|Documentation#toArray]]
