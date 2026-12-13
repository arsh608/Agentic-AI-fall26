# Agentic AI — A2A (Agent2Agent) Protocol — Complete Notes

> 37 slides. Sirf slides ka content hai, extra cheezein kam se kam.
> Diagrams `A2A_diagrams` folder mein hain, isliye wo folder is file ke saath hi rakhein.

---

## PART 1 — A2A Protocol: Overview (Slide 2)

![A2A Protocol overview](A2A_diagrams/slide_02.png)

**Diagram:** **User** → **Client Agent** → A2A ke zariye → **Remote Agent 1, 2, 3** (har ek alag vendor ka hai, jaise OpenAI, Claude etc.).
- User sirf Client Agent se baat karta hai. Client Agent kaam ko **A2A protocol** ke zariye remote agents mein baant deta hai.

---

## PART 2 — Introduction (Slides 3–4)

- **Google ka Agent2Agent (A2A) protocol** — launch hua **April 9, 2025** ko, **Google Cloud Next '25** par.
- Mukhtalif **frameworks aur vendors** ke AI agents ke darmiyan **seamless communication aur collaboration** enable karta hai.
- Ye **open protocol** ek critical **enterprise challenge** solve karta hai: AI agents **mukhtalif systems ke across interoperate nahi kar paate thay**.
- **Multi-agent systems** ke liye design hua hai — alag providers ke ya alag frameworks par bane agents mein **interoperability**.
- A2A AI agent communication ka ek **open standard** hai, IBM BeeAI ke **Agent Communication Protocol (ACP)** jaisa.
- **crewAI aur LangChain** jaise frameworks multi-agent workflows sirf **apne ecosystem ke andar** automate karte hain. A2A ek **messaging tier** ki tarah kaam karta hai jo agents ko **unke alag agentic architectures ke bawajood** aapas mein "talk" karne deta hai.

**Problem ka example:**
- Socho ek **customer service chatbot** kisi **logistics agent** ke saath coordinate nahi kar sakta, isliye delivery issue resolve nahi hota. A2A yahi masla solve karta hai.
- AI agents **specialized assistants** hain (koi emails handle karta hai, koi shipments track karta hai), lekin aksar **alag "languages" bolte hain**, isliye teamwork mushkil hoti hai.
- **A2A = universal translator.** Agents information share kar ke complex tasks mil kar karte hain.
- Interoperability na hone se **inefficiencies** hoti hain, khaas kar un organizations mein jo **multiple vendors** use karti hain.
- A2A pichli **multi-agent system research** par build karta hai, jo dikhati hai ke **collaboration se task outcomes behtar hote hain**.

---

## PART 3 — Importance of Agent Communication Protocols (Slide 5)

- **Agent communication protocols** batate hain ke agents messages kaise exchange karte hain: **format, communication rules, aur semantic interpretation**.
- **MAS (Multi-Agent Systems)** ke liye communication **fundamental** hai, kyunke isi se autonomous entities coordinate kar ke complex problems solve karti hain.

**Effective protocol ki 5 requirements (yaad karo):**
1. **Interoperability** — alag platforms/frameworks par bane agents ke beech communication.
2. **Extensibility** — naye functions aur requirements accommodate kar sake.
3. **Security** — secure communication ke mechanisms.
4. **Efficiency** — communication overhead kam ho aur message exchange efficient ho.
5. **Standardization** — standardized formats aur rules, taa ke broad adoption ho.

*(Reference: Finin et al., "KQML as an agent communication language", 1994.)*

---

## PART 4 — Technical Architecture of A2A (Slide 6) — IMPORTANT

A2A ka design **secure, flexible agent collaboration** enable karta hai. **Key components:**

