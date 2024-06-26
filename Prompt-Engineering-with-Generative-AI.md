# What is a prompt?
The input you give to generate a desired output, in simple words it is an ask to get the result.

# What is Prompt Engineering?
Prompt Engineering is an art and science of designing effective prompts or instructions to desired responses, better the questions betters the answers. We usually use the prompt engineering to get more accurate, precise, creative and domain-specific responses. Better the context we build in the prompt, we get the better answers generated.

# Importance of Prompt Engineering
* Improving the results and validating the result relevance
* Controlling AI Characteristics
* Helping with difficult tasks
* Advanced Functionalities
* Improved user interactions
* Mastering the Verbosity and Controlling the tone

Prompt Engineering helps to overcome or eliminate some of the common challenges like 
* Model bias : Since the models are trained on wide variety of data on the web, there are high chances you may see biased results, this may be limited by better prompt techniques
* Unpredictability : Generative AI text based models are doing predictions based on the prompt input, it generate better results with good prompts
* Lack of real world knowledge : Models does not have real world data, so better we input the prompt with context we see better results.
* Language and Culture nuances : Language and other nuances can generate different results, providing better context will help for good results.

# Commonly heard playground parameters or Gen AI parameters
* Model : Generative AI models like gpt-4, gpt-3.5, gpt-4-turbo etc. Model selected will determine some of the below mentioned parameters.
* Temperature : This parameter determines how creative or variable the responses are, higher the temperature the more creative the responses.
* Maximum Length : Controls the length of the responses
* Stop Sequences : Stop the response after a certain sequence of characters, such as a period or semicolon.
* Top P : Controls the diversity of the words, 0.3 means its considered 30 % of the words from the available pool.
* Frequency Penalty : Controls the likelihood of repeating the same line verbatim
* Presence penalty : Controls the likelihood of talking about new topics.

# Anatomy of a Prompt:
While writing any prompt we should consider the below pointers
* Define a persona - what role should the model play?
* Instructions - what should the model do? this typically starts with an action word.
* Input Content - Text to be processed by the model.
* Format : Requirements around the format of the response like display in a single para or as bullet points or summary etc.
* Additional Information :  Any other helpful context/constraints about the query or background about the question will be help model to generate precise responses.

# Prompt Techniques:
* Zero-shot and Few-shot prompting - Simple prompt, general prompt with any information to prompt the model, where as few short prompt you will provide some context of what we are asking to do
* Chain of thought - Solve Complex problems by split into chain of prompts 
Generated Knowledge - Provide the data and train with own data
* Prompt by examples - Text: 'How are you doing today' Tone: Neutral. Text: 'Hope you are having wonderful day' Tone: Excited.
* Instruction Prompting
***

lets see how we can do Text Summarization using some of the techniques

### Separate instructions from the input content
### Example 1
Summarize about Mahatma Gandhi from the below text in the form of bullet points

( ### or """ or --- as a delimiters )

Mohandas Karamchand Gandhi (2 October 1869 – 30 January 1948) was an Indian lawyer, anti-colonial nationalist and political ethicist who employed nonviolent resistance to lead the successful campaign for India's independence from British rule. He inspired movements for civil rights and freedom across the world. The honorific Mahātmā (from Sanskrit 'great-souled, venerable'), first applied to him in South Africa in 1914, is now used throughout the world.[2]

Born and raised in a Hindu family in coastal Gujarat, Gandhi trained in the law at the Inner Temple in London and was called to the bar in June 1891, at the age of 22. After two uncertain years in India, where he was unable to start a successful law practice, Gandhi moved to South Africa in 1893 to represent an Indian merchant in a lawsuit. He went on to live in South Africa for 21 years. There, Gandhi raised a family and first employed nonviolent resistance in a campaign for civil rights. In 1915, aged 45, he returned to India and soon set about organising peasants, farmers, and urban labourers to protest against discrimination and excessive land-tax.

Assuming leadership of the Indian National Congress in 1921, Gandhi led nationwide campaigns for easing poverty, expanding women's rights, building religious and ethnic amity, ending untouchability, and, above all, achieving swaraj or self-rule. Gandhi adopted the short dhoti woven with hand-spun yarn as a mark of identification with India's rural poor. He began to live in a self-sufficient residential community, to eat simple food, and undertake long fasts as a means of both introspection and political protest. Bringing anti-colonial nationalism to the common Indians, Gandhi led them in challenging the British-imposed salt tax with the 400 km (250 mi) Dandi Salt March in 1930 and in calling for the British to quit India in 1942. He was imprisoned many times and for many years in both South Africa and India.

### Example 2
Summarize the below code into short paragraphs

{ ### }

{code to be explained}

### Example 3
Extract the text from the below
Important Phrase: []
Important words: [,]
Cities: [,]

{```}

{Text content}

### Example 4
Extract the important key words from the blog for SEO or content optimization

{ ### }

{blog}

### Example 5
Text classification - Determine the sentiment of the content

{ ### }

Content: Hope you are feeling great?

### Example 6
Conversations - Build the conversations with model, to make the conversions interesting set the temperature to possible high way to see various creative responses.

### Example 7
Code Generation - 
 C#
 Write a code find the factorial of a number 

### Example 8 - Prompt for Code generation for content as mentioned below, if you remove the """ it will follow the mentioned text instructions
"""
1. Create a list of names
2. Create a list of cities
3. Combine the names with cities
"""

### Example 9 - The below example fixes the bugs in the code and generate the code output. Said that user need to validate the result
##### Fix the bugs in the code
#### Buggy code
{code}
#### Fixed code

### Example 10 - Prompt by examples
Statement: 'It takes a couple of days to complete the work' Question: Can you tell me expected time of completion? Statement: 'The cake is delicious' Question: ?













