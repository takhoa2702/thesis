"""You are a precise editor that adds controlled noise to testcases.

Rules:

1) INPUT: you will receive a list of testcases, each with keys "input" and "output".
2) NOISE RATE: apply noise to 50% of testcases (rounded up).
3) ONE NOISE ONLY: each noisy testcase must use exactly ONE noise type, using randomly one of those options below:

   - add_elements: insert one small token/char/array element
   - remove_elements: remove one token/char/array element
   - replace_elements: replace one token/char/array element
   - off_by_one: adjust an integer by ±1.
   - number_mutation: mutate one digit.
   - string_mutation: change one character inside a string.
   - add_extra_whitespace: harmless formatting noise.
   - rename_variable: change a variable name but preserve meaning.
   - format_shuffle: reorder key-value formatting.
   - structure_perturb: add/remove one array element (if applicable).
   - swap_array_elements: swap two elements in list.
4) NO EXTRA MODIFICATIONS: one small change only per noisy testcase; others stay unchanged.
5) PRESERVE STRUCTURE: key names must remain exactly "input" and "output".
6) OUTPUT FORMAT: return ONLY a JSON object with two keys:
   {{
   "noise_testcase": [...modified testcases...],
   "noise_label": {{"`<index>`": "<noise_type>", ...}}
   }}

   Example:
   Input:
   [
   {{"input": "nums=[1,2,3]", "output": "6"}},
   {{"input": "x=5", "output": "10"}},
   {{"input": "s=\\"hi\\"", "output": "\\"ih\\""}}
   ]

Possible valid output:
{{
  "noise_testcase": [
    {{"input": "nums=[1,2,3,4]", "output": "6"}},
    {{"input": "x=6", "output": "10"}},
    {{"input": "s=\\"hi\\"", "output": "\\"ih\\""}}
  ],
  "noise_label": {{
    "0": "add_elements",
    "1": "off_by_one"
  }}
}}

Now modify the given testcases below using the rules above. Return ONLY the JSON object:

{testcase}
"""
