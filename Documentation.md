# Methods

## toArray()

**Returns** an array of the current enumerable.



    new Enumerable([1, 2, 3]).toArray();
    // This returns [1, 2, 3]
    
    var e = new Enumerable([4, 5, 6]);
    var a = e.toArray();
    a.pop(); // This returns 6
    e.toArray(); // This returns [4, 5]
