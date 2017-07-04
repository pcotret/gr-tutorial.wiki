In the official GNURadio wiki, we have some hints in [Section 3.2](https://wiki.gnuradio.org/index.php/Guided_Tutorial_GNU_Radio_in_Python#3.2._Where_Do_Blocks_Come_From.3F) and [Section 3.3](https://wiki.gnuradio.org/index.php/Guided_Tutorial_GNU_Radio_in_Python#3.3._My_QPSK_Demodulator_for_Satellites)

Let's make something equivalent to the first C++ exercise where `output=input*input`.

First, let's create a module `pythonmath`:
```bash
gr_modtool newmod pythonmath
```
Go in this directory (`cd gr-pythonmath`) and create a block called `squarePyt`:
```bash
gr_modtool add squarePyt
```

We are asked for several things:
```bash
GNU Radio module name identified: tuto
('sink', 'source', 'sync', 'decimator', 'interpolator', 'general', 'tagged_stream', 'hier', 'noblock')
Enter block type: sync
Language (python/cpp): python
Enter valid argument list, including default arguments: 
Add Python QA code? [Y/n] n
```
* **Enter block type:** choose sync. Now, we know the relationship between inputs and outputs. Let's choose a pre-configured option.
* **Language (python/cpp):** the language used to implement the block. Choose Python this time.
* **Enter valid argument list, including default arguments:** no need for arguments at this step.
* **QA codes:** these are template codes needed for tests. We don't need it in this tutorial.

Modify `python/squarePyt.py` with your favourite text editor.

``__init` defines number and types of inputs and outputs:
```Python
    def __init__(self):
        gr.sync_block.__init__(self,
                               name="squarePyt",
                               in_sig=[numpy.float32],
                               out_sig=[numpy.float32])
```
The `work` function describes the behavior of the block.
```Python
    def work(self, input_items, output_items):
        in0 = input_items[0]
        out = output_items[0]
        # <+signal processing here+>
        out[:] = in0*in0
        return len(output_items[0])
```

The block is (almost) ready to be compiled !

We need to define inputs/outputs from the GNURadio point of view. In GRC, it will create a block with the right number of I/Os with the right type. Open `grc/pythonmath_squarePyt.xml`:
```xml
<?xml version="1.0"?>
<block>
  <name>squarePyt</name>
  <key>pythonmath_squarePyt</key>
  <category>pythonmath</category>
  <import>import pythonmath</import>
  <make>pythonmath.squarePyt()</make>
  
  <sink>
    <name>in0</name>
    <type>float</type>
  </sink>

  <source>
    <name>out</name>
    <type>float</type>
  </source>
</block>
```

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

You can now create a new GRC with your first custom block written in Python :sunglasses: 

**This is the end of the Python tutorial. You will find the solution with all files for the three exercises at: https://github.com/pcotret/gr-tutorial/tree/master/files/gr-pythonmath**