# Coding Tips & Tricks

## Coding tips
- Looking for a good C++ tutorial? Visit www.learncpp.com
- In our code we often use `std::vector`'s. This because it is a user-friendly way of defining dynamic array's and because it is supported by Orocos for real-time data transport. A good introduction/tutorial to `std::vector` can be found [here](http://www.codeguru.com/cpp/cpp/cpp_mfc/stl/article.php/c4027/C-Tutorial-A-Beginners-Guide-to-stdvector-Part-1.htm).

## Coding guidelines

Here are some guidelines listed for (good?) coding. Look also [here](software) for coding style guidelines.

- If you pass a `std::string` or `std::vector<T>` or some other container with a lot of data to a method, do this by constant reference. In this way, only a reference to the variable is passed and the variable is not copied to the method. By making the reference constant, the variable where it refers to, can not be changed inside the method.

```c++
void myFancyMethod(std::vector<double> const& abigvector){
  std::cout<<"First element is: " << abigvector[0] << std::endl;
}
```

Do not pass standard primitive C types (double, int, bool, char,...) by reference, but do this by value. Because dereferencing the reference will take more work than just copying the value!