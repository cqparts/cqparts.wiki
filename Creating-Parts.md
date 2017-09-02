# `Part`s and `Assembly`s

A `Part` class is the programmatic conceptualisation of a physically atomic component of a larger device.
An `Assembly` class groups any number of `Part` and `Assembly` instances.
In other words, if the composition of a machine was listed as files and folders, the `Part` is the file, and the `Assembly` is the folder... simple.

So the distinction between the two is in the answer to the question:

> Can the thing you're modelling be pulled apart?

* if **yes**, it's an `Assembly`
* if **no**, it's a `Part`

## Creating a `Part`

```python
# TODO
```

## Creating an `Assembly`

```python
import cqparts

@cqparts.register_class
class Bar(cqparts.Assembly):
    # TODO stuff
```

## Adding a `Part` or `Assembly` to a library

Adding a part to a library just indexes it in accordance with the criteria you've configured so searching for 

You don't need to do this to use your class; you can simply use it as a standard python class.

```python
import cqparts
@cqparts.register_class(
    type='motor',
    class='dc',
    part_number='ABC123X',
)
class SomeMotor(cqparts.Assembly):
    def make(self):
        pass  # ... class content

motor_class = cqparts.find(part_number='ABC123X')  # returns SomeMotor
motor = motor_class(shaft_diameter=6)  # a SomeMotor instance
```

alternatively, you may want to do it outside the context of a decorator, like so...

```python
import cqparts
class _SomeMotor(cqparts.Assembly):
    pass  # class defined the same as above

SomeMotor = cqparts.register_class(
    type='motor',
    class='dc',
    part_number='ABC123X',
)
```

# Examples

## Gearbox Shaft

Let's consider a single shaft of a plastic gearbox for a kid's toy.
It is comprised of the following:
* low gear (a pre-existing `SpurGear` part with parameters giving it a large radius)
* high gear (a pre-existing `SpurGear` part with parameters giving it a small radius)
* shaft

```
TODO: image here
```

cool!, so it's an `Assembly`, right?
Well, not necessarily, it will be made out of plastic, so it's probably a single moulded part. This makes it atomic.
This all depends on your design, but I'm going to make this a `Part`

```python
# TODO
```

## TODO: more examples

```
TODO: one page per example? makes it a bit cleaner
```