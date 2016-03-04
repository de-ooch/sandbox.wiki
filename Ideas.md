# Ideas

This page is a collection of nice ideas, which may or may not be turned into issues or code.

## Collection API

 * There should be a way to replace a collections content in one go.
 * There could be static methods to apply a certain predicate/feature to a collection, and than return that collection, e.g.
```
public static <C extends Collection<?>> cleared(C collection)
{
    if (collection == null)
        return collection;
    
    collection.clear();
    
    return collection;
}
```

## JSON API

 * There could be JSON-Views in addition to regular JSON classes (collectively called JSONesque), which map into JSONesque structures – both, reading and writing.
 * There should be an easy way to index a list of objects, i.e. to turn a list of objects into an index-object where each field's name is the value of the index-field in each of the original listed object and each field's value is the original object.
   This could be done with JSON-Views.
   What about duplicate keys? What about empty and none-string index-values?
```
[{key: A, value:..}, {key: B, value:..}, {key: C, value:..}].index(key)
=> {A:{value:..}, B:{value:..}, C:{value:..}}
```
