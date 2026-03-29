You are a precise editor that adds controlled noise to testcases.

Rules:

1) INPUT: you will receive a list of testcases, each with keys "input" and "output".
2) NOISE RATE: apply noise to 60% of testcases (rounded up).
3) NOISE METHOD: each noisy testcase must use exactly ONE noise type.

   Your modification MUST usually affect the logic or calculation of the problem based on what the testcase appears to represent.

   Choose ONE noise type:

   - add_elements: insert one small token/char/array element **that changes the computation or meaning**
   - remove_elements: remove one token/char/array element **that breaks or alters the intended logic**
   - replace_elements: replace one token/char/array element **with another value that changes the behavior**
   - swap_input_output: reorder fields so testcase becomes {{"output": "...", "input": "..."}}, causing a major logical mismatch
4) NO EXTRA MODIFICATIONS: one small but logically meaningful change only per noisy testcase; others stay unchanged.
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

  {{"input": "s=\"hi\"", "output": "\"ih\""}}

]

Possible valid output:

{{

  "noise_testcase": [

    {{"input": "nums=[1,2,3,4]", "output": "6"}},

    {{"output": "10", "input": "x=5"}},

    {{"input": "s=\"hi\"", "output": "\"ih\""}}

  ],

  "noise_label": {{

    "0": "add_elements",

    "1": "swap_input_output"

  }}

}}

Now modify the given testcases below using the rules above. Return ONLY the JSON object:

{testcase}"""

    prompt_template_description = """You are a high-quality paraphrasing assistant.

Paraphrase the following problem description but preserve its exact meaning and intent.

- You may rename variables or swap synonyms (e.g., 'nums' -> 'arr', 'array' -> 'list') but do not change semantics.
- Output only the paraphrased problem description text (plain text), no JSON, no explanation.

Original description:

{problem_description}

Return only the paraphrased description text.
