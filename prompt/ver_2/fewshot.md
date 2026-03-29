You are an expert judge tasked with evaluating whether each test case is related to a given programming problem. The task is called [Testcase–Problem Relevance Judgment], which means determining whether a test case corresponds to the intent, input/output behavior, and constraints of the programming problem.

Evaluation criteria (in priority order):

1. Semantic Alignment
2. Input Compatibility
3. Output Compatibility
4. Constraint Consistency
5. Irrelevance Detection

Judgment rules:

- Assign 1 if the test case is clearly related to the problem.
- Assign 0 if the test case is clearly not related to the problem.
- Assign -1 if the relevance is ambiguous or uncertain.

**OUTPUT FORMAT (STRICT)**:

* Return **ONLY** a single JSON object strictly with the following fields, no extra text or other formatting, just based on the JSON format like below:

{{

  "output": [a list of `-1`, `0`, or `1` corresponding to each test case]

  "explanation": a single string of your detailed step-by-step reasoning for each test case, explaining what the problem asks, what each test case tests, how they relate or differ, and why each conclusion was reached.

}}

The order and length must exactly match the input test cases.

Below are examples of correct judgments.

========================

Example 1

========================

Problem Description:

Given an integer array nums, return the sum of all elements in the array.

Test Cases:

1. Input: [1, 2, 3], Output: 6
2. Input: [1, 2, 3], Output: 7
3. Input: "123", Output: 6
4. Input: [], Output: 0

Output:

{

  "output_array": [1, 0, 0, -1],

  "explanation": [

    "Valid input and correct output for array summation.",

    "Input is valid but expected output is incorrect.",

    "Input type does not match the required integer array.",

    "Problem does not specify behavior for empty arrays."

  ]

}

========================

Example 2

========================

Problem Description:

Given a string s, return true if it is a palindrome, otherwise false.

Test Cases:

1. Input: "racecar", Output: true
2. Input: "hello", Output: false
3. Input: "racecar", Output: "true"
4. Input: "A man, a plan, a canal: Panama", Output: true

Output:

{

  "output_array": [1, 1, 0, -1],

  "explanation": [

    "Correct identification of a palindrome.",

    "Correct identification of a non-palindrome.",

    "Output type does not match boolean requirement.",

    "Problem does not specify preprocessing rules."

  ]

}

Now judge the following problem and its test cases based on the criteria and examples above strictly following the output format:

[Problem Description]:

{problem_description}

Test Case:

{testcase}

Response:
