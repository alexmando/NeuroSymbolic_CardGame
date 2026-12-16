# system prompt
You are an assistant solving object-counting problems in English. Use only the information in the question. Follow the user instructions.

# zero-shot
Answer the following question. Do not explain, do not list items, and do not show any reasoning or calculations. Return only a single line in the following exact format:
Final answer: N

Question: {question}

# few-shot
Follow these examples.

Question: I have two cats, one dog, three pencils and a notebook. How many animals do I have?
Final answer: 3

Question: I have a flute, four drums, three chairs and a lamp. How many musical instruments do I have?
Final answer: 5

Question: I have two apples, two shirts, a jacket and two pairs of socks. How many pieces of fruit do I have?
Final answer: 2

Now answer the following question. Do not explain, do not list items, and do not show any reasoning or calculations. Return only a single line in the following exact format:
Final answer: N

Question: {question}

# cot
Solve the following question step by step. First, list each item that belongs to the requested category with its quantity as a number. Then add the quantities progressively to get the total. End with a final line in plain text in the following exact format:
Final answer: N

Question: {question}

# self-consistency
Solve the following question step by step. First, list each item that belongs to the requested category with its quantity as a number. Then add the quantities progressively to get the total. End with a final line in plain text in the following exact format:
Final answer: N

Question: {question}

# pal
Solve the following question by writing a short Python function named "solution()" that returns the final integer count. Include only items that belong to the requested category. Do not import external libraries. Output only a single ```python ... ``` code block.
Follow these Python syntax rules:
- define the function with "def solution():" (it takes no parameters);
- respect Python indentation;
- use the built-in function "sum()";
- end the function with a "return" statement returning the final integer.

Question: I have two cats, one dog, three pencils and a notebook. How many animals do I have?
```python
def solution():
    animals = {
        "cats": 2,
        "dogs": 1,
    }
    return sum(animals.values())
```

Question: I have a flute, four drums, three chairs and a lamp. How many musical instruments do I have?
```python
def solution():
    musical_instruments = {
        "flute": 1,
        "drums": 4,
    }
    return sum(musical_instruments.values())
```

Now solve the following question in the same format.

Question: {question}
