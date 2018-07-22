### PEP scope

[@ximaera](https://github.com/ximaera): Should we mark some sections of the PEP as optional?
Or should we only propose the part with the literals?

> Wherever possible, it is considered preferable to reduce the scope of a proposal

[source](https://www.python.org/dev/peps/pep-0001/#id38)

### Mapping method

[@nazarov-tech](https://github.com/nazarov-tech/): we should define a single convenient method of mapping. Allowing us to tell with 100% certainty:
1. which units we would take, and which we would ignore
1. what we do in case of naming collision (single abbreviation could mean two things)

http://abacus.bates.edu/~ganderso/biology/resources/writing/HTWabbr.html

### Literals vs functions

What could be the purpose of syntax via functions? And how exactly would it look like?

```python
>>> convert(120, 'mph', 'kmh')
193.121
```

or

```python
193.121.convert_from('mph')  # multiple points? doesn't look so good..
```

[@nazarov-tech](https://github.com/nazarov-tech/): this is again about the scope. And I personally don't like the idea of bringing multiple methods to do one things. Besides, there's already a lot of good packages in Python that allow work with units: [pint](http://pint.readthedocs.io/en/latest/).

### Two types of conversion

```python
assert 5h == 5 * 60       # 1st type: big units to small
assert 120mph == 193.121  # 2nd type: one units to the other
```

Should we support both or only one? Is there any other types?

### Space between the number and the unit abbreviation

```python
1 min  # with space
1min   # without space
```

Should we support both? (It makes sense since `1 min` should contain space, but not the `256K`.)

Though we would probably have to support only the space choice, because otherwise collisions with stuff like hex literals (`0x12AF`).

### Increasing vs decreasing conversion

[@nazarov-tech](https://github.com/nazarov-tech/): this is not much obvious. Should `1024 KB` be converted to `1024 * 1024` (bytes) or to `1` (megabytes)?


### The level on which we would convert

Say we have `2h` (two hours). We could convert it to:

```python
2 * 60              # minutes
2 * 60 * 60         # seconds
2 * 60 * 60 * 1000  # milliseconds
```

So what's the general rule? Where do we stop?

I suggest the rule to be _"convert to the smallest possible non-prefixed standard unit"_.

### Unit prefixes

Should we support [unit prefixes](https://en.wikipedia.org/wiki/Unit_prefix) in some way?

```python
>>> size = 5000 milli
>>> print (size)
5
```