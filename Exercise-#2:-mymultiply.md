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
mysquare_impl::mysquare_impl()
      : gr::block("mysquare",
              gr::io_signature::make(1,1,sizeof(float)), // Number and type of inputs
              gr::io_signature::make(1,1,sizeof(float))) // Number and type of inputs
    {}
```
