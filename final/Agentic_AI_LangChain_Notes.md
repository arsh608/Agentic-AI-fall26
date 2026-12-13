# Agentic AI — LangChain Framework — Complete Notes

> 52 slides. Zyada tar wohi hai jo slides mein hai, extra kam se kam.
> Diagrams `LangChain_diagrams` folder mein hain, isliye wo folder is file ke saath hi rakhein.
> Source: docs.langchain.com/oss/python/langchain/overview

---

## PART 1 — Introduction (Slides 1–3)

- LangChain ek **open source framework** hai jis se **LLMs se chalne wali applications** banti hain.
- **Agents aur LLM-powered applications** banane ka **sabse aasaan tareeqa**.
- **10 se kam lines of code** mein **OpenAI, Anthropic, Google** waghera se connect ho sakte hain.
- **Pre-built agent architecture** aur **model integrations** deta hai, taa ke jaldi shuru ho aur LLMs aasaani se agents/apps mein lag jayein.
- LLMs ke saath sophisticated applications banane ki **backbone** banta ja raha hai.
- **Abstractions** deta hai taa ke models in cheezon mein integrate hon: **chatbots, question-answering systems, RAG (Retrieval-Augmented Generation) pipelines**.

> **Simple misaal (slide 3):** LangChain ko ek **toolkit / toolbox** samjho jis se ChatGPT jaisi apps banti hain. Sab kuch scratch se banane ki bajaye **ready-made parts (components)** milte hain, jin se aisi intelligent apps banti hain jo insaanon jaisa text samajh aur likh sakti hain.

---

## PART 2 — Why select LangChain? (Slide 4) — 3 reasons

| Reason | Matlab |
|---|---|
| **Simplicity** | Complex LLM interactions ko **reusable components** mein abstract karta hai |
| **Flexibility** | **Multiple LLM providers** (jaise OpenAI, Groq) ek **unified interface** se support |
| **Versatility** | **Generative AI** (jaise text generation) aur **Agentic AI** (autonomous systems) dono ke liye ideal |

---

## PART 3 — Related Tools (Slides 5–7)

- **LangSmith:** **Cloud platform** jo LangChain applications ki **debugging aur monitoring** karta hai.
- **LangGraph:** **Complex AI workflows** banane ka tool (advanced).

### LangGraph
- LangChain ka **extension**, jis se **complex workflows aur Agentic AI systems** bante hain.
- In systems mein aksar **multiple steps, decision-making processes**, ya **mukhtalif AI agents ke darmiyan interactions** hote hain.
- **Klarna, Replit, Elastic** jaisi companies isay use karti hain. LangGraph ek **low-level orchestration framework aur runtime** hai, jis se **long-running, stateful agents** build, manage aur deploy hote hain.

> **Misaal (slide 7):** Ek chatbot socho jo sirf jawab nahi deta balke **actions leta hai, decisions karta hai, aur doosre bots ko tasks delegate** karta hai. Aisa advanced setup LangGraph se banta hai.

---

## PART 4 — Install + Create an Agent (Slide 8)

```bash
pip install -U langchain
# Requires Python 3.10+
# pip install -qU "langchain[anthropic]"  to call the model
```
```python
from langchain.agents import create_agent

def get_weather(city: str) -> str:
    """Get weather for a given city."""
    return f"It's always sunny in {city}!"

agent = create_agent(
    model="claude-sonnet-4-5-20250929",
    tools=[get_weather],
    system_prompt="You are a helpful assistant",
)

# Run the agent
agent.invoke(
    {"messages": [{"role": "user", "content": "what is the weather in sf"}]}
)
```
**Samjho:**
- **Python 3.10+** chahiye.
- `get_weather` ek normal Python function hai jo **tool** ban jata hai. Uski **docstring** description ka kaam karti hai.
- `create_agent(model, tools, system_prompt)` se agent banta hai.
- `agent.invoke({"messages": [...]})` agent chalata hai. Input **messages ki list** hai, aur har message mein `role` aur `content` hota hai.

---

## PART 5 — Core Components (Slide 9) — 7

1. **Agents**
2. **Models**
3. **Messages**
4. **Tool**
5. **Short term memory**
6. **Streaming**
7. **Structured response**

---

## PART 6 — Agents (Slides 10–11)

- **Agents = language models + tools.** Aise systems jo **tasks par reason** karte hain, **decide karte hain kaunsa tool use karna hai**, aur **iteratively (baar baar)** solution ki taraf kaam karte hain.
- **`create_agent`** ek **production-ready agent implementation** deta hai.
- `create_agent` **LangGraph** use kar ke ek **graph-based agent runtime** banata hai.
  - **Graph = nodes (steps) + edges (connections)**. Ye define karte hain ke agent information kaise process karta hai.
  - Agent graph mein chalta hai aur nodes execute karta hai: **model node** (model ko call karta hai), **tools node** (tools execute karta hai), ya **middleware**.