| Component | Matlab |
|---|---|
| **Agent Card** | File jis mein agent ki **capabilities aur requirements** likhi hoti hain, ek **digital business card** ki tarah |
| **A2A Server** | **Central endpoint** jo protocol requests process karta hai |
| **A2A Client** | Agents ko **task requests initiate** karta hai |
| **Tasks** | **Units of work** jinki defined **states** hoti hain (e.g. submitted, completed) |
| **Messages** | Agents ya users ke beech exchanges — **text, audio, video** support |
| **Artifacts** | Tasks ke **outputs**, jaise reports ya datasets |
| **Streaming** | Task progress ke **real-time updates** |
| **Push Notifications** | Clients ko **task status ke alerts** |
| **Part** | Message ya Artifact ke andar content ki **sabse chhoti unit** (e.g. **TextPart, FilePart, DataPart**) |

---

## PART 5 — Core Functions of A2A (Slides 7–10) — IMPORTANT (4 functions)

### 1. Capability Discovery
- Agents apni capabilities **JSON format ke "Agent Card"** se advertise karte hain.
- Ye **Service-Oriented Architecture (SOA)** ke **service registries** jaisa kaam karta hai, jis se **dynamic discovery aur coordination** hoti hai.
- **Agent Card mein:** **agent ID, name, description, supported functions, input/output formats, authentication requirements, version information**.
- Agent ecosystem ka **dynamic expansion** — purane agents **naye agents ko khud recognize** kar ke unke saath collaborate kar lete hain.

### 2. Task and State Management
- A2A communication **tasks** ke gird structured hai. Har task ka **unique identifier** aur **life cycle states** hote hain (e.g. **created, in-progress, completed, failed**).
- Results **standardized artifacts** ki shakal mein wapas aate hain.
- Task-oriented design se ye milta hai: **asynchronous processing, real-time monitoring, task interruption aur resumption**, aur results ki **consistent handling**.
- Complex collaboration mein coordination aasaan hoti hai, aur failure ki surat mein **recovery strategies** ki foundation milti hai.

### 3. Secure Collaboration
- Agents ke beech **secure communication** ke mechanisms.
- **Enterprise-grade authentication** aur **OpenAPI-based authorization** — context, responses, artifacts aur user directives ka safe exchange.
- **Key security elements:** **authentication, authorization, encryption, access control, audit trails**.
- Inter-agent communication secure rehti hai aur data protection maintain hoti hai, jo **enterprise use cases** ke liye zaroori hai.

### 4. User Experience Negotiation
- Har A2A message mein fully composed **"parts"** ho sakte hain, yani complete content blocks: **formatted text, images, interactive elements**.
- **User interface elements ki negotiation** support karta hai, jis se different clients par UX consistent rehta hai.
- **Benefits:** **multimodal content support, consistent UX delivery, alag client environments ke mutabiq adaptation, interactive content ka standardized representation**.
- Agent ka banaya content har interface par **consistently render** hota hai.

> **Yaad rakhne ka trick (4 functions):** **D-T-S-U** → **D**iscovery, **T**ask/State, **S**ecurity, **U**X negotiation.

---

## PART 6 — Technical Advantages of A2A (Slide 11) — 6 points

1. **Standardized Communication** — alag frameworks aur vendors ke agents ke beech standard communication, yani **interoperability**.
2. **Loose Coupling** — agents ek doosre ki **internal implementation jaane baghair** collaborate karte hain, jis se **flexibility aur scalability** barhti hai.
3. **Dynamic Discovery** — **agent cards** se naye agents aur functionalities aasaani se integrate ho jaate hain.
4. **Multimodal Communication** — text, images, structured data sab exchange ho sakta hai.
5. **Extensible Design** — **JSON-based message format** aur **modular structure**, isliye nayi requirements aasaani se add ho jaati hain.
6. **Enterprise Support** — enterprise ke liye **authentication, authorization, auditing**.

---

## PART 7 — Transport and Format (Slides 12–13)

