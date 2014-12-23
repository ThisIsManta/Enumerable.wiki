# Constructor

You can use `new` keyword to create an enumerable.

Create an empty enumerable.

    new Enumerable();
    // This internally creates []

Create an enumerable by given an array.

    new Enumerable([1, 2]);
    // This internally copies [1, 2]

Create an enumerable by given a plain object or an array-like object. Technically, this will create new array containing `name` and `value` object by default but you can change it by passing additional argument(s) to the constructor.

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

Create an enumerable by given string.

    new Enumerable('a book');
    // This internally creates ['a', ' ', 'b', 'o', 'o', 'k']
    
    new Enumerable('a book', ' ');
    // This internally creates ['a', 'book']

Create an enumerable by specify a length and a value for all members.

    new Enumerable(3, null);
    // This internally creates [null, null, null]
    
    new Enumerable(5, false);
    // This internally creates [false, false, false, false, false]

Keep in mind that the constructor does not accept `undefined` and `null`.

    new Enumerable(undefined);
    // This will always throw an exception
    
    new Enumerable(null);
    // This will always throw an exception

Set the context of function for further use by putting a context object as the last argument.

    new Enumerable([1, 2, 3], this);
    new Enumerable({ x: 0, y: true, z: 'www' }, this);
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, this);
    new Enumerable('a book', ' ', this);

# Methods

## toArray()

Returns an array of an enumerable.

    new Enumerable([1, 2, 3]).toArray();
    // This returns [1, 2, 3]

## toImmutableArray()

Returns a copy of array of an enumerable.

    var a = [1, 2, 3];
    var b = new Enumerable(a).toImmutableArray();
    // This returns [1, 2, 3]
    
    console.log(a === b) // false

## toString()

Returns a string by assume that all members are string and join them all.

`()` Use empty string as a joiner.  
`(string)` Use specified string as a joiner.

    new Enumerable('ba ba dook', ' ').toString();
    // This returns 'babadook'
    
    new Enumerable('ba ba dook', ' ').toString('-');
    // This returns 'ba-ba-dook'

## toObject()

Returns an object by construct it from an enumerable.

`()` Use index as a name.  
`(string)` Use specified string as a name projector.  
`(string, string)` Use specified strings as a name projector and a value projector respectively.  
`(function)` Use specified function as a name generator.  
`(function, function)` Use specified function as a name generator and a value projector respectively.  
`(string, function)` Use specified string as a **name projector** and function as a value projector.  
`(function, string)` Use specified function as a **name projector** and string as a value projector.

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

Returns a copy of an enumerable.

    var a = new Enumerable([1, 2, 3]);
    var b = a.clone();
    console.log(a === b) // false

Note that this will also pass the context to the clone.

## where()

Returns a new enumerable where all members match specified constraint.

