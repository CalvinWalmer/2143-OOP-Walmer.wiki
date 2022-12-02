## Definition
Polymorphism describes situations in which something occurs in several different forms. Can be late binding (Dynamic) or early binding (Static).
Late binding is done at runtime while early binding is done at compile time.

## Examples
![image](https://user-images.githubusercontent.com/112140788/205345600-d4779e66-2786-4838-91da-f2d31d860378.png)
\
```
    // Function with 1 int parameter
    void func(int x)
    {
        cout << "value of x is " <<
                 x << endl;
    }
 
    // Function with same name but
    // 1 double parameter
    void func(double x)
    {
        cout << "value of x is " <<
                 x << endl;
    }
 
    // Function with same name and
    // 2 int parameters
    void func(int x, int y)
    {
        cout << "value of x and y is " <<
                 x << ", " << y << endl;
    }
```
