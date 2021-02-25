Welcome to the object `Tycker`'s API. It is the main object of the library, containing everything. 

**Table of contents :**
* [Tycker](#Tycker)
* [Tycker.isValid](#Tycker_isValid)
* [Tycker.def](#Tycker.def)
* [Tycker.match](#Tycker.match)
* [Tycker.check](#Tycker.check)
* [Tycker.clone](#Tycker.clone)


## `Tycker()`

### Usage : `Tycker()`

Alias for `Tycker.clone()`

### Usage : `Tycker(element, type[, except])`

Alias for `Tycker.check()`

---

## `Tycker.isValid()`

### Usage : `Tycker.isValid(type)`

Returns true if the argument `type` is a valid type, and false otherwise. See the [types specification](#Type-Specification).

---

## `Tycker.def`

### Usage : `Tycker.def(completeName, typeDescr[, checker[, overwriteChecker]])`

Defines a new type, to be stored within the `Tycker` instance. The arguments are the following :

`completeName`: a string being a valid type name, or in the form `name<...subtypes>` where `name` is a valid type name and `subtypes` is a list of valid type names.   
`typeDescr`: The type itself. Can be anything. If it is an array, an object or a function (assumed to be a class), a default checker will be created.  
`checker`: a function that, for a given argument, should return `true` if the argument is of the defined type, and `false` otherwise. This function will be called internally to know if an element is of the newly created type.  
`overwriteChecker`: If manually set to true, the default checker will not be executed to check a given type : only `checker` will. Otherwise (if set to `false` or unset), the default checker will be executed first, and `checker` will be executed after.

---

## `Tycker.match`

**Usage : `Tycker.match(element, matches[, fallback])`**

Inspired from the `switch` statement. Compares an element to different types. If a type matches, the corresponding function is executed and the result is returned. Otherwise, `fallback` is used (returned or thrown). The arguments are :

`element`: The element to compare. 
`matches`: An array containing objects. These objects need to have two fields: one `type`, which should contain a [valid type](), and one `exe`, which should contain a function to be executed if `element` is of type `type`. (Note : since a variable can be of different types at the same time, like `array` and `Object`, the matched type will be the first one specified in the array `matches`)    
`fallback`: The return value if no type was matched. It `fallback` is an error, then it will be thrown instead of being returned.

Here is an example of a function joining arrays, objects and strings  :

```js
function rejoin(arg1, arg2) {
    return Tycker.match([arg1,arg2],[
        {
        	type : ["array","array"], // If both are arrays. 
        	exe : () => arg1.concat(arg2)
            // Note that since all arrays are objects, if you put 
            // this element after the next one, arrays wil not match this type.
		},{
            type : [Object,Object], // If both are objects
            exe : () => {return {...arg1,...arg2}}
        },{
            type : ["string","string"], // If both are string
            exe : () => arg1 + arg2
        }
    ],new TypeError("This function ony works on arrays, objects and strings."));
    // Since TypeError is an Error instance, 
    // it is considered as an error and will thus be thrown.
}
```

---

## `Tycker.check`

**Usage : `Tycker.check(arg, typeObject[, fallback])`**

Checks if `arg` is of type `typeObject`. `typeObject` should be a valid type.
If the check succeeds, `true` will be returned. Otherwise, `fallback` (by default `false`) will be returned, except if it is an error (in which case it will be thrown).

---

## `Tycker.clone`

**Usage : `Tycker.clone()`**

Returns a new `Tycker` instance, copying all the types contained in the old one. If a type is specified in one of the new or the old `Tycker` instance, the other one will not be affected. 