`(function)` Use specified function to determine whether it return true-like or false-like.  
`(object)` Use specified object to determine whether all members have the same properties as specified object or not.  
`(string, anything)` Use specified string as a name projector and determine whether the value of the member is exactly equal to the second parameter or not.

    new Enumerable([1, 2, 3]).where(function (x, i) { return x >= 2; }).toArray();
    // This returns [2, 3]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).where({ job: 'Singer' }).toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]
    
    new Enumerable(([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Composer' }, { name: 'Max', job: 'Singer' }]).where('job', 'Singer').toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]

Note that `where` and most of methods will put **member** and its zero-based **index** to a specified function.

## select()

In case of passing only one parameter you, see `selectAll()`.
In case of passing two parameters you, see `selectSome()`.

## selectAll()

Returns a new enumerable that has all members manipulated.

`(function)` Use specified function to manipulate member one by one.  
`(string)` Use specified string as a name projector.

    new Enumerable([1, 2, 3]).selectAll(function (x, i) { return x + i; }).toArray();
    // This returns [1, 3, 5]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectAll('length').toArray();
    // This returns [3, 6, 10]

## selectSome()

Returns a new enumerable that has zero or more members manipulated.

`(function, function)` Use the first function to determine whether a member is chosen or not and use the second function to manipulate chosen members one by one.  
`(function, string)` Use specified function to determine whether a member is chosen or not and use specified string as a name projector.  
`(object, function)` Use specified object to determine whether a member has the same properties or not and use specified function to manipulate chosen members one by one.  
`(object, string)` Use specified object to determine whether a member has the same properties or not and use specified string as a name projector.  
`(string, anything, function)` Use specified string as a name projector, compare the projected value with the second parameter and finally manipulate it by specified function.  
`(string, anything, string)` Use the first string as a name projector, compare the projected value with the second parameter and finally use the last string as a name projector.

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

Iterates on current enumerable and returns it.

`(function)` Use specified function as an iterator.

    var a = 0;
    new Enumerable([1, 2, 3]).invoke(function (x, i) { a += x; }).toArray();
    // This returns [1, 2, 3]
    console.log(a); // 6

## take()

Returns a new enumerable with all or some of members. Always iterate on members from minimum index to maximum index. Just like `where()` but `take()` will stop iteration as soon as the constraint is false-like.

`(function)` Use specified function to determine whether a member must be in the new enumerable or not.  
`(number)` Use specified number to determine the length of taken member.  
`(number, number)` Use the first number as a start index and use the last number to determine the length of taken member. Just like `String.substring()`.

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

Note that all indexes are zero-based.

## skip()

Returns a new enumerable with all or some of members. Just like `take()` but the other way around.

`(function)` Use specified function to determine whether a member must not be in the new enumerable or not.  
`(number)` Use specified number to determine the length of skipped member.  
`(number, number)` Use the first number as a start index and use the last number to determine the length of skipped member.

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

Returns a new enumerable which contains members of arrays inside current enumerable.

`()` Use shallow operation.  
`(boolean)` Use specified boolean to determine whether to perform shallow operation or recursive operation. True-like for recursive operation.

    new Enumerable([[1, 2], [3], [4, [5]]).flatten().toArray();
    // This returns [1, 2, 3, 4, [5]]
    
    new Enumerable([[1, 2], [3], [4, [5]]).flatten(false).toArray();
    // This returns [1, 2, 3, 4, [5]]
    
    new Enumerable([[1, 2], [3], [4, [5]]).flatten(true).toArray();
    // This returns [1, 2, 3, 4, 5]

## any()

Returns `true` if and only if at least one member is match the constraint.

`()` Use the length of current enumerable to determine the constraint. If there is one or more members, returns true.  
`(function)` Use specified function to determine the constraint.  
`(anything)` Use specified parameter to determine whether any member is exactly the same as it.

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

Returns `true` if and only if all members are match the constraint.

`(function)` Use specified function to determine the constraint.  
`(anything)` Use specified parameter to determine whether any member is exactly the same as it.

    new Enumerable([1, 2, 3]).all(function (x, i) { return typeof x === 'number'; });
    // This returns true
    
    new Enumerable([1, 2, 3]).all(2);
    // This returns false
    
    new Enumerable([2, 2, 2]).all(2);
    // This returns true

Note that `all()` cannot be called without an argument.

## subsetOf()

Returns true if and only if specified argument is a subset of current enumerable.

`(array)` or `(object)` or `(array-like)` or `(Enumerable)` is acceptable.

    new Enumerable([1, 2, 3]).subsetOf([1, 3]);
    // This returns true

    new Enumerable([1, 2, 3]).subsetOf([1, 4]);
    // This returns false

    new Enumerable([1, 2, 3]).subsetOf([]);
    // This returns true

## equivalentTo()

Returns true if and only if specified argument have the same member as current enumerable.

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

Returns a zero-based index of a matched member. Iterates from minimum index to maximum index. Returns -1 if there is not matched member.

`(function)` Use specified function to determine whether a member is match or not.  
`(function, number)` Use specified function to determine whether a member is match or not and use specified number as a start index.

    new Enumerable([1, 2, 3]).indexOf(function (x, i) { return x === 2; });
    // This returns 1
    
    new Enumerable([1, 2, 3]).indexOf(function (x, i) { return x === 2; }, 2);
    // This returns -1

## lastIndexOf()

Returns a zero-based index of a matched member. Iterates from maximum index to minimum index. Returns -1 if there is not matched member.

`(function)` Use specified function to determine whether a member is match or not.  
`(function, number)` Use specified function to determine whether a member is match or not and use specified number as a start index. Be careful of this option since a start index has different meaning to `String.lastIndexOf()`.

    new Enumerable([1, 2, 3]).lastIndexOf(function (x, i) { return x === 2; });
    // This returns 1
    
    new Enumerable([1, 2, 3]).lastIndexOf(function (x, i) { return x === 2; }, 2);
    // This returns 1

## contains()

Returns true if and only if found one or more matched member. Otherwise, false.

For parameter patterns and usage examples, see to `indexOf()`.

## find()

Returns a matched member or `null`. Just like `where()` but this will always return a member or null, not enumerable.

`(string, anything)` Use specified string as a name projector and use the second argument to determine whether the value is the same or not.

    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).find('length', 5);
    // This returns 'Jeremy'
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).find('length', 7);
    // This returns null

Note that `find()` do the similar thing to `firstOrNull()` but they just have different parameter patterns.

## first()

Returns a matched member or throw an exception. Iterates from minimum index to maximum index. If an enumerable has no member or cannot find any matched member, throw an exception.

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

Returns a new enumerable that individual member appears only once.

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

Returns a new enumerable that zero or more members are replaced with a specified member for a specified time.

`(anything, anything)` Use the first specified parameter and replace all identical members with the second specified parameter.  
`(function, anything)` Use the output of the specified function and replace all identical members with the second specified parameter.  
`(anything, anything, number)` Use the first specified parameter and replace all identical members with the second specified parameter only a specified number of time.  
`(function, anything, number)` Use the output of the specified function and replace all identical members with the second specified parameter only a specified number of time.

    new Enumerable([1, 2, 2, 1, 3, 2]).replace(2, 4).toArray();
    // This returns [1, 4, 4, 1, 3, 4]
    
    new Enumerable([1, 2, 2, 1, 3, 2]).replace(2, 4, 1).toArray();
    // This returns [1, 4, 2, 1, 3, 2]

## add()

Returns the current enumerable that has a member added.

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

Returns the current enumerable that has one or more members added.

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

Returns the current enumerable that has zero or more members removed.

`(anything)` Use the specified parameter and remove the first identical member only once.
`(anything, number)` Use the specified parameter and remove the first identical member only once starting at the specified number.

    new Enumerable([1, 2, 3]).remove(1).toArray();
    // This returns [2, 3]
    
    new Enumerable([1, 2, 3]).remove(4).toArray();
    // This returns [1, 2, 3]
    
    new Enumerable([1, 2, 3, 2]).remove(2, 3).toArray();
    // This returns [1, 3, 2]

Note that an index is zero-based.