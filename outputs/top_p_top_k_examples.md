# Top-p/Top-k Sampling Experiment Results

## Experiment Details
- **Prompt**: "The best way to learn programming is"
- **Configurations tested**: 4
- **Runs per configuration**: 1
- **Model**: Hugging Face GPT-2

## Results

### Top-p 0.3

**Result**: to learn how to program. I'm not saying that you should learn programming. I'm saying that you should learn programming.

The best way to learn programming is to learn how to program. I'm not saying that you should learn programming. I'm saying that you should learn programming.

I'm not saying that you should learn programming. I'm saying that you should learn programming.

**Length**: 62.0 words

### Top-p 0.9

**Result**: to learn and learn.

You'll learn:

What to do

What to avoid

What to avoid in the future

How to make your programming work

This course teaches how to be creative in your programming and make it work.

This course covers the following topics:

How to build your own

How to make your code

How

**Length**: 55.0 words

### Top-k 10

**Result**: to learn programming by watching it."

**Length**: 6.0 words

### Top-k 50

**Result**: to go to a school or start one, and learn all those languages, you can do it for free. There are a lot of tutorials out there, but the best way to learn programming is to go to a school or start one, and learn all those languages, you can do it for free. There are a lot of tutorials out there, but the best way to learn programming is to go

**Length**: 72.0 words

## Summary

**Response lengths by configuration**:
{'Top-k 10': 6.0, 'Top-k 50': 72.0, 'Top-p 0.3': 62.0, 'Top-p 0.9': 55.0}

**Key insights**:
- **Top-p 0.3**: More focused, conservative responses (nucleus sampling with small core)
- **Top-p 0.9**: Balanced creativity, includes most probable tokens
- **Top-k 10**: Very focused, only top 10 most likely next tokens
- **Top-k 50**: More diverse, considers top 50 tokens at each step
- Lower top-p/top-k values produce more predictable text
- Higher values allow more creative and diverse responses
