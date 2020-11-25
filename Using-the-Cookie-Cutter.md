## Basics
Inheriting from the `Processor` class might be the simplest and easiest way to use the imd_cookie_cutter. This way you only need to override one method/function utilizing the functionality that was implemented previously (such as multiprocessing, data handling, etc). Import `imd_cookie_cutter` as `imdcc` and create a child class of `imdcc.Processor`.

```python
import imd_cookie_cutter as imdcc

class MyTutorialProcessor(imdcc.Processor):
    pass # this class is abstract
```

## Overriding the processing algorithm
Since `imdcc.Processor` is an abstract class you will need to override the abstract methods to create valid instances of this class. Luckily there's only one abstract method you need to override. The method `process` is the method used to determine if an atom should be kept, deleted or changed and is called for every atom in your checkpoint file. Its parameters are the obligatory `self` and the atom's data. By default, `data` is a dictionary with keys based on IMD checkpoint headers. If you use something else than IMD you need to apply valid headers to your checkpoint files in the format `#C key1 key2 key3 ...` or override the `__read_data` method. More on that in the tutorial [Custom data reading](../wiki/Custom-data-reading).

```python
class MyTutorialProcessor(imdcc.Processor):
    def process(self, data):
        keep_atom = True # condition to keep atom
        return keep_atom
```

It's important to notice that the return value determines if the atoms are kept. There's no need to return the modified data.

### Running your custom cookie cutter
Now that the inherited class produces valid objects it can be executed without a problem. Before running your cookie cutter you need to instantiate an object from it. Its initialization parameters are an input file, an output file and optionally the number of processes (`nprocs`) for multiprocessing (optional). Please use a `with` statement to open the input and output files to ensure that the files are closed afterwards. You could use cascading (or comma separated) `with` statements but using `ExitStack()` looks much cleaner. The processor runs with `my_processor.execute()` or, since it's a functor, too, with `my_processor()`. Its arguments are the number of processes (`nprocs`, again) and if additional info should be printed to the terminal (`verbose`, e.g. a progress bar). Both arguments are optional.

```python
from contextlib import ExitStack

with ExitStack() as stack:
        infile = stack.enter_context(open("my_input_file.chkpt", "r"))
        outfile = stack.enter_context(open("my_output_file.chkpt", "w"))

        my_processor = MyTutorialProcessor(infile, outfile)
        my_processor(verbose=True) # aka. my_processor.execute(*args)
```

## Modifying the atom's data
Since the `data` parameter is a dictionary by default it is passed by reference. Therefore changing data is pretty simple. There's no need to return the modified data.

```python
class MyTutorialProcessor(imdcc.Processor):
    def process(self, data):
        data["type"] = 1 # overriding every atom's type to 1
        return True # keep all atoms
```

## Using Selectors
Using a Selector is pretty simple. Instantiate a Selector of your choice in the process class and use its `contains` method to check if the atom is inside the Selector volume. You can choose between `imdcc.BoxSelector()`, which takes the origin position (`imdcc.Vector<N>D`) and the size (`imdcc.Vector<N>D`) as an argument, and `imdcc.SphereSelector()`, which takes the origin position (`imdcc.Vector<N>D`) and the radius (`int`/`float`) as an argument. Of course you could write your own Selector class. For a tutorial see [Custom Selectors](../wiki/Custom-Selectors).

```python
class MyTutorialProcessor(imdcc.Processor):
    def process(self, data):
        pos = imdcc.Vector3D(data["x"], data["y"], data["z"])
        sphere = imdcc.SphereSelector(
            imdcc.Vector3D(0, 0, 0), # origin
            10 # radius
        )
        return sphere.contains(pos) # keep all atoms located in the sphere's volume
```

This may be the condition to keep the atom and prevent it from being deleted. Working with boolean values makes the process versatile. For example, if you want to punch a hole in your atom configuration use `not myselector.contains(pos)`. A few other examples:

```python
s1 = imdcc.WhateverSelector()
s2 = imdcc.WhateverOtherSelector()

hole = not s1.contains(pos)
intersection = s1.contains(pos) and s2.contains(pos)
combination = s1.contains(pos) or s2.contains(pos)
```

Of course, the results of the `contains` method may be used for other things, e.g. for changing the type:

```python
if s1.contains():
    data["type"] = 1
```

### Using multiple selectors
Instead of combining multiple Selectors manually one could utilize lists (or sets) and its comprehensions with `any` or `all` functions. This allows for the code too look cleaner.

```python
s1 = imdcc.WhateverSelector()
s2 = imdcc.WhateverOtherSelector()

myset = {s1, s2}

intersection = all({s.contains(pos) for s in myset})
combination = any({s.contains(pos) for s in myset})
```

Since sets only store identical values once `all` and `any` work fine with sets, which have a maximum of two unordered values for boolean values. Other (probably custom) functions might not work with a set. In this case you will need a list with a list comprehension.

## A word about efficiency
This module is designed to work very memory efficient since it will never load the whole configuration file into memory but only the current line. Since the above examples instantiate the needed Selectors again and again for every line a more efficient way to implement them would be to define them in the `__init__` method like the following example demonstrates. A [detailed example](../../blob/main/examples/ball_on_fixed_ground.py) of that can be found in the example folder of the code repository.

```python
class MyTutorialProcessor(imdcc.Processor):
    def __init__(self, infile, outfile, nprocs=0):
        super().__init__(infile, outfile, nprocs)
        self.my_selector = imdcc.WhateverSelector()
    
    def process(self, data):
        pos = imdcc.Vector3D(data["x"], data["y"], data["z"])
        return self.my_selector.contains(pos) # keep all atoms located selector
```
