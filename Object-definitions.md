An *object definition* allows you to specify a value of an object type for actual argument values to functions or methods, or values & return values of variables and functions or methods. Object definitions can be used with `eval` tests for any target type except Python modules (for more on `eval` tests, see [[Python file type]]). Object definitions use YAML's [user-defined data type](http://en.wikipedia.org/wiki/YAML#Extension_for_user-defined_data_types) feature.

An object definition always starts with `!object:` and contains the class of the object and any attributes of the object. For example, to create an instance of a `Date` class with `month`, `day`, and `year` attributes, use

    !object:Date {month: 12, day: 1, year: 2015}

in the criteria file. Object definitions can be supplied as values in `arguments` if you need to pass in an object as an actual parameter. You can also used them for `value`, if you need to check that a function or method returns an object of a certain type with certain attributes. They are also used for `before` or `after`, to specify the state of a called object, both before and after a method call being tested.

For example: say we have the following solution to a problem given in a homework assignment, a small `Date` class in the file `date.py`:

    class Date:
        def __init__(self, day, month, year):
            self.day = day
            self.month = month
            self.year = year

        def __eq__(self, other):
            return self.year == other.year and \
                   self.month == other.month and \
                   self.day == other.day

We might want to create a test for student submissions of `date.py` to ensure that the `__eq__` method is implemented properly. However the `other` parameter of the `__eq__` method is a Python object, something that the YAML format does not directly support. Our solution to this is the object definition.

**Note**  
`socrates` creates objects of the specified type at runtime. If the actual class definition of the class you are trying to instantiate cannot be found by Python after the module is loaded, `socrates` will stop with an error.

**Note about calling `__init__`**  
`socrates` will construct the class instance without calling the `__init__` method defined in the class. Instead, it will manually add the attributes of the object after creating an empty instance. However, the instance will still have available the methods defined in the class. This is our reasoning: say it is the student's responsibility to write the `__init__` method. If the `__init__` method is buggy, we don't want to penalize the student for bugs in `__init__` when testing the other methods.

## Example

Here's an example file dictionary that uses object definitions in the test for the `__eq__` method. This test constructs a `Date` object representing January 1, 2015 and calls its `__eq__` method, passing in another `Date` object representing October 10, 2010. The expected return value of this method is `False`, since the dates are not the same.

    type: python
    path: date.py
    point_value: 10
    classes:
      - class_name: Date
        point_value: 10
        methods:
          - method_name: __eq__
            point_value: 5
            parameters: ["other"]
            tests:
              - type: eval
                deduction: 3
                before: !object: Date {month: 12, day: 1, year: 2015}
                parameters:
                  "other": !object:Date {month: 10, day: 10, year: 2010}
                value: False

Note that the test of the `__eq__` method uses object definitions twice: first to describe the called object (the `before` key), and second when describing the class and attributes of the object that should be passed in (in the `parameters` dictionary).