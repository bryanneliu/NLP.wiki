## Prompts
Prompts are not specific to the OpenAI API but are the entry point for all LLMs.
Prompts are the input text that you send to the model, and they are used to instruct the model on the specific task you want it to perform.
For the ChatGPT and GPT-4 models, prompts have a chat format, with the input and output messages stored in a list.

## Tokens
Tokens are words or parts of words. A rough estimate is that 100 tokens equal approximately 75 words for an English text.
Requests to the OpenAI models are priced based on the number of tokens used: that is, the cost of a call to the API depends on the length of both the input text and the output text. 

## Parameters
### Temperature
Controls randomness. Lowering results in less random completions. As the temperature approaches zero, the model will become deterministic and repetitive.

**Explanations**: 
["temperature" is a parameter that controls the randomness (the balance between creativity and predictability) of the generated output.
1. Higher values of temperature allow for more randomness, resulting in diverse and creative completions.
2. Lower values reduce randomness, make the output more deterministic and focused.
3. Approaching Zero Makes the Model Deterministic ([dɪˌtɜːrmɪˈnɪstɪk], 不可逆转，不可抗拒的) and Repetitive ([rɪˈpetətɪv], 重复的): As you decrease the temperature to near zero, the model becomes more deterministic. It tends to choose the most likely option consistently, leading to more repetitive and predictable output.]

### Maximum length
The maximum number of tokens to generate shared between the prompt and completion. One token is roughly 4 characters for standard English text.

**Explanations**:
[This limit is shared between the initial prompt and the subsequent completion. Both the provided prompt and the generated text together contribute to this token limit.]
