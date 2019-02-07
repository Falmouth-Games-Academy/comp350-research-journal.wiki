# Refactoring

## What is Refactoring?

_"Refactoring is the process of changing a software system in such a way that it does not alter the external behaviour of the code yet improves its internal structure."_ [[1]](https://www.amazon.com/Refactoring-Improving-Design-Existing-Code-dp-0201485672/dp/0201485672/ref=mt_hardcover?_encoding=UTF8&me=&qid=) 

Refactoring code is an almost essential part of software development, this can be due to a number of reasons. Usually code is refactored to improve it's readability, but it can also be refactored to improve performance.

## Examples of Refactoring
A rather simple example of refactoring code could be changing multiple if and else if statements into a switch case, or make a dictionary which could be
```
// This Function converts an integer between zero and two into a string representing the number.
string exampleFunction(int example)
{
    if(example == 0)
    {
        return "Zero";
    }

    else if(example == 1)
    {
        return "One";
    }

    else if(example == 2)
    {
        return "Two";
    }

    else
    {
        return "Not a number between 0 and 2";
    }

} 
```
Switch Case
```
// This Function converts an integer between zero and two into a string representing the number.
string exampleFunction(int example)
{
    String result = "";
    switch (example) 
    {
    case "0":
        result = "Zero";
        break;
    case "1":
        result = "One";
        break;
    case "2":
        result = "Two";
        break;
    Default:    
        result = "Not a number between 0 and 2";
        break;

    return result;
} 
```
Dictionary
```
// Initialise the Dictionary at the start for use later.
Dictionary<int, string> exampleDict = new Dictionary<int, string>()
                                                            {
                                                                {0,"Zero"},
                                                                {1,"One"},
                                                                {2,"Two"}
                                                            };
//Function used to access the Dictionary
string exampleFunction(int example)
{
    string result = "";
    if(exampleDict.TryGetValue(example, out result))
    {
        return result;
    }

    else
    {
        return "Not a valid number between 0 and 2";
    }
}
```

## References

[[1]](https://www.amazon.com/Refactoring-Improving-Design-Existing-Code-dp-0201485672/dp/0201485672/ref=mt_hardcover?_encoding=UTF8&me=&qid=) - Fowler, M., 2018. Refactoring: improving the design of existing code. Addison-Wesley Professional. 