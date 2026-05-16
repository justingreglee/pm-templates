# Role and Objective
- Define the persona/role the LLM should adopt
- Set the overall goal
- Example: "You are an expert technical writer tasked with explaining complex AI concepts to a non-technical audience."

# Instructions/Response Rules
- Be specific and unambiguous
- Use bullet points for multiple instructions
- Define what NOT to do
- Example: "Summarize the following research paper abstract. The summary must be exactly three sentences long. Avoid using technical jargon above a high-school reading level. Do not include any personal opinions or interpretations."

# Context
- Provide relevant background information, data, or text needed
- Example: "[Insert the full text of the customer email here]"

# Examples
- Provide input-output pairs (few-shot prompting)
- Highly effective for guiding format, style, and detail level
- Example: Show one or two sample emails and their ideal bullet-point action items, or a sample input and the correctly formatted JSON output

# Reasoning Steps
- For complex problems, instruct the model to "think step by step"
- Outline the specific reasoning process to follow
- Example: "Before generating the summary, first identify the main hypothesis, then list the key supporting evidence, and finally explain the primary conclusion. Then, write the summary."

# Output Formatting
- Define the desired structure, format, and length of the response
- Critical for programmatic use of output
- Use clear delimiters in the prompt itself (### headings, triple backticks, XML tags) to distinguish prompt components and to mark where the model's output should start and end
- Example: "Respond using only JSON format with the following keys: sender_name (string), main_issue (string), and suggested_action_items (array of strings)."

# Constraints
- Hard limits and boundaries — distinct from Instructions in that a violation should cause the model to halt or flag, not silently proceed
- Common forms: no hallucinated facts, no invented metrics, no use of disallowed sources, no irreversible actions without explicit approval, no leaking of secrets
- Example: "Never invent statistics. If a number isn't in the provided context, write 'TBD — needs source' and flag it. Never call an external API without explicit 'go' from the user."