Threads:

Threads are a way to make the program do multiple things at once, such as loading files in the background while maintaining a menu.


Here is how you make a thread:
1. make a boost::thread_group or use the one in main.cpp
2. have an object (not Nathan's poorly named type -- any object) and a member function you want to call
3. use thread_group.create_thread(boost::bind(&class::func, &objectInstance, arg1, arg2, ... argN)) to setup the thread.
4. Now the worker thread (the one you created) and the main thread (default) are executing
5. when you need the worker thread to be done, use thread_group.join_all() -- this makes the main thread wait for the worker thread to finish


Example:

`class MyClass
{
  public:
  doSomething(arg1, arg2);
};

int main()
{
   boost::thread_group tgroup;
   MyClass objInst;
   tgroup.createThread(boost::bind(&MyClass::doSomething, &objInst, arg1, arg2)); //thread starts executing
   /*do other stuff here
   ....
   */
   tgroup.joinAll();
}
`
There is another issue with threads. Well, actually, THE issue; you can't access the same data from two threads simultaneously. To do this, you have to use a boost::mutex lock (this will be updated as we learn more about locking)
