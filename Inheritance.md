## Definition
Inheritance is a mechanism where you can to derive a class from another class for a hierarchy of classes that share a set of attributes and methods.
## Examples

```
class Person
{
    public:
        string name;
    private:
        string SSN;
};

class Student : public Person
{
    private:
        string major;
}
```


![image](https://user-images.githubusercontent.com/112140788/204073600-cb52eae4-5b9f-494b-8cb8-e0c645c1d491.png)