### Transport Layer Requirements
- A2A **multiple transport protocols** support karta hai, aur **sab HTTP(S) par chalte hain**.
- Agents apni requirements ke mutabiq transport choose kar sakte hain:
  - A2A communication **HTTP(S) par hi honi chahiye (MUST)**.
  - **A2A Server** apni service ek ya zyada **URLs** par expose karta hai, jo uske **AgentCard** mein likhe hote hain.
  - Agents ko **teen core transports mein se kam az kam ek** implement karna **zaroori (MUST)** hai.
  - Saare supported transports **status aur capability mein barabar** hain.

### 3 Supported Transport Protocols
1. **JSON-RPC 2.0 Transport**
2. **gRPC Transport**
3. **HTTP+JSON/REST Transport**

- A2A-compliant agents ko **kam az kam ek** implement karna chahiye. Teeno **barabar** hain, aur koi bhi combination use ho sakta hai.

> Note: Slide 12 par "MUST implement at least one" likha hai aur slide 13 par "SHOULD implement at least one". Exam mein **"at least one of the three"** likh dena kaafi hai.

---

## PART 8 — How does A2A work with MCP? (Slides 14–17) — VERY IMPORTANT

![A2A with MCP](A2A_diagrams/slide_14.png)

**Diagram samjho:**
- Do **Agents** hain, beech mein **"Organizational or technological boundaries"** ki line hai (yani alag companies ya alag tech).
- **Left agent:** Local Agents + **Vertex AI (Gemini API, 3P)** + **Agent Development Kit (ADK)**.
- **Right agent:** Local Agents + **LLM** + **Agent Framework**.
- **Dono agents aapas mein → A2A protocol** (agent ↔ agent).
- **Har agent apne tools se → MCP** → **APIs & Enterprise Applications** (agent → tool).

> **Ek line ka farq:** **MCP = agent ↔ tools (vertical)**, **A2A = agent ↔ agent (horizontal)**. Dono competitors nahi hain, ek doosre ko **complement** karte hain.

### TABLE 2 — Comparison of MCP, A2A, and General API (exam favourite)

![Table 2](A2A_diagrams/slide_15.png)

| Feature | MCP | A2A | General API |
|---|---|---|---|
| **Primary Purpose** | Agents ko external tools/services se connect karna | Agents ke beech communication aur collaboration | Client aur server ke beech data exchange |
| **Communication Direction** | **Agent → Tool** | **Agent ↔ Agent** | **Client ↔ Server** |
| **Message Format** | JSON Schema-based | Structured messages (Header, Body, Parts) | Varies: REST, SOAP, etc. |
| **State Management** | Context-based state tracking | **Task-based** state management | Stateless or session-based |
| **Discovery Mechanism** | **Tool Descriptions** | **Agent Cards** | API documentation, OpenAPI specs |
| **Authentication Method** | Supports various mechanisms | Enterprise authentication, OpenAPI-based | Varies: API Key, OAuth, etc. |
| **Error Handling** | Standardized error codes and recovery strategies | Task failure handling and recovery | HTTP status codes, error responses |
| **Scalability** | Easy integration of new **tools** | Easy integration of new **agents** | Scalable through endpoint expansion |
| **Implementation Complexity** | **Moderate** | **High** | Low to moderate |
| **Multimodal Support** | Limited | **Comprehensive** (Text, Image, Structured Data) | Limited |
| **Level of Standardization** | Emerging standard | Emerging standard | Widely varied |
| **Developer Experience** | Self-descriptive, schema-based | Discovery via Agent Cards | Highly documentation-dependent |
| **Real-time Interaction** | Limited | **Supported** | Depends on API design |
| **Security Model** | Tool-specific access control | Inter-agent authentication and authorization | Endpoint-specific access control |
| **Typical Use Cases** | Tool/API connection, automation via function calls | Collaborative problem solving, long-running coordination | Information retrieval, command dispatch |

### Diagram — MCP Host agents connected via A2A

![MCP host agents with A2A](A2A_diagrams/slide_16.png)

