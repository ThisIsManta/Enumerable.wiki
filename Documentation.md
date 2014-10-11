# Constructor

You can use `new` keyword to create an enumerable.

Create an empty enumerable.

    new Enumerable();
    // This internally creates []

Create an enumerable by given an array.

    new Enumerable([1, 2]);
    // This internally copies [1, 2]

Create an enumerable by given a plain object or an array-like object. Technically, this will 

create new array containing `name` and `value` object by default but you can change it 

by passing additional argument(s) to the constructor.

    new Enumerable({ x: 0, y: true, z: 'www' });
    // This internally creates [`[{ name: 'x', value: 0 }, { name: 'y', value: true }, { name: 

'z', value: 'www' }]`
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 });
    // This internally creates [{ name: '0', value: 'aaa' }, { name: '1', value: 'bbb' }]
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, 'myName');
    // This internally creates [{ myName: '0', value: 'aaa' }, { myName: '1', value: 'bbb' }]
    
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, 'myName', 'myValue');
    // This internally creates [{ myName: '0', myValue: 'aaa' }, { myName: '1', myValue: 

'bbb' }]

By putting `true` as the last argument to include all functions and private properties as 

well.

    new Enumerable({ _p: true, f: function () { }, 0: 'aaa', length: 1 });
    // This internally creates [{ name: '0', value: 'aaa' }]

    new Enumerable({ _p: true, f: function () { }, 0: 'aaa', length: 1 }, true);
    // This internally creates [{ name: '_p', value: true }, { name: 'f', value: function () { } 

}, { name: '0', value: 'aaa' }]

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

Set the context of function for further use by putting a context object as the last 

argument.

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
`(string, string)` Use specified strings as a name projector and a value projector 

respectively.  
`(function)` Use specified function as a name generator.  
`(function, function)` Use specified function as a name generator and a value projector 

respectively.  
`(string, function)` Use specified string as a **name projector** and function as a value 

projector.  
`(function, string)` Use specified function as a **name projector** and string as a value 

projector.

    new Enumerable(['a', 'book']).toObject();
    // This returns { "0": 'a', "1": 'book' }
    
    new Enumerable(['a', 'book']).toObject('length');
    // This returns { "1": 'a', "4": 'book' }
    
    new Enumerable(['a', 'book']).toObject('length', 'length');
    // This returns { "1": 1, "4": 4 }
    
    new Enumerable(['a', 'book']).toObject(function (x) { return x.length; });
    // This returns { "1": 'a', "4": 'book' }
    
    new Enumerable(['a', 'book']).toObject(function (x) { return x.length; }, function (x) { 

return x.toUpperCase(); });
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
`(object)` Use specified object to determine whether all members have the same 

properties as specified object or not.  
`(string, anything)` Use specified string as a name projector and determine whether the 

value of the member is exactly equal to the second parameter or not.

    new Enumerable([1, 2, 3]).where(function (x, i) { return x >= 2; }).toArray();
    // This returns [2, 3]
    
    new Enumerable([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Barber' }, { name: 

'Max', job: 'Singer' }]).where({ job: 'Singer' }).toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]
    
    new Enumerable(([{ name: 'Bob', job: 'Singer' }, { name: 'Jim', job: 'Barber' }, { 

name: 'Max', job: 'Singer' }]).where('job', 'Singer').toArray();
    // This returns [{ name: 'Bob', job: 'Singer' }, { name: 'Max', job: 'Singer' }]

Note that `where` and most of methods will put **member** and its zero-based 

**index** to a specified function.

## select()

See `selectAll()` if you put only one argument.  
See `selectSome()` if you put two arguments.

## selectAll()

Returns a copy of enumerable and manipulates all members.

`(function)` Use specified function to manipulate member one by one.  
`(string)` Use specified string as a name projector.

    new Enumerable([1, 2, 3]).selectAll(function (x, i) { return x + i; }).toArray();
    // This returns [1, 3, 5]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectAll('length').toArray();
    // This returns [3, 6, 10]

## selectSome()

Returns a copy of enumerable and manipulates some members depend on the given 

constraint.

`(function, function)` Use the first function to determine whether a member is chosen or 

not and use the second function to manipulate chosen members one by one.  
`(function, string)` Use specified function to determine whether a member is chosen or 

not and use specified string as a name projector.  
`(object, function)` Use specified object to determine whether a member has the same 

properties or not and use specified function to manipulate chosen members one by one.  
`(object, string)` Use specified object to determine whether a member has the same 

properties or not and use specified string as a name projector.  
`(string, anything, function)` Use specified string as a name projector, compare the 

projected value with the second parameter and finally manipulate it by specified function.  
`(string, anything, string)` Use the first string as a name projector, compare the 

projected value with the second parameter and finally use the last string as a name 

projector.

    new Enumerable([1, 2, 3]).selectSome(function (x, i) { return x > 2; }, function (x, i) 

{ return x + i; }).toArray();
    // This returns [5] because of 3 + 2

    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome(function (x, i) { return 

x.indexOf('M') === 0; }, 'length').toArray();
    // This returns [10]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome({ length: 10 }, function (x, 

i) { return x.length; }).toArray();
    // This returns [10]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome({ length: 10 }, 

'length').toArray();
    // This returns [10]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome('length', 10, function (x, i) 

{ return x.length; }).toArray();
    // This returns [10]
    
    new Enumerable(['Bob', 'Jeremy', 'Maximilian']).selectSome('length', 10, 

'length').toArray();
    // This returns [10]