
## avg()

**Returns** a numeric value of members divided by the length.

**Accepts**  
`()`  
`(string)` as a name projector.  
`(function)` as a value generator.

**Throws**  
A name projector was empty.  
One or more parameters were not valid.

**See**  
[[Documentation/#avg|sum()]]  
`count()`

    new Enumerable([1, 2, 3]).avg();
    // This returns 2
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).avg('tall');
    // This returns 160
    
    new Enumerable([{ tall: 150 }, { tall: 160 }, { tall: 170 }]).avg(function (current) { return current.tall; });
    // This returns 160