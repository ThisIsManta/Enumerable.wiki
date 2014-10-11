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
    // This internally creates [`[{ name: 'x', value: 0 }, { name: 'y', value: true }, { name: 'z', value: 'www' }]`
    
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

Set context of function for further use by putting a context object as the last argument.

    new Enumerable([1, 2, 3], this);
    new Enumerable({ x: 0, y: true, z: 'www' }, this);
    new Enumerable({ 0: 'aaa', 1: 'bbb', length: 2 }, this);
    new Enumerable('a book', ' ', this);

# Functions