![Agent loop graph](LangChain_diagrams/slide_11.png)

**Diagram (agent loop):**
- **input** → **model** (diamond, yahan faisla hota hai)
- model → **action** → **tools**
- tools → **observation** → wapas **model**
- model → **finish** → **output**

> Yani model ya to tool call karta hai (action), result dekhta hai (observation) aur phir sochta hai, ya kaam khatam kar ke output de deta hai. **Yahi ReAct loop hai** (Part 9).

---

## PART 7 — Model: Static vs Dynamic (Slides 12–17)

- **Model agent ka reasoning engine** hai.
- Model **multiple tareeqon** se specify ho sakta hai: **static** aur **dynamic** model selection.

### 7.1 Static Model
- Agent banate waqt **ek dafa configure** hota hai aur execution ke dauran **badalta nahi**.
- **Sabse common aur straightforward** approach.

**Tareeqa 1 — model identifier string:**
```python
from langchain.agents import create_agent
agent = create_agent("gpt-5", tools=tools)
```
- Model strings **automatic inference** support karti hain: `"gpt-5"` khud **`"openai:gpt-5"`** samjha jata hai.

**Tareeqa 2 — model instance (zyada control):**
```python
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI

model = ChatOpenAI(
    model="gpt-5",
    temperature=0.1,
    max_tokens=1000,
    timeout=30
    # ... (other params)
)
agent = create_agent(model, tools=tools)
```
- Model instances se configuration par **complete control** milta hai. Inhein tab use karein jab specific parameters set karne hon: **temperature, max_tokens, timeouts, base_url**, aur doosri provider-specific settings.

### 7.2 Chat Models (Slide 15)
![Chat models](LangChain_diagrams/slide_15.png)

- **Chat models** wo language models hain jo **messages ki sequence ko input** lete hain aur **messages hi output** dete hain. Traditional plaintext LLMs aisa nahi karte.
- Featured providers ki table:

| Model | Tool calling | Structured output | JSON mode | Local | Multimodal |
|---|---|---|---|---|---|
| **ChatAnthropic** | ✅ | ✅ | ❌ | ❌ | ✅ |
| **ChatOpenAI** | ✅ | ✅ | ✅ | ❌ | ✅ |
| **AzureChatOpenAI** | ✅ | ✅ | ✅ | ❌ | ✅ |

### 7.3 Dynamic Model
- **Runtime par** current **state aur context** dekh kar model select hota hai.
- Is se **sophisticated routing logic** aur **cost optimization** possible hoti hai.
- Iske liye **`@wrap_model_call`** decorator se **middleware** banaya jata hai jo request mein model badal deta hai.

```python
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_model_call, ModelRequest, ModelResponse

basic_model = ChatOpenAI(model="gpt-4o-mini")
advanced_model = ChatOpenAI(model="gpt-4o")

@wrap_model_call
def dynamic_model_selection(request: ModelRequest, handler) -> ModelResponse:
    """Choose model based on conversation complexity."""
    message_count = len(request.state["messages"])
    if message_count > 10:
        # Use an advanced model for longer conversations
        model = advanced_model
    else:
        model = basic_model
    return handler(request.override(model=model))

agent = create_agent(
    model=basic_model,  # Default model
    tools=tools,
    middleware=[dynamic_model_selection]
)
```
**Samjho:** Conversation mein **10 se zyada messages** hon to mehnga aur smart model (**gpt-4o**), warna sasta model (**gpt-4o-mini**). `request.override(model=...)` se model badalta hai. Isi se cost bachti hai.

---

## PART 8 — Tools (Slides 18–20)

- **Tools agents ko actions lene ki ability** dete hain.
- Agents simple model-only tool binding se aage ye cheezein karte hain:
  1. Ek prompt par **multiple tool calls sequence mein**
  2. Zaroorat ho to **parallel tool calls**
  3. Pichle results ki basis par **dynamic tool selection**
  4. **Tool retry logic aur error handling**
  5. Tool calls ke darmiyan **state persistence**

### 8.1 Defining tools
- Agent ko **tools ki list** di jati hai.
- Tools **plain Python functions** ya **coroutines** (async functions) ho sakte hain.
- **`@tool` decorator** se tool ka **naam, description, argument schema** waghera customize hota hai.

```python
from langchain.tools import tool
from langchain.agents import create_agent

@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Results for: {query}"

@tool
def get_weather(location: str) -> str:
    """Get weather information for a location."""
    return f"Weather in {location}: Sunny, 72°F"

agent = create_agent(model, tools=[search, get_weather])
```
> **Yaad rakho:** Agar **tool list khaali** ho to agent sirf **ek LLM node** hota hai, **tool-calling capability ke baghair**.

### 8.2 Tool error handling
- Tool errors handle karne ke liye **`@wrap_tool_call`** decorator se middleware banta hai.

```python
from langchain.agents import create_agent
from langchain.agents.middleware import wrap_tool_call
from langchain.messages import ToolMessage

@wrap_tool_call
def handle_tool_errors(request, handler):
    """Handle tool execution errors with custom messages."""
    try:
        return handler(request)
    except Exception as e:
        # Return a custom error message to the model
        return ToolMessage(
            content=f"Tool error: Please check your input and try again. ({str(e)})",
            tool_call_id=request.tool_call["id"]
        )

agent = create_agent(
    model="gpt-4o",
    tools=[search, get_weather],
    middleware=[handle_tool_errors]
)
```
- Tool fail ho to agent ek **`ToolMessage`** wapas deta hai jis mein custom error message hota hai:
```python
ToolMessage(content="Tool error: Please check your input and try again. (division by zero)",
            tool_call_id="...")
```

> **Do decorators yaad rakho:** **`@wrap_model_call`** model badalne ke liye (dynamic model), aur **`@wrap_tool_call`** tool errors ke liye.

---

## PART 9 — ReAct Loop (Slides 21–23) — IMPORTANT

- Agents **ReAct ("Reasoning + Acting")** pattern follow karte hain. Pehle **chhota reasoning step**, phir **targeted tool call**, aur jo **observation** mile wo agle decision mein jata hai. Ye tab tak chalta hai jab tak **final answer** na mil jaye.

### Example — Wireless headphones
**Prompt:** Abhi ke sab se popular wireless headphones dhoondo aur check karo ke stock mein hain ya nahi.

```
=========== Human Message ===========
Find the most popular wireless headphones right now and check if they're in stock
```

**Round 1:**
- **Reasoning:** "Popularity **time-sensitive** hai, isliye search tool use karna parega."
- **Acting:** `search_products("wireless headphones")` call
```
=========== Ai Message ===========
Tool Calls:
  search_products (call_abc123)
  Args: query: wireless headphones
=========== Tool Message ===========
Found 5 products matching "wireless headphones". Top 5 results: WH-1000XM5, ...
```

**Round 2:**
- **Reasoning:** "Jawab dene se pehle top item ki **availability confirm** karni hai."
- **Acting:** `check_inventory("WH-1000XM5")` call
```
=========== Ai Message ===========
Tool Calls:
  check_inventory (call_def456)
  Args: product_id: WH-1000XM5
=========== Tool Message ===========
Product WH-1000XM5: 10 units in stock
```

**Round 3:**
- **Reasoning:** "Mere paas sab se popular model aur uska stock status dono hain, ab jawab de sakta hoon."
- **Acting:** Final answer
```
=========== Ai Message ===========
I found wireless headphones (model WH-1000XM5) with 10 units in stock...
```

> **Pattern:** Reason → Act (tool) → Observe → Reason → Act → Observe → … → Final Answer.
> Messages ki 3 types yahan dikh rahi hain: **Human Message, AI Message (tool calls ke saath), Tool Message (result)**.

---

## PART 10 — Models (Slides 24–38)

- **LLMs** taaqatwar AI tools hain jo insaanon ki tarah text **samajhte aur likhte** hain.
- **Har task ke liye alag training ke baghair** content likhna, translate karna, summarize karna aur sawalon ke jawab dena kar lete hain.
- Text generation ke ilawa bohot se models ye bhi support karte hain:

| Capability | Matlab |
|---|---|
| **Tool calling** | External tools (database queries, API calls) call kar ke results apne response mein use karna |
| **Structured output** | Response ek **defined format** follow kare |
| **Multimodality** | Text ke ilawa **images, audio, video** process/return karna |
| **Reasoning** | **Multi-step reasoning** se conclusion tak pohanchna |

> **"Models are the reasoning engine of agents."**

### 10.1 Basic usage — models 2 tareeqon se use hote hain
1. **With agents** — agent banate waqt model **dynamically specify** hota hai.
2. **Standalone** — model ko **seedha call** karna (agent loop ke bahar), jaise text generation, classification ya extraction ke liye, agent framework ke baghair.

### 10.2 Initialize a model
![init_chat_model](LangChain_diagrams/slide_26.png)

- Standalone model ke liye sab se aasaan tareeqa **`init_chat_model`** hai. Providers: **OpenAI, Anthropic, Azure, Google Gemini, AWS Bedrock**.
```python
# pip install -U "langchain[openai]"
import os
from langchain.chat_models import init_chat_model

os.environ["OPENAI_API_KEY"] = "sk-..."
model = init_chat_model("gpt-4.1")

response = model.invoke("Why do parrots talk?")
```

### 10.3 Key Methods — 3 (IMPORTANT): `invoke`, `stream`, `batch`

#### (a) Invoke
- Model call karne ka **sab se seedha tareeqa**: `invoke()` ko **ek message** ya **messages ki list** do.
```python
response = model.invoke("Why do parrots have colorful feathers?")
print(response)
```
- Chat model ko **messages ki list** do to wo **conversation history** ban jati hai. Har message ka **role** batata hai ke message kis ne bheja.

**Dictionary format:**
```python
conversation = [
    {"role": "system", "content": "You are a helpful assistant that translates English to French."},
    {"role": "user", "content": "Translate: I love programming."},
    {"role": "assistant", "content": "J'adore la programmation."},
    {"role": "user", "content": "Translate: I love building applications."}
]
response = model.invoke(conversation)
print(response)  # AIMessage("J'adore créer des applications.")
```
**Message objects format:**
```python
from langchain.messages import HumanMessage, AIMessage, SystemMessage

conversation = [
    SystemMessage("You are a helpful assistant that translates English to French."),
    HumanMessage("Translate: I love programming."),
    AIMessage("J'adore la programmation."),
    HumanMessage("Translate: I love building applications.")
]
response = model.invoke(conversation)
print(response)  # AIMessage("J'adore créer des applications.")
```
> **Roles ka mapping:** `system` = **SystemMessage**, `user` = **HumanMessage**, `assistant` = **AIMessage**.

#### (b) Stream
- Zyada tar models output ko **generate hote hote stream** kar sakte hain.
- Output thora thora dikhne se **user experience behtar** hota hai, khaas kar lambe responses mein.
- `stream()` ek **iterator** deta hai jo chunks ek ek kar ke deta hai:
```python
for chunk in model.stream("Why do parrots have colorful feathers?"):
    print(chunk.text, end="|", flush=True)
```
- **invoke vs stream:** `invoke()` poora response ban jane ke baad **ek `AIMessage`** deta hai. `stream()` **kayi `AIMessageChunk` objects** deta hai, har ek mein output ka ek hissa hota hai.
- Har chunk ko **jor (summation / `+`)** kar ke poora message banaya ja sakta hai:
```python
full = None  # None | AIMessageChunk
for chunk in model.stream("What color is the sky?"):
    full = chunk if full is None else full + chunk
    print(full.text)
# The
# The sky
# The sky is
# The sky is typically
# The sky is typically blue
# ...
print(full.content_blocks)
# [{"type": "text", "text": "The sky is typically blue..."}]
```

#### (c) Batch
- **Independent requests ka collection** ek saath bhejna. Ye **parallel** process hoti hain, jis se **performance behtar** aur **cost kam** hoti hai.
```python
responses = model.batch([
    "Why do parrots have colorful feathers?",
    "How do airplanes fly?",
    "What is quantum computing?"
])
for response in responses:
    print(response)
```
- By default `batch()` poore batch ka **sirf final output** deta hai.
- Har input ka output **jaise hi tayyar ho** lena ho to **`batch_as_completed()`** use karein.

| Method | Kya deta hai | Kab use |
|---|---|---|
| **invoke()** | Ek `AIMessage` (poora response) | Simple single call |
| **stream()** | Kayi `AIMessageChunk` (real-time) | Lamba response, behtar UX |
| **batch()** | Responses ki list (parallel) | Kayi independent requests |

### 10.4 Tool calling (with models)
![Tool calling](LangChain_diagrams/slide_32.png)

- Models aise tools call karne ki **request** kar sakte hain jo database se data laayein, web search karein ya code chalayein.
- **Tool = 2 cheezon ka joda:**
  1. **Schema** — tool ka **naam, description**, aur/ya **argument definitions** (aksar **JSON schema**)
  2. **Function ya coroutine** jo execute hoga
- Apne banaye tools model ko dene ke liye unhein **`bind_tools`** se **bind** karna **zaroori** hai. Uske baad model zaroorat ke mutabiq bound tools mein se koi bhi call kar sakta hai.
- Kuch providers ke **built-in tools** hote hain jo model ya invocation parameters se enable hote hain (e.g. ChatOpenAI, ChatAnthropic).

**Sequence diagram (User, Model, Tools):**
1. User: "What's the weather in SF and NYC?"
2. Model: **request analyze kar ke decide karta hai ke kaunse tools chahiye**
3. **[Parallel Tool Calls]:** `get_weather("San Francisco")` aur `get_weather("New York")` ek saath
4. **[Tool Execution]:** SF weather data aur NYC weather data wapas model ko
5. Model: **results process kar ke response banata hai**
6. User ko jawab: "SF: 72°F sunny, NYC: 68°F cloudy"

