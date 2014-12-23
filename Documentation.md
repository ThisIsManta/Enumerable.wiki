## min()

**Accepts**  
`()`  
`(string)` as a name projector.  
`(function)` as a value generator.

**Returns** a member that has minimum value.

**Throws**  
A name projector was empty.  
An actual parameter was not valid.

    new Enumerable([1, 2, 3]).min();
    // This returns 1
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).min('tall');
    // This returns { tall: 150 }
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).min(function (current) { return tall; });
    // This returns { tall: 150 }
