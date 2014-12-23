# Constructor

You can use `new` keyword to create an enumerable.

Create a new enumerable with no member.

    new Enumerable();
    // This internally creates []

Create a new enumerable by giving an array.

    new Enumerable([1, 2]);
    // This internally copies [1, 2]

Create an enumerable by giving a plain object or an array-like object. Technically, this will create new array containing `name` and `value` object by default but you can change it by passing additional argument(s) to the constructor.

    new Enumerable({ x: 0, y: true, z: 'www' });
    // This internally creates [{ name: 'x', value: 0 }, { name: 'y', value: true }, { name: 'z', value: 'www' }]
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 });
    // This internally creates [{ name: '0', value: 'aaa' }, { name: '1', value: 'bbb' }]
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, 'myName');
    // This internally creates [{ myName: '0', value: 'aaa' }, { myName: '1', value: 'bbb' }]
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, 'myName', 'myValue');
    // This internally creates [{ myName: '0', myValue: 'aaa' }, { myName: '1', myValue: 'bbb' }]

By putting `true` as the last argument to include all functions and private properties as well.

    new Enumerable({ _p: true, f: function () { }, 0: 'aaa', length: 1 });
    // This internally creates [{ name: '0', value: 'aaa' }]

    new Enumerable({ _p: true, f: function () { }, 0: 'aaa', length: 1 }, true);
    // This internally creates [{ name: '_p', value: true }, { name: 'f', value: function () { } }, { name: '0', value: 'aaa' }]

Create a new enumerable by giving a string.

    new Enumerable('a book');
    // This internally creates ['a', ' ', 'b', 'o', 'o', 'k']
    
    new Enumerable('a book', ' ');
    // This internally creates ['a', 'book']

Create a new enumerable by specify a length and a value for all members.

    new Enumerable(3, null);
    // This internally creates [null, null, null]
    
    new Enumerable(5, false);
    // This internally creates [false, false, false, false, false]

Keep in mind that the constructor does not accept `undefined` and `null`.

    new Enumerable(undefined);
    // This throws an exception
    
    new Enumerable(null);
    // This throws an exception

Set the context of function for further use by putting a context object as the last argument.

    new Enumerable([1, 2, 3], this);
    new Enumerable({ x: 0, y: true, z: 'www' }, this);
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, this);
    new Enumerable('a book', ' ', this);

---

# Methods

## toArray()

**Returns** an array of the current enumerable.

    new Enumerable([1, 2, 3]).toArray();
    // This returns [1, 2, 3]
    
    var e = new Enumerable([4, 5, 6]);
    var a = e.toArray();
    
    a.pop();
    // This returns 6
    
    e.toArray();
    // This returns [4, 5]
    
    console.log(a === e.toArray()); // true

## toImmutableArray()

**Returns** a copy of an array of the current enumerable.

    var a = [1, 2, 3];
    var e = new Enumerable(a);
    e.toImmutableArray();
    // This returns [1, 2, 3]
    
    console.log(a === e.toArray()) // true
    console.log(a === e.toImmutableArray()) // true

