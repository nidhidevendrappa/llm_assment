# Stop/Max Tokens Experiment Results

## Experiment Details
- **Prompt**: "The future of technology will"
- **Token configurations tested**: 4
- **Runs per configuration**: 1
- **Model**: Hugging Face GPT-2

## Results

### Max 20 tokens

**Result**: mean that people are forced to innovate and that they may not be able to find their way around.

**Length**: 19.0 words

### Max 50 tokens

**Result**: not be easy.

What will you do about it? Should you stop?

I think companies will have to learn how to manage their business. They need to learn how to do business in a predictable way, and how to manage their

**Length**: 41.0 words

### Stop at period

**Result**: dictate an increasingly complex and costly set of technical and governance decisions — all at the cost of massive government spending and massive revenues for the government

**Length**: 27.0 words

### Stop at 'and'

**Result**: be determined by the actions of the various stakeholders

**Length**: 9.0 words

## Summary

**Response lengths by token setting**:
{'Max 20 tokens': 19.0, 'Max 50 tokens': 41.0, "Stop at 'and'": 9.0, 'Stop at period': 27.0}

**Key insights**:
- **Max 20 tokens**: Very short, incomplete responses
- **Max 50 tokens**: Moderate length, usually complete thoughts
- **Stop at period**: Natural sentence boundaries, varies by content
- **Stop at 'and'**: Stops mid-sentence at conjunctions
- Max tokens provide hard limits while stop sequences offer natural breaking points
- Stop sequences are useful for structured outputs and dialogue systems
