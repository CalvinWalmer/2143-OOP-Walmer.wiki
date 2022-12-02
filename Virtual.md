## Definition
The virtual keyword is used to accomplish dynamic polymorphism. The virtual keyword tells the compiler to check if the method it's attached to is overloaded AT RUNTIME. There are also pure virtual functions which do not allow an instance of a class to be created. This is because when a method is declared as pure virtual, there can be no implementation in the class definition. The only way to instantiate the class is by first extending it and then making implementation for the methods. At this point an object can be created.

## Examples

```
// CPP program to illustrate
// concept of Virtual Functions

#include<iostream>
using namespace std;

class base {
public:
	virtual void print()
	{
		cout << "print base class\n";
	}

	void show()
	{
		cout << "show base class\n";
	}
};

class derived : public base {
public:
	void print()
	{
		cout << "print derived class\n";
	}

	void show()
	{
		cout << "show derived class\n";
	}
};

int main()
{
	base *bptr;
	derived d;
	bptr = &d;

	// Virtual function, binded at runtime
	bptr->print();

	// Non-virtual function, binded at compile time
	bptr->show();
	
	return 0;
}
```
source: https://www.geeksforgeeks.org/virtual-function-cpp/

## Pure Virtual

```
class base
{
public:
    virtual SayHello() = 0 //pure virtual syntax
}

class derived : public base
{
    SayHello() {cout << "Hello!" << end;}
}



int main()
{
    base* bp;
    base b; //IMPOSSIBLE, will not compile

    bp = new derived; //Correct use

}
