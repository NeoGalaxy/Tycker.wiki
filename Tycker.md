Welcome to the object `Tycker`'s API. It is the main object of the library, containing everything. 

**Table of contents :**

* [Tycker](#Tycker)
* [Tycker.get](#Tyckerget)
* [Tycker.isValid](#TyckerisValid)
* [Tycker.def](#Tyckerdef)
* [Tycker.func](#Tyckerfunc)
* [Tycker.match](#Tyckermatch)
* [Tycker.check](#Tyckercheck)
* [Tycker.cast](#Tyckercast)
* [Tycker.addCast](#TyckeraddCast)
* [Tycker.clone](#Tyckerclone)


## `Tycker`

**Usage : `Tycker()`**

Alias for `Tycker.clone()`

**Usage : `Tycker(type)`**

Alias for `Tycker.check(type)`

**Usage : `Tycker(element, type[, except])`**

Alias for `Tycker.check(element, type[, except])`

---

## `Tycker.get`

**Usage : `Tycker.get(type)`**

Returns the type corresponding to the argument `type`.

`type`: A valid type

---

## `Tycker.isValid`

**Usage : `Tycker.isValid(type)`**

Returns true if the argument `type` is a valid type, and false otherwise. See the [types specification](#Type-Specification).

---

## `Tycker.def`

**Usage : `Tycker.def(options)`**

Defines a new type, to be stored within the `Tycker` instance. If defined, the variable options should be an object. The following keys will be checked :

`name`: a string being a valid type name or a string in the form `name<...subtypes>` where `name` is a valid type name and `subtypes` is a list of valid type names. If not specified, the newly created type will not be saved within the Tycker instance.  

`baseType`: a valid type which is the base type or parent type. The checker of `baseType` will be run before the checker of this type. Defaults to `'any'`.  

`checker`: a function that, for a given argument, should return `true` if the argument is of the defined type, and `false` otherwise. This function will be called internally to know if an element is of the newly created type. The argument can be assumed to be of type `baseType`.    

`casts`: an array of casters. See caster section to know what is a caster. 

`force`: If `true`, this type will override any previously defined type of the same name. Be careful when redefining types, because it can result in undefined errors. Defaults to `false`.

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

## `Tycker.cast`

**Usage : `Tycker.cast(arg, typeObject[, exception])`**

Casts the argument `arg` into the type `typeObject`. `typeObject` should be a valid type.
If a caster is able to proceed to the cast, the casted variable will be returned. Otherwise, the parameter `exception` will be returned, executed (if it is a function) or raised (if it is an Error).

## `Tycker.addCast`

**Usage : `Tycker.addCast(typename, cast[, typecase])`**

Adds a caster from the type `typecase` into the type `typename` in this second type. `cast` should be a function 

---

## `Tycker.clone`

**Usage : `Tycker.clone()`**

Returns a new `Tycker` instance, copying all the types contained in the old one. If a type is specified in one of the new or the old `Tycker` instance, the other one will not be affected. 