Second exercise, we need to compute `output=input1*input2`.

First, let's create a module `ex2`:
```bash
gr_modtool newmod ex2
```
Go in this directory (`cd gr-ex2`) and create a block called `mymultiply`:
```bash
gr_modtool add mymultiply
```
(see Exercise #1 to give the right answers)

Modify `lib/square_in_cpp_impl.cc` with your favourite text editor.

The private constructor defines number and types of inputs and outputs:
```C++
mymultiply_impl::mymultiply_impl()
      : gr::block("mymultiply",
              gr::io_signature::make(2,2,sizeof(float)),
              gr::io_signature::make(1,1,sizeof(float)))
{}
```
As you can see, there's only one difference in the first call to `make`: it is because we have two inputs now.