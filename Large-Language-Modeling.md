# LLM
* https://arxiv.org/pdf/2303.18223.pdf
* https://github.com/karpathy/minGPT/tree/master/mingpt
* https://arxiv.org/pdf/2311.02089.pdf
* https://arxiv.org/pdf/2308.14296.pdf

## Prompts
Prompts are not specific to the OpenAI API but are the entry point for all LLMs.
Prompts are the input text that you send to the model, and they are used to instruct the model on the specific task you want it to perform.
For the ChatGPT and GPT-4 models, prompts have a chat format, with the input and output messages stored in a list.

## Tokens
Tokens are words or parts of words. A rough estimate is that 100 tokens equal approximately 75 words for an English text.
Requests to the OpenAI models are priced based on the number of tokens used: that is, the cost of a call to the API depends on the length of both the input text and the output text. 
