Exercise #1: mysquare
In this first exercise, taken from the official wiki, we will create a block performing `output=input*input`.

First, let's create a module `ex1`:
```bash
gr_modtool newmod ex1
```
Go in this directory (`cd gr-ex1`) and create a block called `mysquare`:
```bash
gr_modtool add mysquare
```

We are asked for several things:
```bash
GNU Radio module name identified: tuto
('sink', 'source', 'sync', 'decimator', 'interpolator', 'general', 'tagged_stream', 'hier', 'noblock')
Enter block type: general
Language (python/cpp): cpp
Language: C++
Block/code identifier: mysquare
Enter valid argument list, including default arguments: 
Add Python QA code? [Y/n] n
Add C++ QA code? [Y/n] n
```
* **Enter block type:** choose general.
* **Language (python/cpp):** the language used to implement the block. Choose C++.
* **Enter valid argument list, including default arguments:** no need for arguments at this step.
* **QA codes:** these are template codes needed for tests. We don't need it in this tutorial.
Several files are generated:
```bash
Adding file 'lib/square_in_cpp_impl.h'...
Adding file 'lib/square_in_cpp_impl.cc'...
Adding file 'include/tuto/square_in_cpp.h'...
Editing swig/tuto_swig.i...
Adding file 'grc/tuto_square_in_cpp.xml'...
Editing grc/CMakeLists.txt...
```
Modify `lib/square_in_cpp_impl.cc` with your favourite text editor.

The private constructor defines number and types of inputs and outputs:
```C++
mysquare_impl::mysquare_impl()
      : gr::block("mysquare",
              gr::io_signature::make(1,1,sizeof(float)), // Number and type of inputs
              gr::io_signature::make(1,1,sizeof(float))) // Number and type of inputs
    {}
```

The forecast function defines the relationship between the number of inputs and outputs. In this tutorial, the number is fixed without correlation between inputs and outputs:
```C++
void mysquare_impl::forecast (int noutput_items, gr_vector_int &ninput_items_required)
{
    ninput_items_required[0] = noutput_items;
}
```