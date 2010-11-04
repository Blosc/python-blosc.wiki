# Welcome to the python-blosc project wiki!

## What it is

Blosc ([[http://blosc.pytables.org]]) is a high performance compressor
optimized for binary data.  It has been designed to transmit data to
the processor cache faster than the traditional, non-compressed,
direct memory fetch approach via a memcpy() OS call.

Blosc works well for compressing numerical arrays that contains data
with relatively low entropy, like sparse data, time series, grids with
regular-spaced values, etc.

`python-blosc` is a Python package that wraps it.

## Building

Assuming that you have a C compiler installed, do:

```sh
$ python setup.py build_ext --inplace
```

This package supports Python 2.6, 2.7 and 3.1 or higher versions.

## Testing

After compiling, you can quickly check that the package is sane by
running:

```sh
$ PYTHONPATH=.   (or "set PYTHONPATH=." on Win)
$ export PYTHONPATH=.  (not needed on Win)
$ python blosc/toplevel.py  (add -v for verbose mode)
```

## Installing

Install it as a typical Python package:

```sh
$ python setup.py install
```

## Usage

Some basic examples:

```python
# Let's create a NumPy array with 80 MB full of data
>>> import numpy as np
>>> a = np.linspace(0, 100, 1e7)
>>> bytes_array = a.tostring()  # get a bytes stream

# Blosc as a very fast compressor
>>> import zlib
>>> %time zpacked = zlib.compress(bytes_array)
CPU times: user 7.66 s, sys: 0.04 s, total: 7.70 s
Wall time: 7.72 s
>>> import blosc
>>> %time bpacked = blosc.compress(bytes_array, typesize=8)
CPU times: user 0.20 s, sys: 0.03 s, total: 0.23 s
Wall time: 0.02 s  # ~ 4 GB/s and 400x faster than zlib

# ... that is optimized for compressing binary data ...
>>> len(zpacked)
52994692
>>> len(bytes_array) / float(len(zpacked))
1.5095851486409242   # zlib achieves a 1.5x compression ratio
>>> len(bpacked)
8040187
>>> len(bytes_array) / float(len(bpacked))
9.9500173316864391   # blosc reaches almost a 10x compression ratio

# Blosc is also extremely fast when decompressing
>>> %time bytes_array2 = zlib.decompress(zpacked)
CPU times: user 0.62 s, sys: 0.02 s, total: 0.64 s
Wall time: 0.64 s
>>> %time bytes_array2 = blosc.decompress(bpacked)
CPU times: user 0.15 s, sys: 0.06 s, total: 0.20 s
Wall time: 0.02 s   # ~ 4 GB/s and 30x times faster than zlib

# You can pack and unpack NumPy arrays very easily too:
>>> packed = blosc.pack_array(a)
>>> a2 = blosc.unpack_array(packed)
>>> np.alltrue(a == a2)
True
```

[using a machine with 8 physical cores with hyperthreading and the IPython shell for the
`%time` magic command]

## Documentation

Please refer to docstrings.  Start by the main package:

```python
>>> import blosc
>>> help(blosc)
```

and ask for more docstrings in the referenced functions.

## Mailing list

There is an official mailing list for Blosc at:

[[http://groups.google.es/group/blosc]]


That's it!  Good luck, and let us know of any bugs, suggestions,
gripes, kudos, etc. you may have.
