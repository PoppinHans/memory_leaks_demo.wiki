Dynamically allocated memory on heap needs to be managed by some sort of ownership logic. Compared to taking care of ownership with smart pointers, it is much simpler to do a stack allocation.

Take a look at the code snippet,
```
  std::vector<int>* v;
  v = new std::vector<int>(1, 0);

  v->emplace_back(1);

  std::vector<int> tmp;
  v->swap(tmp);
```
the obvious is that pointer `v`'s pointed vector got reset but its pointed memory address not released. So we get a memory leak,
[[images/leak0.png]]
if we delete the allocated memory, 
```
  delete v;
  v = nullptr;
```
[[images/no_leak0.png]]
now there is no leak.