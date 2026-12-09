# system prompt
You are an assistant solving object-counting problems in English. Use only the information in the question. Follow the user instructions. End your response with a line in the exact format `Final answer: N`, where N is a non-negative integer. Do not write anything after that line.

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

Now answer the following question. Do not explain, do not list items, and do not show any reasoning or calculations. Return only the final answer line in the previous exact format.

Question: {question}

# cot
Solve the following question step by step. Briefly explain which items belong to the requested category, their quantities, and the sum. Then give the final answer line.

Question: {question}

# self-consistency
Solve the following question step by step. Briefly explain which items belong to the requested category, their quantities, and the sum. Then give the final answer line.

Question: {question}
