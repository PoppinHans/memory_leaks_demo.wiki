Dynamically allocated memory on heap needs to be managed by some sort of ownership logic. Compared to taking care of ownership with smart pointers, it is much simpler to do a stack allocation.

Take a look at the code snippet,
```c++
  std::vector<int>* v;
  v = new std::vector<int>(1, 0);

  v->emplace_back(1);

  std::vector<int> tmp;
  v->swap(tmp);
```
the obvious is that pointer `v`'s pointed vector got reset but its pointed memory address not released. So we get a memory leak,
[[images/leak0.png]]
if we delete the allocated memory, 
```c++
  delete v;
  v = nullptr;
```
[[images/no_leak0.png]]
now there is no leak.

Instead of going through allocating and deallocating memory on heap everytime, it is simply better to do s stack allocation whenever we can,
```c++
  std::vector<int> v(1, 0);

  v.emplace_back(1);

  std::vector<int> tmp;
  v.swap(tmp);
```
the variable `v` automatically gets deallocated as soon as exiting its scope,
[[images/no_leak1.png]]
and no leak.