**Binding user tools:**
```python
from langchain.tools import tool

@tool
def get_weather(location: str) -> str:
    """Get the weather at a location."""
    return f"It's sunny in {location}."

model_with_tools = model.bind_tools([get_weather])
response = model_with_tools.invoke("What's the weather like in Boston?")

for tool_call in response.tool_calls:
    # View tool calls made by the model
    print(f"Tool: {tool_call['name']}")
    print(f"Args: {tool_call['args']}")
```
> Note: Standalone model mein `bind_tools` sirf **tool_calls batata hai** (naam + args), tool khud nahi chalata. **Agent** (create_agent) tool chala bhi deta hai aur loop bhi chalata hai.

### 10.5 Structured output
![Structured output](LangChain_diagrams/slide_34.png)

- Model se kaha ja sakta hai ke response ek **diye gaye schema ke format** mein de.
- Is se output aasaani se **parse** ho kar aage use ho sakta hai. LangChain mein **multiple schema types** aur enforcement ke methods hain.
- **3 schema types: Pydantic, TypedDict, JSON Schema.**
- **Pydantic models** sab se zyada features dete hain: **field validation, descriptions, nested structures**.

```python
from pydantic import BaseModel, Field

class Movie(BaseModel):
    """A movie with details."""
    title: str = Field(..., description="The title of the movie")
    year: int = Field(..., description="The year the movie was released")
    director: str = Field(..., description="The director of the movie")
    rating: float = Field(..., description="The movie's rating out of 10")

model_with_structure = model.with_structured_output(Movie)
response = model_with_structure.invoke("Provide details about the movie Inception")
print(response)  # Movie(title="Inception", year=2010, director="Christopher Nolan", rating=8.8)
```

**Key considerations for structured output:**
- **Method parameter:** kuch providers alag methods support karte hain: **`'json_schema'`, `'function_calling'`, `'json_mode'`**
  - `'json_schema'` — provider ka **dedicated structured output** feature
  - `'function_calling'` — schema ke mutabiq ek **tool call force** kar ke structured output nikalta hai
  - `'json_mode'` — `'json_schema'` se **pehle wala (precursor)**. Valid JSON deta hai, lekin **schema prompt mein batana parta hai**
- **Include raw:** `include_raw=True` se **parsed output aur raw AI message dono** milte hain.
- **Validation:** **Pydantic automatic validation** karta hai, jabke **TypedDict aur JSON Schema mein manual validation** karni parti hai.

**Nested schemas (Pydantic vs TypedDict):**
```python
# Pydantic BaseModel
from pydantic import BaseModel, Field

class Actor(BaseModel):
    name: str
    role: str

class MovieDetails(BaseModel):
    title: str
    year: int
    cast: list[Actor]
    genres: list[str]
    budget: float | None = Field(None, description="Budget in millions USD")

model_with_structure = model.with_structured_output(MovieDetails)
```
```python
# TypedDict
from typing_extensions import Annotated, TypedDict

class Actor(TypedDict):
    name: str
    role: str

class MovieDetails(TypedDict):
    title: str
    year: int
    cast: list[Actor]
    genres: list[str]
    budget: Annotated[float | None, ..., "Budget in millions USD"]

model_with_structure = model.with_structured_output(MovieDetails)
```
> `cast: list[Actor]` = **nested** schema (ek schema ke andar doosra schema).

### 10.6 Supported models
![Supported providers](LangChain_diagrams/slide_36.png)

- LangChain **saare major providers** support karta hai: **OpenAI, Anthropic, Google, Azure, AWS Bedrock** aur aur bhi.
- Har provider ke paas alag capabilities wale bohot se models hain.
- **Popular providers ki table (package, downloads/month):**

| Provider | Package | Downloads/month |
|---|---|---|
| OpenAI | langchain-openai | 38M |
| Google (Vertex AI) | langchain-google-vertexai | 28M |
| Anthropic (Claude) | langchain-anthropic | 8M |
| AWS | langchain-aws | 7M |
| Google (GenAI) | langchain-google-genai | 8M |
| Groq | langchain-groq | 2M |
| Ollama | langchain-ollama | 2M |
| Chroma | langchain-chroma | 1M |
| Huggingface | langchain-huggingface | 1M |
| Pinecone | langchain-pinecone | 1M |

### 10.7 Multimodal
- Kuch models **non-text data** (images, audio, video) process aur return kar sakte hain. Non-text data **content blocks** ki shakal mein diya jata hai.
```python
response = model.invoke("Create a picture of a cat")
print(response.content_blocks)
# [
#     {"type": "text", "text": "Here's a picture of a cat"},
#     {"type": "image", "base64": "...", "mime_type": "image/jpeg"},
# ]
```

