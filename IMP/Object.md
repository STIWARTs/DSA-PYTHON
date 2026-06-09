### **OBJECT** 

-   An object is an instance of a class. It is a real entity in memory that contains data (attributes) and behavior (methods).


#### **Why Objects?**

-   Objects help bundle related data and functions together.

Without objects:
```python
name = "John"
age = 20
```
With objects:
```python
student.name
student.age
student.display()
```


Everything related to the student stays together.

`In Python : Everything is an object.`


#### **Creating your own object:**

PYTHON :
```python
class Student:
    def __init__(self, name):
        self.name = name

s1 = Student("John")
```

-   Student → class
-   s1 → object

C++ :

```C++
class Student {
public:
    string name;
};
```

-   Student = class
-   s1 = object



You can access data through the object:
```C++
s1.name = "John";
```