### PEP scope

[@ximaera](https://github.com/ximaera): Should we mark some sections of the PEP as optional?
Or should we only propose the part with the literals?

### Mapping method

[@nazarov-tech](https://github.com/nazarov-tech/): we should define a single convenient method of mapping. Allowing us to tell with 100% certainty:
1. which units we would take, and which we would ignore
1. what we do in case of naming collision (single abbreviation could mean two things)

### Literals vs functions

[@nazarov-tech](https://github.com/nazarov-tech/): this is again about the scope. And I personally don't like the idea of bringing multiple methods to do one things. Besides, there's already a lot of good packages in Python that allow work with units: [pint](http://pint.readthedocs.io/en/latest/).

### Two types of conversion

```python
assert 5h == 5 * 60       # 1st type: big units to small
assert 120mph == 193.121  # 2nd type: one units to the other
```

Should we support both or only one? Is there any other types?

### Increasing vs decreasing conversion

[@nazarov-tech](https://github.com/nazarov-tech/): this is not much obvious. Should `1024 KB` be converted to `1024 * 1024` (bytes) or to `1` (megabytes)?