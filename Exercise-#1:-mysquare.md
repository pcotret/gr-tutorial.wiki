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
Modify `lib/mysquare_impl.cc` with your favourite text editor.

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

The general work function describes the behavior of the block. You should write your code after the comment `// Do <+signal processing+>`. Before that, do not forget to modify the type of input/output pointers:
```C++
int mysquare_impl::general_work (int noutput_items,
                       gr_vector_int &ninput_items,
                       gr_vector_const_void_star &input_items,
                       gr_vector_void_star &output_items)
    {
      const float *in = (const float *) input_items[0];
      float *out = (float *) output_items[0];

      // Do <+signal processing+>
      for(int i = 0; i < noutput_items; i++) {
        out[i] = in[i] * in[i];
      }
      // Tell runtime system how many input items we consumed on
      // each input stream.
      consume_each (noutput_items);

      // Tell runtime system how many output items we produced.
      return noutput_items;
    }
```

The block is (almost) ready to be compiled !

We need to define inputs/outputs from the GNURadio point of view. In GRC, it will create a block with the right number of I/Os with the right type. Open `grc/ex1_mysquare.xml`:
```xml
<?xml version="1.0"?>
<block>
  <name>mysquare</name>
  <key>ex1_mysquare</key>
  <category>ex1</category>
  <import>import ex1</import>
  <make>ex1.mysquare()</make>

  <sink>
    <name>in</name>
    <type>float</type>
    <nports>1</nports>
  </sink>

  <source>
    <name>out</name>
    <type>float</type>
    <nports>1</nports>
  </source>
</block>
```
* In this tutorial, there is no parameter. The related code has been deleted.
* As you can see, both input and output are configured as single float ports.
* This syntax works only because all inputs have the same type.
* It will parse the C++ code to know which input comes first.

If we have multiple inputs from different types, the XML looks like:
```xml
  <sink>
    <name>in1</name>
    <type>float</type>
  </sink>
  <sink>
    <name>in2</name>
    <type>float</type>
  </sink>
</block>
```
* One sink for each input (both `float` here).
* No need to specify `nports` here.
* Maybe a bit safier has the order of inputs in the GRC diagram will be related to the XML file.

The classic compilation flow come afterwards:
```bash
mkdir build
cd build
cmake ..
make
sudo make install
sudo ldconfig
```

If everything goes fine, your module and its blocks are added in GNURadio! 
![ex1_grc.png](https://raw.githubusercontent.com/pcotret/gr-tutorial/master/files/img/ex1_grc.png)

You can now create a new GRC with your first custom block :sunglasses: 
![ex1_plot.png](https://raw.githubusercontent.com/pcotret/gr-tutorial/master/files/img/ex1_plot.png)

**This is the end of exercise #1. You will find the solution with all files and an example at: https://github.com/pcotret/gr-tutorial/tree/master/files/gr-ex1**