### 10.8 Reasoning
- Naye models **multi-step reasoning** se conclusion tak pohanchte hain, yani complex problems ko **chhote, manageable steps** mein tor dete hain.

### 10.9 Local models
- LangChain models ko **apne hardware par locally** chalane ki suvidha deta hai.
- Kab useful hai: jab **data privacy critical** ho, jab **custom model** chalana ho, ya jab **cloud model ki cost** se bachna ho.
- **Ollama** models locally chalane ka sab se aasaan tareeqa hai.

---

## PART 11 — LangGraph (Slides 39–41)

- LangGraph **bohot low-level** hai aur **sirf agent orchestration** par focus karta hai.
- Agent orchestration ke liye zaroori underlying capabilities par focus: **durable execution, streaming, human-in-the-loop**, aur aur bhi.
- **Install:** `pip install -U langgraph`

### Hello World example
```python
from langgraph.graph import StateGraph, MessagesState, START, END

def mock_llm(state: MessagesState):
    return {"messages": [{"role": "ai", "content": "hello world"}]}

graph = StateGraph(MessagesState)
graph.add_node(mock_llm)
graph.add_edge(START, "mock_llm")
graph.add_edge("mock_llm", END)
graph = graph.compile()

graph.invoke({"messages": [{"role": "user", "content": "hi!"}]})
```
**Samjho:**
- **`StateGraph(MessagesState)`** — graph banta hai jiski **state messages ki list** hai.
- **`add_node(mock_llm)`** — ek **node (step)** add hota hai, jo yahan ek fake LLM hai jo "hello world" deta hai.
- **`add_edge(START, "mock_llm")`** aur **`add_edge("mock_llm", END)`** — **edges (connections)** se flow banta hai: **START → mock_llm → END**.
- **`compile()`** — graph chalne ke liye tayyar hota hai.
- **`invoke(...)`** — graph chalta hai.

### Core benefits of LangGraph — 5 (IMPORTANT)
LangGraph kisi bhi **long-running, stateful workflow ya agent** ke liye low-level infrastructure deta hai. Ye **prompts ya architecture ko abstract nahi karta**. Iske 5 faide:

| Benefit | Matlab |
|---|---|
| **Durable execution** | Agents **failures ke baad bhi chalte rehte** hain, lambe arse tak chal sakte hain, aur **jahan ruke thay wahin se resume** karte hain |
| **Human-in-the-loop** | Kisi bhi point par agent ki **state inspect aur modify** kar ke **human oversight** |
| **Comprehensive memory** | Stateful agents jin mein **short-term working memory** (chalti reasoning ke liye) aur **long-term memory** (sessions ke across) dono hain |
| **Debugging with LangSmith** | Complex agent behaviour ki **gehri visibility**: execution paths **trace**, **state transitions** capture, aur detailed **runtime metrics** |
| **Production-ready deployment** | Stateful, long-running workflows ke liye **scalable infrastructure** par deployment |

---

## PART 12 — LangGraph Ecosystem + LangSmith (Slides 42–43)

- LangGraph **akela (standalone)** bhi use ho sakta hai, aur **har LangChain product ke saath seamlessly integrate** bhi hota hai.
- **LangSmith** LLM applications ki **developing, debugging aur deploying** ke tools deta hai.
  - Ek hi jagah: requests **trace** karna, outputs **evaluate** karna, prompts **test** karna, aur deployments **manage** karna.
  - LangSmith **framework agnostic** hai, yani **LangChain ke saath ya uske baghair** dono tarah use ho sakta hai.
  - **Locally prototype** karo, phir integrated monitoring aur evaluation ke saath **production** mein le jao.

### LangSmith Workflow
![LangSmith workflow](LangChain_diagrams/slide_43.png)

- LangSmith **observability, evaluation, deployment aur platform setup** ko **ek integrated workflow** mein jorta hai, local development se production tak.
- **Diagram ke 5 stages:**
  1. **BUILD** — Prompts and context, Tools, Architecture
  2. **DEPLOY** — Deploy an agent
  3. **OBSERVE** — **Traces, Dashboards, Alerts**
  4. **EVALUATE** — **Evals**
  5. **ITERATE** — evals ke results se wapas build mein jao (loop)

> Cycle: **Build → Deploy → Observe → Evaluate → Iterate → Build…**

---

## PART 13 — Tools in Detail (Slides 44–48)