- **Agent 1 (MCP Host)** apne **MCP Client** ke zariye **MCP Server** se connect hai, aur server ke paas **Prompts, Resources, Tools** hain.
- **Agent 1 ↔ Agent 2** aur **Agent 1 ↔ Agent 3** → **A2A Protocol**.
- Agents ek doosre ko **"Discovery via Agent Cards"** se dhoondte hain.
- Agent 2 aur 3 bhi apne aap mein MCP Hosts hain.

### Diagram — Full picture (numbered)

![Agents with MCP clients and A2A](A2A_diagrams/slide_17.png)

| # | Kya hai |
|---|---|
| **1** | **Agent A (MCP Host)**, jis ke andar **multiple MCP Clients** hain |
| **2** | Har **MCP Client** ek MCP server se **MCP Protocol** ke zariye connect hota hai (one-to-one) |
| **3** | **MCP Servers (A, B, C)** |
| **4** | **Local Data Sources** (Server A → Local Data Source 1, Server B → Local Data Source 2) |
| **5** | **Internet / Web APIs** (Server C → Slack, WhatsApp, Google Drive) |
| **6** | **A2A Protocol** — Agent A ↔ **Agent B (MCP Host)**: **Secure Collaboration, Task and State Management, UX Negotiation, Capability Discovery** (wahi 4 core functions) |

- Agent B ke bhi apne MCP Clients hain → MCP Server Y (Local Data Source 1) … MCP Server Z (Internet / Web APIs).

---

## PART 9 — MCP–A2A Integrated Implementation Methodology (Slides 18–20) — 5 Layers

![MCP x A2A Integration Architecture](A2A_diagrams/slide_18.png)

**Diagram:** "MCP × A2A Integration Architecture for LLM-based Autonomous Agents"
- **Left:** **Agent Environment** — Agent 1, 2, 3, 4 aapas mein **A2A Protocol** se connected hain.
- **Right:** **External Tools Ecosystem** — Database, API Service, LLM Provider, Knowledge Base, File System, jo **MCP Protocol** se connected hain.
- **Beech mein 5 layers (upar se neeche):**

| Layer | Components (diagram mein) |
|---|---|
| **1. User Interface Layer** | Multimodal Content Processing, User Request Handler |
| **2. Agent Management Layer** | Agent Card Manager, Agent Registry, Task Manager, Agent Discovery |
| **3. Core Protocol Layer** | A2A Message Format, MCP Content Protocol, Artifact Manager, State Tracker |
| **4. Tool Integration Layer** | Tool Description Manager, Function Caller, Schema Validator, Result Handler |
| **5. Security & Authentication Layer** | Authentication, Authorization, Encryption, Access Control |

Real systems mein MCP aur A2A implement karne ke liye **systematic architectural design** chahiye:

1. **User Interface Layer** — users aur agent system ke beech interaction: user requests handle karna aur results dikhana. Different clients par **consistent UX**, aur A2A ki **UX negotiation** se multimodal content represent karta hai.
2. **Agent Management Layer** — agents ka **lifecycle, state, functionality** manage karta hai, jis mein **agent cards** banana/manage karna aur agent communication coordinate karna shamil hai. (Habler et al.) Ye **dynamic agent discovery aur capability negotiation** se flexible collaboration environment banata hai.
3. **Core Protocol Layer** — A2A aur MCP ki **basic protocol specifications** implement karta hai: **message formats, communication rules, error handling**. Protocol compliance aur har environment mein consistent implementation ensure karta hai.
4. **Tool Integration Layer** — **MCP ke zariye** external tools aur APIs integrate karta hai, tool descriptions manage karta hai aur function calls process karta hai. **JSON schema-based interfaces** se **type safety** aur **self-documenting** features milte hain.
5. **Security and Authentication Layer** — agent communication aur tool usage secure karta hai: **authentication, authorization, data encryption**. (Cloud Security Alliance) **OAuth 2.0-based authorization** aur **end-to-end encryption**.

