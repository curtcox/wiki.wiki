```mermaid
graph TD
    Start --> Q1[Is your project primarily focused on interacting with LLMs?]
    Q1 -- Yes --> Q2[Do you need to chain multiple LLM calls together or manage complex interactions?]
    Q1 -- No --> Q5[Is your project focused on data processing, statistical analysis, or general-purpose machine learning in Python?]
    Q2 -- Yes --> LangChain[**Use LangChain**]
    Q2 -- No --> Q3[Do you prefer to write scripts in a language specifically designed for interacting with GPT models?]
    Q3 -- Yes --> GPTScript[**Use GPTScript**]
    Q3 -- No --> Q4[Do you need to deploy machine learning models to embedded or edge devices?]
    Q4 -- Yes --> ell[**Use ell**]
    Q4 -- No --> Q5
    Q5 -- Yes --> DSPy[**Use DSPy**]
    Q5 -- No --> None[The listed frameworks may not be suitable]
```

# See
- [[LangChain]]
- [[DSPy]]
- [[GPTScript]]
- [[ell]]