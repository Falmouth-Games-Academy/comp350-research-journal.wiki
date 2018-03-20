Dynamically Allocated Memory is when a variables type and or size is not known at compile time and can be of any size depending on the amount of memory the system can allocate. 

### new and new[]
For the purpose of ease we will only look at arrays, to declare a dynamic variable first you must create a pointer to a type then use the `new` function in C++ to create the variable like so:
```c++
int * foo;
foo = new int [5];
```

With this declaration when using the pointer `foo`, it will always return the first element of the array. Therefore `foo` now points to a block of memory allocated with five elements.

The main advantage of using dynamically allocated memory is that the size of the array does not need to be constant, unlike a static declaration of arrays. The main disadvantage is that dynamic memory is not as efficient as static, but what you sacrifice in speed you gain in control.

With dynamic memory allocation you have control over the size and any exceptions thrown by the system, there is a default exception that is associated with the `new` function:

```c++
foo = new int [5]; // if allocation fails, an exception is thrown 
```

But there is a command `(nothrow)` that can be used which suppresses the default exception and allows you to catch it yourself if the value returns `null`.

```c++
int * foo;
foo = new (nothrow) int [5];
if (foo == nullptr) {
  // error assigning memory. Take measures.
}
```
Again the disadvantage here is that each value returned by the pointer has to be checked for a `null` value, thus reducing efficiency of the code.

### delete and delete[]

In C++ you also have to ensure once you allocate memory in the system, you need to clear that memory once its no longer needed. If this is not done it can cause memory leaks. 
To delete allocated memory the following methods are used:

```c++
delete pointer;
delete[] pointer;
```

The first element here deletes a single element allocated using `new`, whereas the second element deletes the elements of an array using `new` and a size in brackets `[]`.

Source:

[Dynamic memory](http://www.cplusplus.com/doc/tutorial/dynamic/)