> **Faida:** Is layered architecture se **separation of concerns** hota hai, jis se **maintainability aur scalability** barhti hai. Har layer **independently develop/test** ho sakti hai aur zaroorat par extend ya replace ki ja sakti hai.

---

## PART 10 — Integrated Implementation of A2A and MCP: 5 Components (Slide 21)

A2A + MCP integrate karne se **highly interoperable aur extensible** agent systems bante hain, jo **inter-agent collaboration** aur **structured tool interaction** dono combine karte hain.

| # | Component | Kaam |
|---|---|---|
| 1 | **A2A Communication Module** | **Agent-to-agent communication** — A2A protocol se message exchange, task management, agent card processing |
| 2 | **MCP Tool Module** | **External tools se connection** — MCP protocol se tool descriptions, function call processing, result conversion |
| 3 | **Agent Core** | Agent ki **core logic** — user request processing, **task planning, decision-making** |
| 4 | **Context Manager** | Agent ki **state aur context** — session management, state tracking, **memory management** |
| 5 | **Security Manager** | **Authentication aur authorization** — user authentication, agent-to-agent authentication, tool access control |

> Part 9 (5 **layers**) aur Part 10 (5 **components**) ko mix mat karna.

---

## PART 11 — Implementation Considerations (Slides 22–23) — 5 points

| # | Consideration | Kaise achieve karein |
|---|---|---|
| 1 | **Security and Authentication** | Agent communication aur tool usage ke liye sahi auth mechanisms. Standard technologies: **OAuth 2.0, JWT, TLS** (Cloud Security Alliance) |
| 2 | **Scalability** | Barhte load aur nayi requirements ke liye: **horizontal scaling, asynchronous processing, caching** |
| 3 | **Error Handling** | Communication errors, tool failures handle karna: **retry, fallback paths, graceful degradation** |
| 4 | **Performance Optimization** | Latency kam karna: **connection pooling, batch processing, asynchronous I/O** |
| 5 | **Monitoring and Logging** | System monitor aur problems diagnose karna: **structured logging, distributed tracing, metric collection** |

---

## PART 12 — Use Cases of A2A and MCP (Slides 24–33)

**Har use case ka pattern ek hi hai:** 4 agents aapas mein **A2A** se baat karte hain, aur har agent apne tools se **MCP** ke zariye connect hota hai.

### Use Case 1 — Recruitment Process Automation (Google ka official demo)
| Agent | Kaam | Connection |
|---|---|---|
| **Candidate Screening Agent** | Resumes analyze, basic qualifications evaluate | **MCP** → resume parsing tools, qualification databases |
| **Interview Scheduling Agent** | Interviewers aur candidates ka schedule coordinate | **MCP** → calendar APIs, email systems (Salimbeni) |
| **Interview Preparation Agent** | Candidate ke background ke mutabiq customized questions | **A2A** → screening agent se candidate info leta hai |
| **Feedback Collection Agent** | Interview ke baad feedback collect aur summarize | **MCP** → feedback forms, evaluation systems |

- Agents **A2A** se aapas mein baat karte hain, aur email, calendar, **HR management systems** se **MCP** ke zariye jurte hain.
- **Numbers (Pajo P.):** Recruitment efficiency **40% tak** behtar hoti hai aur candidate experience bhi.
  - **1,000 candidates** wali company: average processing time **15 → 9 days**, **ROI 120% within 3 months**.
  - Initial development: **~2 weeks** (API integration + agent setup). Maintenance **< $5,000/month**, standardized protocols ki wajah se.

### Use Case 2 — Customer Support System
| Agent | Kaam | Connection |
|---|---|---|
| **Initial Response Agent** | Customer inquiries receive karta hai, basic info collect karta hai | **MCP** → customer databases, previous inquiry history |
| **Problem Diagnosis Agent** | Problem analyze aur diagnose karta hai | **A2A** → initial response agent se info leta hai (Habler et al.) |
| **Solution Proposal Agent** | Diagnosis ke basis par solution deta hai | **MCP** → knowledge bases, product information systems |
| **Escalation Agent** | Complex problems **human agents** ko escalate karta hai | **A2A** → doosre agents se decide karta hai; **MCP** → ticketing systems |

- Tools: **CRM systems, knowledge bases, ticketing systems** (MCP se).
- **Numbers (Cloud Security Alliance):** Average inquiry resolution time **60% kam**, aur **first contact resolution rate 25%+** barhta hai.

### Use Case 3 — Code Review and Quality Management
| Agent | Kaam | Connection |
|---|---|---|
| **Code Analysis Agent** | Code structure, complexity, coding standards check | **MCP** → static analysis tools, code metric systems |
| **Security Review Agent** | Security vulnerabilities check | **MCP** → security scanners, vulnerability databases (KeywordsAI) |
| **Performance Optimization Agent** | Performance bottlenecks dhoondta hai, optimization suggest karta hai | **A2A** → code analysis agent; **MCP** → profiling tools |
| **Documentation Support Agent** | Documentation quality evaluate karta hai, improvements suggest karta hai | **MCP** → documentation generation tools, API documentation systems |

- Tools: **version control systems, CI/CD pipelines, issue trackers** (MCP se).
- **Numbers (Schmid):** Code quality **35% behtar** (average), developer productivity **20%+**.

### Use Case 4 — Developer Support System
| Agent | Kaam | Connection |
|---|---|---|
| **Code Generation Agent** | Developer requirements ke mutabiq code generate karta hai | **MCP** → code repositories, API documentation |
| **Debugging Support Agent** | Errors ka cause analyze karta hai, solution suggest karta hai | **MCP** → log systems, debuggers, error databases |
| **Learning Material Provision Agent** | Learning materials aur documentation deta hai | **A2A** → doosre agents se task context; **MCP** → documentation systems, learning platforms |
| **Task Management Agent** | Developer tasks track karta hai, schedules manage karta hai | **MCP** → project management tools, scheduling systems |

- Tools: **IDEs, documentation systems, project management tools** (MCP se).
- **Numbers (Pajo P.):** Developer productivity **50% tak**, code quality aur documentation standards bhi behtar.

### Numbers ek nazar mein (MCQ ke liye)
| Use case | Result |
|---|---|
| Recruitment | Efficiency **+40%**, 15→9 days, ROI **120%** in 3 months, <$5K/month |
| Customer Support | Resolution time **−60%**, first contact resolution **+25%** |
| Code Review | Code quality **+35%**, productivity **+20%** |
| Developer Support | Productivity **+50%** |

---

## PART 13 — Code Example: Healthcare Agents (Slides 34–37)

**Folder structure:**
```
healthcare_agents/
  ├─ server/
  │    ├─ patient_data_agent.py
  │    ├─ alert_agent.py
  │    └─ common.py
  ├─ client/
  │    └─ send_message.py
  └─ README.md
```

### `server/common.py` — shared models + agent registry
```python
from fastapi import FastAPI, HTTPException, Request
from pydantic import BaseModel
from typing import List, Optional, Dict, Any
import uuid

app = FastAPI()

class MessagePart(BaseModel):
    content_type: str       # e.g. "application/json", "text/plain"
    content: Any

class Message(BaseModel):
    id: str
    session_id: Optional[str]
    sender: str
    recipient: str
    parts: List[MessagePart]
    metadata: Optional[Dict[str, Any]] = None

# In-memory registry of agents (metadata)
AGENTS: Dict[str, Dict[str, Any]] = {}

@app.post("/agents/register")
async def register_agent(name: str, description: str, endpoint: str):
    AGENTS[name] = {"name": name, "description": description, "endpoint": endpoint}
    return {"status": "registered", "agent": AGENTS[name]}

@app.get("/agents")
async def list_agents():
    return {"agents": list(AGENTS.values())}

@app.post("/agents/{agent_name}/run")
async def run_agent(agent_name: str, message: Message):
    raise HTTPException(status_code=501, detail="Not implemented")
```
**Samjho:**
- **FastAPI** server hai, aur data models **Pydantic** ke hain.
- **`MessagePart`** = A2A ka **Part** (`content_type` + `content`).
- **`Message`** = A2A **Message**: `id`, `session_id`, `sender`, `recipient`, `parts` (list), `metadata`.
- **`AGENTS`** dictionary = simple **agent registry**, yani Agent Card jaisi info (name, description, endpoint).
- `/agents/register` agent register karta hai, `/agents` saare agents list karta hai (**discovery**), aur `/agents/{name}/run` agent ko message bhejta hai.

### `server/patient_data_agent.py`
```python
AGENT_NAME = "PatientDataAgent"
DESCRIPTION = "Agent that provides patient data and triggers alerts if needed"
ENDPOINT = "/agents/PatientDataAgent/run"

@app.on_event("startup")
async def startup_event():
    AGENTS[AGENT_NAME] = {"name": AGENT_NAME, "description": DESCRIPTION, "endpoint": ENDPOINT}

@app.post(f"/agents/{AGENT_NAME}/run")
async def handle_message(message: Message):
    for part in message.parts:
        if part.content_type == "application/json":
            content = part.content
            if content.get("check") == "vitals":
                hr = content.get("heart_rate", 0)
                if hr > 100:
                    # send a message to AlertAgent
                    alert_message = Message(
                        id=str(uuid.uuid4()),
                        session_id=message.session_id,
                        sender=AGENT_NAME,
                        recipient="AlertAgent",
                        parts=[MessagePart(content_type="application/json",
                               content={"patient_id": content.get("patient_id"),
                                        "issue": "high_heart_rate",
                                        "heart_rate": hr})],
                        metadata={"urgency": "high", "domain": "cardiology"}
                    )
                    return alert_message
            # Otherwise echo back confirmation
            return Message(
                id=str(uuid.uuid4()), session_id=message.session_id,
                sender=AGENT_NAME, recipient=message.sender,
                parts=[MessagePart(content_type="text/plain",
                       content=f"Checked vitals for patient {content.get('patient_id')}")],
                metadata={"domain": "cardiology"}
            )
    raise HTTPException(status_code=400, detail="No valid part found")
```
**Samjho:**
- Startup par agent khud ko **registry mein register** karta hai.
- Message ke JSON part mein `check == "vitals"` ho aur **heart_rate > 100** ho, to ye **AlertAgent** ke liye naya message banata hai (issue: `high_heart_rate`, metadata: urgency high, domain cardiology). **Yahi agent-to-agent (A2A) communication hai.**
- Warna sender ko confirmation bhejta hai: "Checked vitals for patient …".
- Koi valid part na ho to **HTTP 400** error.

### `server/alert_agent.py`
```python
AGENT_NAME = "AlertAgent"
DESCRIPTION = "Agent that handles alerts for patient issues"
ENDPOINT = "/agents/AlertAgent/run"

@app.on_event("startup")
async def startup_event_alert():
    AGENTS[AGENT_NAME] = {"name": AGENT_NAME, "description": DESCRIPTION, "endpoint": ENDPOINT}

@app.post(f"/agents/{AGENT_NAME}/run")
async def handle_alert(message: Message):
    for part in message.parts:
        if part.content_type == "application/json":
            content = part.content
            return Message(
                id=str(uuid.uuid4()), session_id=message.session_id,
                sender=AGENT_NAME, recipient=message.sender,
                parts=[MessagePart(content_type="text/plain",
                       content=f"Alert processed for patient {content.get('patient_id')}, issue: {content.get('issue')}")],
                metadata={"handled_by": AGENT_NAME}
            )
    raise HTTPException(status_code=400, detail="No valid part found")
```
**Samjho:** Alert message receive karta hai aur reply karta hai: "Alert processed for patient …, issue: …", metadata `handled_by: AlertAgent`.

### `client/send_message.py`
```python
BASE_URL = "http://localhost:8000"

def send_message(sender, recipient, session_id, parts, metadata=None):
    msg = {"id": str(uuid.uuid4()), "session_id": session_id, "sender": sender,
           "recipient": recipient, "parts": parts, "metadata": metadata or {}}
    url = f"{BASE_URL}/agents/{recipient}/run"
    resp = requests.post(url, json=msg)
    resp.raise_for_status()
    return resp.json()

if __name__ == "__main__":
    session = str(uuid.uuid4())
    parts = [{"content_type": "application/json",
              "content": {"patient_id": "P12345", "check": "vitals", "heart_rate": 110}}]
    metadata = {"urgency": "high", "domain": "cardiology"}
    print("→ Sending to PatientDataAgent …")
    resp1 = send_message(sender="MonitoringSystem", recipient="PatientDataAgent",
                         session_id=session, parts=parts, metadata=metadata)
    print("← Response:", resp1)
    time.sleep(1)
```
**Flow:**
1. **MonitoringSystem** (client) → **PatientDataAgent** ko vitals bhejta hai: patient **P12345**, **heart_rate 110**.
2. 110 > 100 hai, isliye PatientDataAgent **AlertAgent** ke liye alert message banata hai aur **direct response** mein wapas deta hai.
3. Multi-step simulate karna ho to `resp1["recipient"]` (AlertAgent) ko agla message bhej sakte hain.

> **A2A concepts code mein kahan hain:** Message + Parts (`MessagePart`, content types), session_id, sender/recipient, metadata, agent registry (Agent Card / discovery), aur HTTP par communication (A2A ki requirement).

---

## Quick Revision — Top Points

1. **A2A** = Google, **April 9, 2025**, **Google Cloud Next '25**. Open protocol hai, alag vendors/frameworks ke agents ko communicate karwata hai. **IBM BeeAI ke ACP** jaisa. **Universal translator.**
2. crewAI/LangChain sirf apne ecosystem mein kaam karte hain. A2A ek **messaging tier** hai jo sab ko jorti hai.
3. Protocol ki 5 requirements: **Interoperability, Extensibility, Security, Efficiency, Standardization.**
4. Components: **Agent Card, A2A Server, A2A Client, Tasks, Messages, Artifacts, Streaming, Push Notifications, Part** (TextPart, FilePart, DataPart).
5. 4 core functions: **Capability Discovery** (Agent Card, JSON, SOA registry jaisa), **Task & State Management** (created, in-progress, completed, failed), **Secure Collaboration**, **UX Negotiation**.
6. 6 advantages: **Standardized communication, Loose coupling, Dynamic discovery, Multimodal, Extensible, Enterprise support.**
7. Transport: **HTTP(S) zaroori**. 3 transports: **JSON-RPC 2.0, gRPC, HTTP+JSON/REST**, kam az kam ek implement karna hai, teeno barabar hain.
8. **MCP = Agent → Tool**, **A2A = Agent ↔ Agent**, **API = Client ↔ Server**. Discovery: MCP mein **Tool Descriptions**, A2A mein **Agent Cards**. Complexity: MCP **Moderate**, A2A **High**.
9. 5 layers: **UI → Agent Management → Core Protocol → Tool Integration → Security & Auth.**
10. 5 components: **A2A Communication Module, MCP Tool Module, Agent Core, Context Manager, Security Manager.**
11. Considerations: **Security** (OAuth 2.0, JWT, TLS), **Scalability**, **Error handling** (retry, fallback, graceful degradation), **Performance** (connection pooling, batch, async I/O), **Monitoring** (structured logging, distributed tracing, metrics).
12. Use cases: **Recruitment, Customer Support, Code Review, Developer Support**, har ek mein 4 agents, aapas mein A2A aur tools ke liye MCP.