**Sees**  
[[toArray()|Documentation#toarray]]

## toString()

**Returns** a string by concatenating all members. This assumes all members are string.

**Accepts**  
`()`. This uses empty string as a separator.  
`(string)` as a separator.

**Throws**  
One or more parameters were not valid.

    new Enumerable(['La', 'Da' 'Dee']).toString();
    // This returns 'LaDaDee'
    
    new Enumerable(['La', 'Da' 'Dee']).toString('-');
    // This returns 'La-Da-Dee'

## toObject()

**Returns** an object by constructing properties from all members.

**Accepts**  
`()`. This uses index as a name of property.  
`(string)` as a name projector.  
`(string, string)` as a name projector and a value projector respectively.  
`(function)` as a name generator.  
`(function, function)` as a name generator and a value projector respectively.  
`(string, function)` as a name projector and a value generator respectively.  
`(function, string)` as a name generator and a value projector respectively.

**Throws**  
One or more parameters were not valid.

    new Enumerable(['a', 'book']).toObject();
    // This returns { "0": 'a', "1": 'book' }
    
    new Enumerable(['a', 'book']).toObject('length');
    // This returns { "1": 'a', "4": 'book' }
    
    new Enumerable(['a', 'book']).toObject('length', 'length');
    // This returns { "1": 1, "4": 4 }
    
    new Enumerable(['a', 'book']).toObject(function (x) { return x.length; });
    // This returns { "1": 'a', "4": 'book' }
    
    new Enumerable(['a', 'book']).toObject(function (x) { return x.length; }, function (x) { return x.toUpperCase(); });
    // This returns { "1": 'A', "4": 'BOOK' }

## clone()

**Returns** a copy of the current enumerable and also pass the content to the clone.

**Accepts** no parameter.

**Sees**  
[[toImmutableArray()|Documentation#toimmutablearray]]

    var e = new Enumerable([1, 2, 3]);
    var z = e.clone();
    
    z.toArray();
    // This returns [1, 2, 3]
    
    console.log(e === z) // false
    console.log(e.toArray() === z.toArray()) // false

## where()

**Returns** a new enumerable where all members match the specified constraint.

**Accepts**  
`(function)` as a boolean generator.  
`(object)` as a property projector.  
`(string, anything)` as a name projector and value respectively.

**Throws**  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).where(function (x, i) { return x >= 2; }).toArray();
    // This returns [2, 3]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).where({ job: 'Singer' }).toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]
    
    new Enumerable(([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).where('job', 'Singer').toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]

## select()

**Sees**
[[selectAll()|Documentation#selectall]], in case of passing only one parameter
[[selectSome()|Documentation#selectsome]], in case of passing two parameters

## selectAll()

**Returns** a new enumerable that has all members manipulated.

**Accepts**  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectAll('length').toArray();
    // This returns [3, 6, 10]
    
    new Enumerable([1, 2, 3]).selectAll(function (x, i) { return x + i; }).toArray();
    // This returns [1, 3, 5]

## selectSome()

**Returns** a new enumerable that has zero or more members manipulated.

**Accepts**  
`(function, function)` as a boolean generator and a value generator respectively.  
`(function, string)` as a boolean generator and a name projector respectively.  
`(object, function)` as a property projector and a value generator respectively.  
`(object, string)` as a property projector and a name projector respectively.  
`(string, anything, function)` as a name projector, a target value and a value generator respectively.  
`(string, anything, string)` as a name projector, a target value and a name projector for value generation respectively.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).selectSome(function (x, i) { return x > 2; }, function (x, i) { return x + i; }).toArray();
    // This returns [5] because of 3 + 2

    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome(function (x, i) { return x.indexOf('M') === 0; }, 'length').toArray();
    // This returns [10]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).selectSome({ job: 'Singer' }, function (x, i) { return x.name; }).toArray();
    // This returns ['Bob', 'Max']
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).selectSome({ job: 'Singer' }, 'name').toArray();
    // This returns ['Bob', 'Max']
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).selectSome('job', 'Singer', function (x, i) { return x.name; }).toArray();
    // This returns ['Bob', 'Max']
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).selectSome('job', 'Singer', 'name').toArray();
    // This returns ['Bob', 'Max']

## invoke()

**Returns** the current enumerable and iterates it.

**Accepts**  
`(function)` as an iterator.

**Throws**  
One or more parameters were not valid

    var a = 0;
    new Enumerable([1, 2, 3]).invoke(function (x, i) { a += x; }).toArray();
    // This returns [1, 2, 3]
    console.log(a); // 6

## take()

**Returns** a new enumerable with all or some of members. Always iterate on members from minimum index to maximum index. Just like `where()` but `take()` will stop iteration as soon as the constraint is false-like.

**Accepts**  
`(function)` as a boolean generator.  
`(number)` as a number of taken member starting from the leftmost.  
`(number, number)` as a start zero-based index and a stop zero-based index of taken member respectively. This is just like `String.substring()`.

**Throws**  
A start index was out of range.  
A stop index was out of range.  
A start index was greater than stop index.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).take(function (x, i) { return x <= 2; }).toArray();
    // This returns [1, 2]
    
    new Enumerable([1, 2, 3]).take(function (x, i) { return x >= 2; }).toArray();
    // This returns []
    
    new Enumerable([1, 2, 3]).take(2).toArray();
    // This returns [1, 2]
    
    new Enumerable([1, 2, 3]).take(Infinity).toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([1, 2, 3]).take(2, 3).toArray();
    // This returns [3]

## skip()

**Returns** a new enumerable with all or some of members. This is just like `take()` but the other way around.

**Accepts**  
`(function)` as a boolean generator.  
`(number)` as a number of skipped member starting from the leftmost.  
`(number, number)` as a start zero-based index and a stop zero-based index of skipped member respectively.

**Throws**  
A start index was out of range.  
A stop index was out of range.  
A start index was greater than stop index.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).skip(function (x, i) { return x <= 2; }).toArray();
    // This returns [3]
    
    new Enumerable([1, 2, 3]).skip(function (x, i) { return x >= 2; }).toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([1, 2, 3]).skip(2).toArray();
    // This returns [3]
    
    new Enumerable([1, 2, 3]).skip(Infinity).toArray();
    // This returns []
    
    new Enumerable([1, 2, 3]).skip(2, 3).toArray();
    // This returns [1, 2]

## flatten()

**Returns** a new enumerable that contains members of arrays inside the current enumerable.

**Accepts**  
`()`. This performs a _shallow_ operation.  
`(boolean)` as a deep operation flag. `true`-like for _deep_ operation. Otherwise, _shallow_ operation.

    new Enumerable([[1, 2], [3], [4, [5]]).flatten().toArray();
    // This returns [1, 2, 3, 4, [5]]
    
    new Enumerable([[1, 2], [3], [4, [5]]).flatten(false).toArray();
    // This returns [1, 2, 3, 4, [5]]
    
    new Enumerable([[1, 2], [3], [4, [5]]).flatten(true).toArray();
    // This returns [1, 2, 3, 4, 5]

## any()

**Returns** `true` if and only if one or more members are match the constraint. Otherwise, `false`.

**Accepts**  
`()`. The constraint is: are there one or more members inside the current enumerable?.  
`(function)` as a boolean generator.  
`(anything)` as a target value.

    new Enumerable().any();
    // This returns false
    
    new Enumerable([1, 2, 3]).any();
    // This returns true
    
    new Enumerable([1, 2, 3]).any(function (x, i) { return x > 2; });
    // This returns true
    
    new Enumerable([1, 2, 3]).any(4);
    // This returns false
    
    new Enumerable([1, 2, 4]).any(4);
    // This returns true

## all()

**Returns** `true` if and only if all members are match the constraint. Otherwise, `false`.

**Accepts**  
`(function)` as a boolean generator.  
`(anything)` as a target value.

**Throws**  
One or more parameters were not valid

    new Enumerable([1, 2, 3]).all(function (x, i) { return typeof x === 'number'; });
    // This returns true
    
    new Enumerable([1, 2, 3]).all(2);
    // This returns false
    
    new Enumerable([2, 2, 2]).all(2);
    // This returns true

## subsetOf()

**Returns** `true` if and only if specified argument is a subset of current enumerable. Otherwise, `false`.

**Accepts** `(array)` or `(object)` or `(array-like)` or `(Enumerable)`.

    new Enumerable([1, 2, 3]).subsetOf([1, 3]);
    // This returns true

    new Enumerable([1, 2, 3]).subsetOf([1, 4]);
    // This returns false

    new Enumerable([1, 2, 3]).subsetOf([]);
    // This returns true

## equivalentTo()

**Returns** `true` if and only if specified argument have the same member as current enumerable. Otherwise, `false`.

`(array)` or `(object)` or `(array-like)` or `(Enumerable)` is acceptable.  
`(array, function)` or `(object, function)` or `(array-like, function)` or `(Enumerable, function)` is acceptable. Use specified function to determine whether member is the same or not.

    new Enumerable([1, 2, 3]).equivalentTo([1, 3]);
    // This returns false
    
    new Enumerable([1, 2, 3]).equivalentTo([1, 2, 3]);
    // This returns true
    
    new Enumerable([1, 2, 3]).equivalentTo([3, 1, 2]);
    // This returns true
    
    new Enumerable([1, 2, 3]).equivalentTo([6, 4, 5], function (x, y) { return x === y - 3; });
    // This returns true

## indexOf()

**Returns** a zero-based index of a matched member. Iterates from minimum index to maximum index. Returns -1 if there is not matched member.

`(function)` Use specified function to determine whether a member is match or not.  
`(function, number)` Use specified function to determine whether a member is match or not and use specified number as a start index.

    new Enumerable([1, 2, 3]).indexOf(function (x, i) { return x === 2; });
    // This returns 1
    
    new Enumerable([1, 2, 3]).indexOf(function (x, i) { return x === 2; }, 2);
    // This returns -1

## lastIndexOf()

**Returns** a zero-based index of a matched member. Iterates from maximum index to minimum index. Returns -1 if there is not matched member.

`(function)` Use specified function to determine whether a member is match or not.  
`(function, number)` Use specified function to determine whether a member is match or not and use specified number as a start index. Be careful of this option since a start index has different meaning to `String.lastIndexOf()`.

    new Enumerable([1, 2, 3]).lastIndexOf(function (x, i) { return x === 2; });
    // This returns 1
    
    new Enumerable([1, 2, 3]).lastIndexOf(function (x, i) { return x === 2; }, 2);
    // This returns 1

## contains()

**Returns** `true` if and only if found one or more matched member. Otherwise, `false`.

In case of parameter patterns and usage examples, see `indexOf()`.

## find()

**Returns** a matched member or `null`. Just like `where()` but this will always return a member or null, not enumerable.

`(string, anything)` Use specified string as a name projector and use the second argument to determine whether the value is the same or not.

    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).find('length', 5);
    // This returns 'Jeremy'
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).find('length', 7);
    // This returns null

Note that `find()` do the similar thing to `firstOrNull()` but they just have different parameter patterns.

## first()

**Returns** a matched member or throw an exception. Iterates from minimum index to maximum index. If an enumerable has no member or cannot find any matched member, throw an exception.

`()` Use the first member and return it.  
`(function)` Use specified function to determine whether a member is match or not.  
`(function, number)` Use specified function to determine whether a member is match or not and use specified number as a start index.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).first(function (x, i) { return x.job === 'Singer'; });
    // This returns { name: 'Bob', job: 'Singer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).first(function (x, i) { return x.job === 'Dancer'; });
    // This throw an exception

## firstOrNull()

Just like `first()` but will return `null` instead of throwing an exception.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).first(function (x, i) { return x.job === 'Singer'; });
    // This returns { name: 'Bob', job: 'Singer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).first(function (x, i) { return x.job === 'Dancer'; });
    // This returns null

## last()

Just like `first()` but iterate from maximum index to minimum index.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Singer'; });
    // This returns { name: 'Max', job: 'Singer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Dancer'; });
    // This throw an exception

## lastOrNull()

Just like `firstOrNull()` but iterate from maximum index to minimum index.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Singer'; });
    // This returns { name: 'Max', job: 'Singer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Dancer'; });
    // This returns null

## single()

Just like `first()` but will throw an exception if and only if found more than one matched member.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Singer'; });
    // This throw an exception
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Composer'; });
    // This return { name: 'Jim', job: 'Composer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Dancer'; });
    // This throw an exception

## singleOrNull()

Just like `first()` but will return `null` if and only if found more than one matched member.

    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Singer'; });
    // This returns null
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Composer'; });
    // This return { name: 'Jim', job: 'Composer' }
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).last(function (x, i) { return x.job === 'Dancer'; });
    // This returns null