- Bohot si AI apps users se **natural language** mein baat karti hain.
- Lekin kuch use cases mein models ko **external systems** (APIs, databases, file systems) se **structured input** ke saath directly interact karna parta hai.
- **Tools wo components hain jinhein agents actions lene ke liye call karte hain.**
- Tools model ki capabilities barhate hain, kyunke model **well-defined inputs aur outputs** ke zariye duniya se interact kar pata hai.
- Tool ek **callable function** aur uske **input schema** ko saath rakhta (encapsulate karta) hai.
- Compatible chat models ko tools diye jaate hain, aur model **khud decide** karta hai ke tool call karna hai ya nahi, aur **kin arguments** ke saath.
- **Tool calling** se models aisi requests generate karte hain jo **specified input schema** ke mutabiq hon.

### 13.1 Create tools — `@tool` decorator
- Tool banane ka sab se aasaan tareeqa **`@tool`** decorator hai.
- By default function ki **docstring hi tool ki description** ban jati hai, jis se model ko pata chalta hai ke tool kab use karna hai.
```python
from langchain.tools import tool

@tool
def search_database(query: str, limit: int = 10) -> str:
    """Search the customer database for records matching the query.
    Args:
        query: Search terms to look for
        limit: Maximum number of results to return
    """
    return f"Found {limit} results for '{query}'"
```

### 13.2 Customize tool properties — 3 tareeqe

**(1) Custom tool name** — by default tool ka naam **function ke naam** se aata hai. Zyada descriptive naam chahiye ho to override karein:
```python
@tool("web_search")  # Custom name
def search(query: str) -> str:
    """Search the web for information."""
    return f"Results for: {query}"

print(search.name)  # web_search
```

**(2) Custom tool description** — auto-generated description override kar ke model ko zyada saaf guidance:
```python
@tool("calculator", description="Performs arithmetic calculations. Use this for any math problems.")
def calc(expression: str) -> str:
    """Evaluate mathematical expressions."""
    return str(eval(expression))
```

**(3) Advanced schema definition** — complex inputs ke liye **Pydantic models** ya **JSON schemas**:

*Pydantic se:*
```python
from pydantic import BaseModel, Field
from typing import Literal

class WeatherInput(BaseModel):
    """Input for weather queries."""
    location: str = Field(description="City name or coordinates")
    units: Literal["celsius", "fahrenheit"] = Field(
        default="celsius", description="Temperature unit preference")
    include_forecast: bool = Field(
        default=False, description="Include 5-day forecast")

@tool(args_schema=WeatherInput)
def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
    """Get current weather and optional forecast."""
    temp = 22 if units == "celsius" else 72
    result = f"Current weather in {location}: {temp} degrees {units[0].upper()}"
    if include_forecast:
        result += "\nNext 5 days: Sunny"
    return result
```
*JSON schema se:*
```python
weather_schema = {
    "type": "object",
    "properties": {
        "location": {"type": "string"},
        "units": {"type": "string"},
        "include_forecast": {"type": "boolean"}
    },
    "required": ["location", "units", "include_forecast"]
}

@tool(args_schema=weather_schema)
def get_weather(location: str, units: str = "celsius", include_forecast: bool = False) -> str:
    ...  # same body
```
> `args_schema=` parameter mein Pydantic class ya JSON schema dono diye ja sakte hain.

---

## PART 14 — Reserved Argument Names (Slide 49)

Ye parameter names **reserved** hain. Inhein tool arguments mein use karne se **runtime errors** aate hain:

| Parameter name | Purpose |
|---|---|
| **config** | Tools ko internally **RunnableConfig** pass karne ke liye reserved |
| **runtime** | **ToolRuntime** parameter ke liye reserved (state, context, store access) |

> Runtime info chahiye to apne arguments ka naam `config` ya `runtime` mat rakho. **ToolRuntime parameter** use karo.

---

## PART 15 — Accessing Context: ToolRuntime (Slides 50–52)

Tools **`ToolRuntime`** parameter ke zariye runtime information le sakte hain. Is mein 6 cheezein hoti hain:

| Cheez | Matlab |
|---|---|
| **State** | **Mutable** (badalne wala) data jo execution mein flow karta hai, jaise messages, counters, custom fields |
| **Context** | **Immutable** (na badalne wali) configuration, jaise user IDs, session details, app-specific config |
| **Store** | Conversations ke across **persistent long-term memory** |
| **Stream Writer** | Tool chalte waqt **custom updates stream** karna |
| **Config** | Execution ka **RunnableConfig** |
| **Tool Call ID** | Current tool call ki **ID** |

> **State vs Context:** State **mutable** hai (badalti hai), Context **immutable** hai (fixed rehta hai).

