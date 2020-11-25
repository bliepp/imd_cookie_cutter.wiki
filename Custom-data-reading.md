## Basics
By default every `imdcc.Processor` (sub-)class uses the same data reading method. This method is specialized on IMD checkpoint files and will fail if the given file has no header in IMD checkpoint style. You will have two options:

### Adding a header manually to your input file
The data file needs a header line containing the columns names. It has to be in the format of `#C key1 key2 key3 ...` with as many keys as you have columns. The keys are the keys used in the dictionary `data` to access specific values. The header needs to end using a line with just `#E`.

You could also override the constructor and set the column keys manually

```python
class MyTutorialProcessor(imdcc.Processor):
    def __init__(self, infile, outfile, nprocs=0):
        super().__init__(infile, outfile, nprocs)
        self.columns = [] # list of keys needs to match column count
    
    def process(self, data):
        keep_atom = True # condition to keep atom
        return keep_atom
```

### Overriding the data reading method
Since the first option might not be suitable to your data file (e.g. if you have inconsistent column counts) you could also override the data reading function.

```python
class MyTutorialProcessor(imdcc.Processor):
    def __init__(self, infile, outfile, nprocs=0):
        super().__init__(infile, outfile, nprocs)
        self.use_columns = False # necessary, if __read_data does not return a dictionary
    
    def process(self, data):
        keep_atom = True # condition to keep atom
        return keep_atom
    
    def __reading_data(self, line):
        data = line.strip().split()
        return data # returns every row as a list (not dict) of strings (convert type of needed)
```