Second exercise, we need to compute `output=input1*input2`.

First, let's create a module `ex2`:
```bash
gr_modtool newmod ex2
```
Go in this directory (`cd gr-ex2`) and create a block called `mymultiply` (see Exercise #1 to give the right answers):
```bash
gr_modtool add mymultiply
```

Modify `lib/mymultiply_impl.cc` with your favourite text editor.

The private constructor defines number and types of inputs and outputs:
```C++
mymultiply_impl::mymultiply_impl()
      : gr::block("mymultiply",
              gr::io_signature::make(2,2,sizeof(float)),
              gr::io_signature::make(1,1,sizeof(float)))
{}
```
As you can see, there's only one difference in the first call to `make`: it is because we have two inputs now.

Then, the forecast function is similar to exercise #1.

Finally, the `general_work` function:
```C++
 int mymultiply_impl::general_work (int noutput_items,
                       gr_vector_int &ninput_items,
                       gr_vector_const_void_star &input_items,
                       gr_vector_void_star &output_items)
    {
      const float *in1 = (const float *) input_items[0];
      const float *in2 = (const float *) input_items[1];
      float *out = (float *) output_items[0];

      // Do <+signal processing+>
      for(int i = 0; i < noutput_items; i++) {
        out[i] = in1[i] * in2[i];
      }
      // Tell runtime system how many input items we consumed on
      // each input stream.
      consume_each (noutput_items);

      // Tell runtime system how many output items we produced.
      return noutput_items;
}
```

Going through details, you should get something similar to this at the end:
![ex2_grc](https://raw.githubusercontent.com/pcotret/gr-tutorial/master/files/img/ex2_grc.png)
![ex2_plot](https://raw.githubusercontent.com/pcotret/gr-tutorial/master/files/img/ex2_plot.png)