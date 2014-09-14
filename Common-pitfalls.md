# Deleting generators
Deleting selected generators from a `t2data` object has to be done a little carefully. If you try to loop over the generator list and delete the generators you don't want, like this:

```python
dat = t2data('mydata.dat')
# this code won't work:
for gen in dat.generatorlist:
  if gen.name.startswith('r'):
    dat.delete_generator((gen.block, gen.name))
```
it won't work. The reason is that the `delete_generator()` method is altering the list you are iterating over