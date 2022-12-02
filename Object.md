## Definition
Object refers to an instance of a class as opposed to a class which is just the implementation. An object exists somewhere in memory but a class is just code.

## Examples
```
class Cat
{
public:
    void Meow() {cout << "Meow!"}
};

int main()
{
    Cat myCat;
    myCat.Meow();

}
```

In the above snippet, Cat is the class and myCat is the obejct.