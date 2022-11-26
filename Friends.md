## Definition
A friend function is a function that is given the same access as methods to private and protected data.

## Examples

```
class Bank
{
    bool isRealPerson(string);
};


class Person
{
    public:
        string name;
    private:
        string SSN;
    friend bool Bank::isRealPerson(string)
};
```

Bank is allowed to access the private data member "SSN" of a Person.
