# Coding guidelines

Here are some guidelines listed for (good?) coding. Look also [here](software) for coding style guidelines.

- If you pass a `std::string` or `std::vector<T>` or some other container with a lot of data to a method, do this by constant reference. In this way, only a reference to the variable is passed and the variable is not copied to the method. By making the reference constant, the variable where it refers to, can not be changed inside the method.

```c++
void myFancyMethod(std::vector<double> const& abigvector){
  std::cout<<"First element is: " << abigvector[0] << std::endl;
}
```

Do not pass standard primitive C types (double, int, bool, char,...) by reference, but do this by value. Because dereferencing the reference will take more work than just copying the value!