### Context example — Financial assistant
- Immutable configuration (user IDs, session details, app config) **`runtime.context`** se milti hai.
```python
from dataclasses import dataclass
from langchain_openai import ChatOpenAI
from langchain.agents import create_agent
from langchain.tools import tool, ToolRuntime

USER_DATABASE = {
    "user123": {"name": "Alice Johnson", "account_type": "Premium",
                "balance": 5000, "email": "alice@example.com"},
    "user456": {"name": "Bob Smith", "account_type": "Standard",
                "balance": 1200, "email": "bob@example.com"}
}

@dataclass
class UserContext:
    user_id: str

@tool
def get_account_info(runtime: ToolRuntime[UserContext]) -> str:
    """Get the current user's account information."""
    user_id = runtime.context.user_id
    if user_id in USER_DATABASE:
        user = USER_DATABASE[user_id]
        return f"Account holder: {user['name']}\nType: {user['account_type']}\nBalance: ${user['balance']}"
    return "User not found"

model = ChatOpenAI(model="gpt-4o")
agent = create_agent(
    model,
    tools=[get_account_info],
    context_schema=UserContext,
    system_prompt="You are a financial assistant."
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's my current balance?"}]},
    context=UserContext(user_id="user123")
)
```
**Samjho:**
- `UserContext` ek **dataclass** hai jis mein `user_id` hai.
- Agent banate waqt **`context_schema=UserContext`** diya jata hai.
- Invoke karte waqt **`context=UserContext(user_id="user123")`** diya jata hai.
- Tool ke andar **`runtime.context.user_id`** se user ID milti hai, aur database se **Alice Johnson, Premium, $5000** wapas aata hai.
- Faida: user ID ko **LLM khud nahi bharta**. Ye app ki taraf se fixed (immutable) aati hai, isliye model kisi aur user ka data nahi maang sakta.

### Memory (Store)
- Conversations ke across **persistent data** **store** mein rehta hai. Store **`runtime.store`** se access hota hai, aur is mein **user-specific ya application-specific data save aur retrieve** hota hai.
- Tools **ToolRuntime** ke zariye store **access aur update** kar sakte hain.

---

## Quick Revision — Top Points

1. **LangChain** = open source framework, LLM-powered apps aur agents ke liye. 10 se kam lines mein OpenAI/Anthropic/Google se connect. Ready-made **components** wala toolbox.
2. Kyun: **Simplicity, Flexibility** (unified interface), **Versatility** (GenAI + Agentic AI).
3. **LangSmith** = debugging/monitoring (framework agnostic). **LangGraph** = low-level orchestration, long-running stateful agents (Klarna, Replit, Elastic).
4. 7 core components: **Agents, Models, Messages, Tool, Short term memory, Streaming, Structured response.**
5. **`create_agent`** = production-ready agent. LangGraph par **graph** banata hai (**nodes + edges**): model node, tools node, middleware.
6. Agent loop: **input → model → action → tools → observation → model → finish → output.**
7. **Static model** (ek dafa set: string `"gpt-5"` → `openai:gpt-5`, ya `ChatOpenAI(...)` instance) vs **Dynamic model** (runtime par, **`@wrap_model_call`**, cost optimization).
8. Tool errors ke liye **`@wrap_tool_call`** → custom **ToolMessage**. Khaali tool list = sirf **ek LLM node**.
9. **ReAct** = Reasoning + Acting: reason → tool call → observation → … → final answer (headphones example).
10. Model capabilities: **Tool calling, Structured output, Multimodality, Reasoning.** Use: **with agents** ya **standalone**.
11. **`init_chat_model("gpt-4.1")`** se standalone model.
12. 3 key methods: **invoke** (ek AIMessage), **stream** (AIMessageChunks, `+` se jodo), **batch** (parallel; `batch_as_completed`).
13. Roles: **system → SystemMessage, user → HumanMessage, assistant → AIMessage**.
14. Tool = **schema + function**. Model ko tools **`bind_tools`** se dene hain.
15. Structured output: **`with_structured_output(Schema)`**. Schemas: **Pydantic** (auto validation), **TypedDict, JSON Schema** (manual validation). Methods: **json_schema, function_calling, json_mode**. `include_raw=True` se parsed + raw dono.
16. **Local models → Ollama** (privacy, custom model, cost).
17. LangGraph hello world: **StateGraph(MessagesState) → add_node → add_edge(START…END) → compile → invoke.**
18. LangGraph ke 5 benefits: **Durable execution, Human-in-the-loop, Comprehensive memory, Debugging with LangSmith, Production-ready deployment.**
19. LangSmith workflow: **Build → Deploy → Observe (Traces, Dashboards, Alerts) → Evaluate (Evals) → Iterate.**
20. Tool customize: **custom name `@tool("web_search")`, custom description, `args_schema`** (Pydantic/JSON).
21. Reserved names: **`config`, `runtime`**.
22. **ToolRuntime:** State (mutable), Context (immutable, `runtime.context`), Store (long-term, `runtime.store`), Stream Writer, Config, Tool Call ID.
