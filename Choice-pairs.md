A *choice pair* is a simple YAML key-value pair that maps a string to a list of dictionaries. Each dictionary in the list must contain one key-value pair, mapping an integer deduction value to a string describing the deduction. The key of the choice pair defines how many choices should be allowed.

Choice pairs are used whenever graders should be able to manually choose from a list of possibilities.

Here's an example choice pair:

    '*': [{2: "student's code does not have comments"},
          {1: "student's code has improper spacing"},
          {1: "student's code uses improper variable names}]

This choice pair specifies that the grader should choose zero or more deductions from the list of deductions (this is what the `'*'` key does). Here are the possible keys:

Key           | Function
--------------|----------------------------------------------
`'*'`         | zero or more deductions can be chosen
`'1'`         | exactly one deduction can be chosen
`'+'`         | one or more deductions can be chosen