## distinct()

**Returns** a new enumerable that individual member appears only once.

`()` Use member value to determine duplication.  
`(string)` Use specified string as a name projector to determine duplication.  
`(function)` Use specified function to determine duplication.

    new Enumerable([1, 2, 2, 1, 3, 2]).distinct().toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).distinct('job').toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).distinct(function (x, i) { return x.job; }).toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }]

Note that `undefined` and `null` will be treated as the same thing.

## replace()

**Returns** a new enumerable that zero or more members are replaced with a specified member for a specified time.

`(anything, anything)` Use the first specified parameter and replace all identical members with the second specified parameter.  
`(function, anything)` Use the output of the specified function and replace all identical members with the second specified parameter.  
`(anything, anything, number)` Use the first specified parameter and replace all identical members with the second specified parameter only a specified number of time.  
`(function, anything, number)` Use the output of the specified function and replace all identical members with the second specified parameter only a specified number of time.

    new Enumerable([1, 2, 2, 1, 3, 2]).replace(2, 4).toArray();
    // This returns [1, 4, 4, 1, 3, 4]
    
    new Enumerable([1, 2, 2, 1, 3, 2]).replace(2, 4, 1).toArray();
    // This returns [1, 4, 2, 1, 3, 2]

## add()

**Returns** the current enumerable that has a member added.

`(anything)` Use the first specified parameter and add it to the rightmost index of the enumerable.  
`(anything, number)` Use the first specified parameter and use the specified number as a zero-based index to be placed.

    new Enumerable([1, 2, 3]).add(4).toArray();
    // This returns [1, 2, 3, 4]
    
    new Enumerable([1, 2, 3]).add(4, 0).toArray();
    // This returns [4, 1, 2, 3]
    
    new Enumerable([1, 2, 3]).add(4, 4).toArray();
    // This throw an exception

Note that an index is zero-based.

## addRange()

**Returns** the current enumerable that has one or more members added.

`(array-like)` Use the first specified parameter and add it to the current enumerable on the rightmost.  
`(array-like, number)` Use the first specified parameter and add it to the current enumerable starting at the specified number.

    new Enumerable([1, 2, 3]).addRange([4, 5]).toArray();
    // This returns [1, 2, 3, 4, 5]
    
    new Enumerable([1, 2, 3]).add([4, 5], 0).toArray();
    // This returns [4, 5, 1, 2, 3]
    
    new Enumerable([1, 2, 3]).add([4, 5] 4).toArray();
    // This throw an exception
    
    new Enumerable([1, 2, 3]).add(6).toArray();
    // This throw an exception

Note that an index is zero-based.

## remove()

**Returns** the current enumerable that has zero or more members removed.

`(anything)` Use the specified parameter and remove the first identical member only once.
`(anything, number)` Use the specified parameter and remove the first identical member only once starting at the specified number.

    new Enumerable([1, 2, 3]).remove(1).toArray();
    // This returns [2, 3]
    
    new Enumerable([1, 2, 3]).remove(4).toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([1, 2, 3, 2]).remove(2, 3).toArray();
    // This returns [1, 3, 2]

## removeAt()

## removeRange()

## union()

## intersect()

## difference()

## reverse()

## sort()

## sortBy()

## groupBy()

## joinBy()

## count()

## countBy()

## min()

**Returns** a member that has minimum value. In case of an empty enumerable, returns `null`.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).min();
    // This returns 1
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).min('tall');
    // This returns { tall: 150 }
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).min(function (x) { return x.tall; });
    // This returns { tall: 150 }

## max()

**Returns** a member that has maximum value. In case of an empty enumerable, returns `null`.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).max();
    // This returns 3
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).max('tall');
    // This returns { tall: 170 }
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).max(function (x) { return x.tall; });
    // This returns { tall: 170 }

## mod()

**Returns** a member that appears most often. In case two or more members appear most often, returns the leftmost member that appears most often.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).mod();
    // This returns 1
    
    new Enumerable([1, 2, 2, 3]).mod();
    // This returns 2
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 160 }, { tall: 170 }]).mod('tall');
    // This returns { tall: 160 }
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 160 }, { tall: 170 }]).max(function (x) { return x.tall; });
    // This returns { tall: 160 }

## sum()

**Returns** a total numeric value of members.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).sum();
    // This returns 6
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).sum('tall');
    // This returns 480
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).sum(function (x) { return x.tall; });
    // This returns 480

## avg()

**Returns** a numeric value of members divided by the length.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

**Sees**  
[[sum()|Documentation#sum]]  
[[count()|Documentation#count]]

    new Enumerable([1, 2, 3]).avg();
    // This returns 2
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).avg('tall');
    // This returns 160
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).avg(function (current) { return current.tall; });
    // This returns 160

## norm()

**Returns** the current enumerable that has undefined, null, empty string, white spaces, not a number (`NaN`), infinity number removed.

**Accepts**  
`()`.  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
One or more parameters were not valid.

**Sees**  
[[where()|Documentation#where]]

    new Enumerable([1, undefined, null, 2, '', '    ', NaN, Infinity, 3]).norm().toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: null }, { tall: 170 }]).norm().toArray();
    // This returns [{ tall: 150 }, { tall: 160 }, { tall: 170 }]

## define()

**Returns** the current enumerable and attaches a user-defined function to all enumerable globally. If a function name was already existed, it would override a predefined function.

Calling `this` inside the specified function will give you the current enumerable.

Following is internal variables you should know:  
`this._a` as an array refers to the array.  
`this._m` as a boolean refers to the mutable state.  
`this._s` as an object refers to the scope that passed as the last parameter of the constructor.

**Accepts**  
`(string, function)` as a function name and a function respectively

**Throws**  
One or more parameters were not valid.

    new Enumerable([1, 2, 3]).define('increase', function (amount) {
        for (var index = 0; index < this._a.length; index--) {
            this._a[index] += amount;
        }
        return this;
    }).increase(1).toArray();
    // This returns [2, 3, 4]
    // After this point, you can call increase function immediately
    
    new Enumerable([1, 2, 3]).increase(5).toArray();
    // This returns [6, 7, 8]