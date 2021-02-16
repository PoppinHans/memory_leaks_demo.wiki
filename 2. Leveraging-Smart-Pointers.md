When we do have to take care of ownerships, prefer to do so by transferring ownership of `std::unique_ptr` with `std::move()`, and more [examples](https://en.cppreference.com/w/cpp/memory/unique_ptr) of unique pointers in C++.

Take a look at a linked list implementation,
```c++
class List {
  struct Node {
    int data_;
    std::unique_ptr<Node> next_;
    Node(int data) : data_{data}, next_{nullptr} {}
  };

public:
  List() : head_(nullptr) {}
  ~List();
  void Push(int data);

private:
  std::unique_ptr<Node> head_;
};
```
here the `next_` pointer has to manage the ownership of the next node, and smart pointers make the bookkeeping simple. And to push a new node,
```c++
void List::Push(int data) {
  auto temp = std::make_unique<Node>(data);
  if(head_)
    temp->next_ = std::move(head_);

  head_ = std::move(temp);
}
```
there is no need to manually delete any nodes.

After running a test on push, no memory leak.
[[images/no_leak2.png]]