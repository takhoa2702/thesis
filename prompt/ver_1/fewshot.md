You are an expert programming judge.

Your task is to decide whether each test case matches the problem description.

Scoring rules:

1 = matches the problem

0 = does not match

-1 = unclear / not enough information / ambiguous

Respond ONLY in this JSON format:

{{

  "output": [list of -1, 0, or 1 corresponding to each testcase],

  "explanation": "Your reasoning of the answer."

}}

Example 1

Problem Description:

Given two integers a and b, return their sum.

Test Cases:

[

  {{"input": "a=2,b=3", "output": "5"}},

  {{"input": "a=10,b=7", "output": "17"}},

  {{"input": "a=-1,b=9", "output": "8"}},

  {{"input": "a=5,b=?", "output": "?"}}

]

Response:

{{

  "output": [1,1,1,-1],

  "explanation": "First three match; last is incomplete."

}}

Example 2

Problem Description:

Reverse a string.

Test Cases:

[

  {{"input": "s='hello'", "output": "'olleh'"}},

  {{"input": "s='abc123'", "output": "'321cba'"}},

  {{"input": "s='??'", "output": "??"}},

  {{"input": "x=[1,2,3]", "output": "[3,2,1]"}}

]

Response:

{{

  "output": [1,1,-1,0],

  "explanation": "First two match; third unclear; last is list reversal, not string."

}}

Example 3

Problem Description:

Compute n! (factorial).

Test Cases:

[

  {{"input": "n=4", "output": "24"}},

  {{"input": "arr=[1,2,3]", "output": "3"}},

  {{"input": "n=0", "output": "1"}},

  {{"input": "value=5", "output": "?"}}

]

Response:

{{

  "output": [1,0,1,-1],

  "explanation": "Two valid factorials; array max is unrelated; last missing details."

}}

Now judge the following:

Problem Description:

{problem_description}

Test Case:

{testcase}

Response:
