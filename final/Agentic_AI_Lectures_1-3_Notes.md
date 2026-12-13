# Agentic AI — Lectures 1, 2, 3 (Fall 2026) — Complete Notes (Roman Urdu + English)

> Instructor: Dr. Muhammad Farrukh Shahid Syed — AI Department, School of Computing, NUCES-FAST Karachi
> Slides: 114 pages. Har slide cover ki gayi hai — text, charts, tables aur diagrams sab.

---

## PART 0 — Course Intro & Policies (Slides 1–9)

Ye exam mein shayad na aaye, lekin record ke liye:

- **Course Description** — "Interesting Ingredient" (slide sirf title hai).
- **Class Room Policies:**
  - Late ho to class mein mat aao.
  - Time pass ke liye ya kam interest ke saath class mein mat baitho.
  - Full motivation aur passion ke saath aao — "you are in the class to learn something new".
  - **Lecture recording aur board ki photos lena allowed nahi.**
- **Google Classroom code:** `kit2xgj2`
- **Course Policies:** Assignments due date ke andar submit karni hain. Office hours: **Wednesday 2:00 PM – 3:30 PM, Main Campus.**
- **Communication:** Email karo — **Subject mein Class aur Student ID clearly likho.** Ya office (AI & Data Science Department) contact hours mein visit karo, ya class mein discuss (time availability par depend).
- **Course Objectives:** "Discussed in the first class."

---

## PART 1 — "AI World at a Glance" — Stanford AI Index Report 2025 (Slides 10–38)

Ye sab data **Stanford HAI — AI Index Report 2025** se hai. Slide 11–12 par "Do you know?" questions hain — inke answers neeche charts se nikaale hain. **Ye quiz/MCQ mein aa sakte hain, numbers yaad karo.**

### "Do you know?" — Questions aur Answers

| # | Question | Answer |
|---|----------|--------|
| 1 | AI publications in CS, 2013–2023? | ~**102K (2013) → 242.74K (2023)** — double se zyada |
| 2 | Top region? | **East Asia and Pacific — 34.46%** |
| 3 | Top sector? | **Academia — 84.91%** |
| 4 | Top 3 countries (highly cited top-100 papers, 2023)? | **US (50), China (34), Germany & Hong Kong (7 each)** |
| 5 | Top topics? | **Machine Learning (183.78K)**, Computer Vision (114.61K), Pattern Recognition (62.90K) |
| 6 | Top 2 notable AI models by organization (2014–2024)? | **Google (187), Meta (82)** |
| 7 | Output price per million tokens? | o1 **$60**, Claude 3.5 Sonnet $15, Mistral Large 2 $6, Gemini 1.5 Pro $5, Llama 3.1 405B $3.50, DeepSeek R1 **$2.19** |
| 8 | CO2 emission AlexNet vs GPT-4? | AlexNet **negligible (~0.01 ton)**, GPT-4 **5,184 tons** |

### Har chart ki detail

**1. Number of AI publications in CS worldwide (2013–23)**
- Ye wo publications hain jinke paas **OpenAlex catalog** mein Computer Science (CS) label hai aur AI Index ne unhein AI-related classify kiya.
- 2013 ≈ 102K → 2017 ≈ 117K → 2019 ≈ 164K → 2021 ≈ 204K → 2022 ≈ 203K → **2023 = 242.74K**.

**2. AI publications by venue type (2023)**
- **Journal 101.57K** (sabse zyada), **Conference 83.30K**, **Repository 44.54K** (2022 se 2023 mein bohot jump — arXiv jaisi jagah), Book 10.73K, Other 1.64K, Dissertation 0.96K.

**3. AI publications by region (% of total, 2023)**
- **East Asia & Pacific 34.46%** (top), Unknown 19.37%, Europe & Central Asia 18.15%, North America 10.31%, **South Asia 9.98%** (Pakistan isi mein), Middle East & North Africa 5.18%, Latin America & Caribbean 1.66%, Sub-Saharan Africa 0.89%.

**4. AI publications by sector (2023)**
- **Academia 84.91%**, Industry 7.14%, Government 4.90%, Nonprofit 1.70%, Other 1.35%.

**5. Sector by geographic area (2023) — US / Europe / China**
- Academia: US 75.61%, Europe 79.49%, **China 84.45%**
- Industry: **US 16.49%**, Europe 9.62%, China 8.02%
- Nonprofit: US 4.02%, Europe 4.09%, China 0.58%
- Government: US 3.88%, Europe 6.79%, China 6.96%
- Matlab: **US mein industry ka role sabse bara**, China mein academia ka.

**6. AI publications by top topics (2023, thousands)**
- Machine Learning 183.78 → Computer Vision 114.61 → Pattern Recognition 62.90 → NLP 41.40 → Knowledge-based systems 21.82 → Evolutionary computation 17.34 → **Generative AI 13.07** (2022–23 mein tez jump) → Logic & reasoning 12.00 → **Multi-agent systems 11.28** → Robotics 5.25.

**7. Highly cited publications in top 100, by country (2021 / 2022 / 2023)**
- US 64 / 59 / **50**, China 33 / 34 / **34**, Germany 10 / 7 / 7, Hong Kong 8 / 4 / 7, Canada 4 / 3 / 6, South Korea 3 / 1 / 6, UK 7 / 6 / 5, UAE 1 / 2 / 4, Israel 1 / 3 / 4, Singapore 7 / 4 / 4.

**8. Highly cited publications in top 100, by organization (2023)**
- **Google 8, Tsinghua University 8**, Carnegie Mellon 6, Microsoft 6, Beijing Academy of AI 5, HKUST 5, Shanghai AI Lab 5, Chinese Academy of Sciences 4, Meta 4, Nvidia 4. (Google ka 2022 mein 20 tha.)

**9. AI patents granted worldwide (2010–23)**
- 2010 mein ~3–4K → **2023 mein 122.51K**. Exponential growth.

**10. Granted AI patents by geography (% of world, 2023)**
- **China 69.70%**, US 14.16%, Rest of world 13.00%, Europe 2.77%, India 0.37%.
- China ne 2017 ke aas paas US ko cross kiya.

**11. Notable AI models by geography (2024)** — Source: Epoch AI
- **US 40**, China 15, France 3, Canada / Israel / Saudi Arabia / South Korea 1 each.

**12. Notable AI models by organization (2024)**
- **Google 7, OpenAI 7**, Alibaba 6, Apple 4, Meta 4, Nvidia 4, Anthropic 3, Mistral AI 3, ByteDance / DeepSeek / MIT / Tencent / UC Berkeley / Writer / Zhipu AI 2 each. (MIT aur UC Berkeley academia hain, baqi industry.)

**13. Notable AI models by organization 2014–24 (sum)**
- **Google 187, Meta 82**, Microsoft 39, OpenAI 36, CMU 25, Stanford 25, Tsinghua 22, UC Berkeley 22, Nvidia 17, Oxford 16, MIT 15, Salesforce 15, Univ. of Washington 15, Alibaba 14, Allen Institute for AI 12 (research collective).

**14. Notable AI models by access type (2014–24)**
- Categories: **API access, Hosted access (no API), Open weights (noncommercial), Open weights (restricted use), Open weights (unrestricted), Unreleased, Unknown.**
- Totals: 2014=32, 2019=72, 2023=**105** (peak), 2024=61. 2024 mein **API access 20** sabse bara hissa.

**15. Number of parameters of notable AI models (2003–24)**
- Log scale. Waqt ke saath parameters **100 se 1 Trillion** tak gaye. Bare models zyada tar **Industry** ke hain.

**16. Parameters of select notable models (2012–24)**
- AlexNet (2012, ~60M, academia) → Transformer (2017) → BERT-Large, RoBERTa Large (~340M) → **GPT-3 175B** (2020) → Megatron-Turing NLG 530B, PaLM 540B, ERNIE 3.0 Titan (2021–22) → Llama 2-70B, Mistral Large 2, Qwen2.5-72B → **DeepSeek-V3 (~1T, 2024)**.

**17. Output price per million tokens** — table upar dekho (o1 sabse mehnga $60, DeepSeek R1 sabse sasta $2.19).

**18. Estimated training cost (2017–24)**
- Transformer **$670** (2017), RoBERTa Large $160K, GPT-3 $4M, Megatron-Turing $6M, LaMDA $1M, PaLM $12M, **GPT-4 $79M**, PaLM 2 $29M, Llama 2-70B $3M, Falcon-180B $26M, **Gemini 1.0 Ultra $192M (sabse mehnga)**, Mistral Large $41M, Llama 3.1-405B $170M, Grok-2 $107M.

**19. Training cost vs training compute (petaFLOP)**
- Jitna zyada **compute (FLOP)**, utni zyada **cost** — dono log scale par seedhi line jaisa relation.

**20. Peak computational performance of ML hardware (2008–24)**
- Precisions: **FP32, FP16, TF32 (19-bit), Tensor-FP16/BF16**. Performance ~1 TFLOP/s (2008) se ~10^16 FLOP/s (2024) tak.

**21. Nvidia data center GPUs performance (FLOP/s)**
- **P100 (2016): 1.87×10^13**, V100 (2017): 1.25×10^14, A100 (2020): 3.12×10^14, **H100 (2022): 9.89×10^14**.

**22. Energy efficiency** — Nvidia **B100 (March 2024): 2.5 trillion FLOP/s per watt**, jabke **P100 (April 2016): 74 billion FLOP/s per watt**. Yani **B100 33.8 guna zyada energy efficient** hai.

**23. Power draw**
- Original **Transformer (2017): ~4,500 watts**.
- **PaLM**: 2.6 million watts — Transformer ka ~**600 guna**.
- **Llama 3.1-405B (2024)**: 25.3 million watts — Transformer ka **5,000+ guna**.

**24. Carbon emissions (training)**
- AlexNet: negligible. **GPT-3 (2020): ~588 tons**, **GPT-4 (2023): 5,184 tons**, **Llama 3.1 405B (2024): 8,930 tons**.
- **DeepSeek V3** (2024, performance OpenAI o1 jaisi) — emissions **GPT-3 ke barabar** (yani efficient).

**25. Carbon emissions vs parameters** — AlexNet (Toronto) aur VGG16 (Oxford) neeche-left; BERT-Large, RoBERTa Large beech mein; GPT-3, GLM-130B, DeepSeek v3, Megatron-Turing, Falcon-180B, Llama 3.1 405B, **GPT-4** upar-right (zyada parameters = zyada CO2).

> **Key takeaway:** AI tezi se grow kar raha hai — publications, patents, models, parameters, cost, compute, energy aur carbon sab barh rahe hain. Hardware zyada efficient ho raha hai.

---

## PART 2 — Agents ki Basics (Classical AI) (Slides 39–60)

Ye hissa **Russell & Norvig — "Artificial Intelligence: A Modern Approach" (3rd Ed.)** se hai. **Exam ke liye sabse important part.**

### 2.1 Agent kya hai?
- **"An agent is just something that acts."** — Lafz *agent* Latin word **"agere" = "to do"** se aaya hai (slide par "agree" likha hai, asal mein agere).
- Agent sirf normal kaam nahi karta — ye **operating environment ko sense karta hai, decision leta hai**, etc.
- **"AI agent" term pehli baar 1998 mein C. Castelfranchi** ne introduce ki — paper: *"Modelling social action for AI agents"*, Artificial Intelligence journal, vol. 103.

### 2.2 Agents and Environments
- **Definition:** Agent apne **environment** ko **sensors** ke zariye **perceive** karta hai aur **actuators** ke zariye us environment par **act** karta hai.
- Diagram: Environment → **Percepts** → Sensors → [? agent ka dimagh] → Actuators → **Actions** → Environment.
  - Example: Insaan — sensors = aankhein, kaan; actuators = haath, pair.
  - Robot — sensors = camera, infrared; actuators = motors.
  - Software agent — sensors = keyboard input, files, network packets; actuators = screen par display, file likhna, packet bhejna.

### 2.3 Important Terminologies
- **Percept:** Jo cheez agent ke sensors **is waqt** perceive kar rahe hain (current input).
- **Percept Sequence:** Agent ne **ab tak jo kuch bhi perceive kiya — uski complete history.**
- Agent ka kisi bhi lamhe par action choose karna depend kar sakta hai: uske **built-in knowledge** par aur **ab tak ke poore percept sequence** par.

### 2.4 Agent Function vs Agent Program
- **Agent Function:** Mathematically agent ka behaviour — ek function jo **kisi bhi percept sequence ko ek action par map karta hai.** `f: P* → A`
  - Isay **table** ki shakal mein likha ja sakta hai: har possible percept sequence try karo aur record karo ke agent kya action leta hai.
  - Ye **abstract mathematical description** hai.
- **Agent Program:** Agent function ka **concrete implementation**, jo kisi **physical system** (architecture) par chalta hai.
- **Yaad rakho:** *Agent function is implemented by an agent program.*

**TABLE-DRIVEN-AGENT pseudo-code:**
```
function TABLE-DRIVEN-AGENT(percept) returns an action
  persistent: percepts, a sequence, initially empty
              table, a table of actions, indexed by percept sequences, initially fully specified
  append percept to the end of percepts
  action ← LOOKUP(percepts, table)
  return action
```
- Har naye percept par call hota hai, ek action return karta hai, aur **poora percept sequence memory mein rakhta hai.**

### 2.5 Table-driven approach ka Problem
- Agar **P** = possible percepts ka set, aur **T** = agent ki lifetime (total percepts jo wo receive karega), to lookup table mein entries:

  **Σ (t=1 to T) |P|^t**

- Matlab table **astronomically bara** ho jata hai — na store ho sakta hai, na banaya ja sakta hai, na seekha ja sakta hai.

#### Problem 1.1 (Numerical — exam mein aa sakta hai!) — Automated car
Ek camera: 30 frames/sec, 1080×720 pixels, 24-bit color → ~70 MB/s. (Typical car mein 8 cameras.)

| # | Cheez | Calculation | Answer |
|---|-------|-------------|--------|
| 1 | Pixels per frame | 1080 × 720 | **777,600 pixels** |
| 2 | Bits per frame (1 camera) | 777,600 × 24 | **18,662,400 bits** |
| 3 | Bytes per frame | 18,662,400 ÷ 8 | **2,332,800 bytes ≈ 2.33 MB** |
| 4 | Frames per second per camera | given | **30 fps** |
| 5 | Bits in 1 second of percept | 18,662,400 × 30 | **559,872,000 bits ≈ 70 MB/s** ✔ |
| 6 | Bits in 1 hour | 559,872,000 × 3600 | **2,015,539,200,000 ≈ 2.02 × 10¹² bits** |
| 7 | Lookup table entries in 1 hour | neeche dekho | **≈ 10^600,000,000,000** |

**Step 7 ki explanation:**
- Ek frame mein 18,662,400 bits hain, to possible different frames: **|P| = 2^18,662,400**
- 1 ghante mein frames: **T = 30 × 3600 = 108,000**
- Entries ≈ |P|^T = 2^(18,662,400 × 108,000) = **2^(2.0155 × 10¹²)**
- 10 ki power mein: 2.0155×10¹² × log₁₀2 (0.301) ≈ 6.07 × 10¹¹ → **≈ 10^(600 billion) entries** (Russell-Norvig bhi yahi kehti hai: "over 10^600,000,000,000 entries").
- Comparison: Observable universe mein atoms sirf ~10^80 hain! Isliye table-driven agent impossible hai.
- (8 cameras ke saath ye aur bhi kai guna zyada.)

### 2.6 Classical Agents ki 4 types (+ Learning)
1. **Simple reflex agents**
2. **Model-based reflex agents**
3. **Goal-based agents**
4. **Utility-based agents**
\+ **Learning agents** (koi bhi type learning agent ban sakti hai)

---

### 2.7 Simple Reflex Agent
- **Sabse simple** agent.
- Action sirf **current percept** ki basis par select karta hai — **baaqi percept history ignore karta hai.**
- **Condition–action rules** use karta hai (if-then rules). Example: "if car-in-front-is-braking then initiate-braking".

**Diagram:** Sensors → "What the world is like now" → (+ Condition-action rules) → "What action I should do now" → Actuators.

**Vacuum Cleaner World (classic example):**
- Sirf **2 locations: A aur B.** Har location **Clean** ya **Dirty** ho sakti hai.
- Agent **Left/Right move** kar sakta hai aur jis square par hai usay **Suck (clean)** kar sakta hai.
- Percept = **[location, status]**, e.g. [A, Dirty].

Partial tabulation of agent function:

| Percept sequence | Action |
|---|---|
| [A, Clean] | Right |
| [A, Dirty] | Suck |
| [B, Clean] | Left |
| [B, Dirty] | Suck |
| [A, Clean], [A, Clean] | Right |
| [A, Clean], [A, Dirty] | Suck |
| ... | ... |
| [A, Clean], [A, Clean], [A, Clean] | Right |
| [A, Clean], [A, Clean], [A, Dirty] | Suck |

```
function REFLEX-VACUUM-AGENT([location, status]) returns an action
  if status = Dirty then return Suck
  else if location = A then return Right
  else if location = B then return Left
```
```
function SIMPLE-REFLEX-AGENT(percept) returns an action
  persistent: rules, a set of condition–action rules
  state ← INTERPRET-INPUT(percept)
  rule ← RULE-MATCH(state, rules)
  action ← rule.ACTION
  return action
```

**Highlighted points (important!):**
- Vacuum agent program table ke muqable mein **bohot chhota** hai.
- Sab se bari reduction: **percept history ignore karne se** relevant percept sequences **4^T se sirf 4** reh jaate hain. (4 kyun? 2 locations × 2 status = 4 possible percepts.)
- Ek aur chhoti reduction: jab current square **dirty** ho to action **location par depend nahi karta** (dono jagah Suck).

**Limitations:**
- *"Simple reflex agents have the admirable property of being simple, but they are of limited intelligence."*
- Ye **sirf tab kaam karta hai jab environment FULLY OBSERVABLE ho** — yani sahi decision sirf current percept se liya ja sake.
- **Worst agar environment fully observable nahi hai** (partially observable) — infinite loops mein phans sakta hai.

---

### 2.8 Model-based Reflex Agent
- **Partial observability** handle karne ka sabse effective tareeqa: agent world ke us hisse ka **track rakhe jo wo abhi nahi dekh sakta.**
- Agent ek **internal state** maintain karta hai jo **percept history par depend** karti hai aur current state ke kuch **unobserved aspects** reflect karti hai.
- Internal state update karne ke liye **2 kinds of knowledge** chahiye:
  1. **Transition Model** — "how the world works": world time ke saath kaise badalti hai. Iske 2 hisse:
     - **Agent ke actions ka effect** ("What my actions do")
     - **World khud kaise evolve hoti hai**, agent se independent ("How the world evolves")
     - (Simple Boolean circuits se le kar complete scientific theories tak — sab transition model kehlata hai.)
  2. **Sensor Model** — world ki state agent ke **percepts mein kaise reflect** hoti hai.
- **Transition model + Sensor model** mil kar agent ko world state track karne dete hain (jitna sensors ki limitation allow kare).
- Jo agent ye models use kare = **model-based agent**.

**Diagram:** State, How the world evolves, What my actions do → "What the world is like now" → (+ Condition-action rules) → "What action I should do now" → Actuators. (Dotted arrow state ko update karta hai.)

```
function MODEL-BASED-REFLEX-AGENT(percept) returns an action
  persistent: state, the agent's current conception of the world state
              transition_model, how the next state depends on current state and action
              sensor_model, how the current world state is reflected in the agent's percepts
              rules, a set of condition–action rules
              action, the most recent action, initially none
  state ← UPDATE-STATE(state, action, percept, transition_model, sensor_model)
  rule ← RULE-MATCH(state, rules)
  action ← rule.ACTION
  return action
```

**Dynamical Bayesian Network (DBN) — slide 53:**
- Signal representation aur model learning ko **Dynamical Bayesian Network** mein map kiya ja sakta hai.
- 3 layers, time ke saath (Time Evolution, har column = ek **time slice**):
  - **Generalized superstates** (S̃₀, S̃₁ … S̃ₖ) — top level
  - **Generalized states** (X̃₀, X̃₁ … X̃ₖ) — middle
  - **Measurements** (Z₀, Z₁ … Zₖ) — jo sensor actually dekhta hai
- Arrows: superstate → state → measurement (neeche), aur har level agle time step par jata hai (aage). Ye model-based agent ke internal state tracking ka probabilistic form hai.

---

### 2.9 Goal-based Agent
- Sirf **current state** jaanna hamesha kaafi nahi hota ke kya karna hai. (Example: chauraahe par — left, right ya seedha? Ye depend karta hai ke **jaana kahan hai**.)
- Agent ko **goal information** chahiye jo **desirable situations** describe kare.
- Agent program is goal ko **model** (wahi jo model-based mein tha) ke saath combine kar ke aise actions choose karta hai jo **goal achieve** karein.
- Naya box diagram mein: **"What it will be like if I do action A"** — yani future sochta hai (search & planning). Phir **Goals** dekh kar "What action I should do now".

---

### 2.10 Utility-based Agent
- Zyada tar environments mein **sirf goals kaafi nahi** high-quality behaviour ke liye.
- Goals sirf **crude binary distinction** dete hain: **"happy" vs "unhappy"** (goal mila ya nahi).
- Behtar **performance measure** chahiye jo different world states ko compare kare ke wo agent ko **kitna** happy karengi. (Example: manzil tak to har raasta pohanchata hai, lekin kaunsa **tez, safe, sasta** hai?)
- "Happy" scientific nahi lagta, isliye economists aur computer scientists **"utility"** lafz use karte hain.
- **Utility function** = performance measure ka **internalization** (agent ke andar performance measure ka version).
- Diagram mein naya box: **"How happy I will be in such a state"** (Utility).

---

### 2.11 Learning Agents
- Learning ka faida: agent **shuru mein unknown environments** mein bhi kaam kar sakta hai aur apne **initial knowledge se zyada competent** ban sakta hai.
- **Koi bhi type** (model-based, goal-based, utility-based) learning agent ban sakti hai (ya nahi).
- **4 conceptual components:**
  1. **Learning element** — **improvements** karne ka zimmedar.
  2. **Performance element** — **external actions select** karna (yahi pehle wala poora agent hai).
  3. **Critic** — batata hai agent **kaisa perform kar raha hai**, ek fixed **performance standard** ke against; learning element ko **feedback** deta hai. Learning element is feedback se decide karta hai ke performance element ko kaise modify karein.
  4. **Problem generator** — aise actions suggest karta hai jo **naye aur informative experiences** dein (exploration).
- **Diagram flow:** Performance standard → Critic ← Sensors; Critic —feedback→ Learning element; Learning element —changes→ Performance element; Performance element —knowledge→ Learning element; Learning element —learning goals→ Problem generator → Performance element → Actuators.

### 2.12 Wake-up Call (Fill in the blanks — answers)
1. An **Agent** is something that perceives and acts in an environment.
2. The **Agent function** for an agent specifies the action taken by the agent in response to any percept sequence.
3. **Reflex** agents respond directly to percepts, whereas **Model-based** agents maintain internal state to track aspects of the world that are not evident in the current percept.
4. All agents can improve their performance through **Learning**.

*"Congratulations — You are now agents"* 🙂

---

## PART 3 — Background: Pre-ChatGPT Agents (Slides 61–64)

- **2022 se pehle (Before ChatGPT Era)** autonomous/intelligent agents ki development AI ke **foundational paradigms** mein thi — khaas kar **Multi-Agent Systems (MAS)** aur **Expert Systems** — jo **social action** aur **distributed intelligence** par zor dete thay.
- **Castelfranchi (1998):** **Social action, structure, aur mind** ki **ontological categories** introduce kin. Argument: **sociality** individual agents ke actions aur **cognitive processes** se ek **shared environment** mein emerge hoti hai. **Goal delegation** aur **goal adoption** jaise concepts **cooperation** aur **organizational behavior** ki basis hain.
- **Ferber (1999):** MAS ka comprehensive framework. Agents = entities with **autonomy, perception, aur communication** capabilities. Applications: **distributed problem-solving, collective robotics, synthetic world simulations**.
- Ye systems **specific tasks** ke liye, **predefined rules**, **limited autonomy**, aur dynamic environments mein **minimal adaptability** ke saath design hote thay.
- Agent-like systems zyada tar **reactive** ya **deliberative** thay — **symbolic reasoning, rule-based logic, scripted behaviors** par — na ke modern agents ki tarah learning-driven, context-aware.
- **Examples:**
  - **Expert systems** — **knowledge bases + inference engines** se insaani decision-making emulate karte thay, e.g. medical diagnosis mein **MYCIN**.
  - **Reactive agents** — robotics mein **sense-act cycles**, **hardcoded rules** par, e.g. early autonomous vehicle **Stanford Cart**.
  - **Multi-agent systems** — distributed entities mein coordination, e.g. **supply chain management** mein **auction-based resource allocation**.
- In early systems mein **generative capacity, self-learning, aur environmental adaptability** nahi thi — jo modern agentic AI **deep learning, reinforcement learning, aur large-scale data** se laata hai.

---

## PART 4 — Market Size (Slides 65–68) — Precedence Research

### AI Market (overall)
| Item | Value |
|---|---|
| Market size 2025 | **USD 757.58 Billion** |
| Market size 2026 | **USD 900.00 Billion** |
| Market size 2035 | **USD 4,216.29 Billion** |
| Growth (2026–2035) | **CAGR 18.73%** |
| Base year / Forecast | 2025 / 2026–2035 |
| Segments | Technology, Solution, End Use, Regions |

- **By region (2025):** North America **36.92%**, Europe 25.97%, Asia Pacific 25.50%, LAMEA 11.61%.
- **By solution (2025):** **Services 39.20%**, Software 37.00%, Hardware 23.80%.
- **By technology (2025):** **Deep Learning 37.40%**, Machine Learning 27.70%, NLP 20.40%, Machine Vision 14.60%.

### Agentic AI Market
| Item | Value |
|---|---|
| Market size 2025 | **USD 7.55 Billion** |
| Market size 2026 | **USD 10.86 Billion** |
| Market size 2034 | **USD 199.05 Billion** |
| Growth (2025–2034) | **CAGR 43.84%** |
| Dominating region | **North America** |
| Fastest growing region | **Asia Pacific** |
| Base year / Forecast | 2024 / 2025–2034 |
| Segments | Application Domain, Technology Stack, End-User Industry, Deployment Mode, Intelligence Level, Region |

- **Global value chart (market.us):** 2024 = **$5.2B** → 2034 = **$196.6B**, CAGR **43.8%**. Product types: **Ready-To-Deploy Agents** aur **Build-Your-Own Agents**.
- **North America 2023: US$ 1.97 Bn** — sabse bara share.
- **By agent system (2024): Multi Agent 66.4%**, Single Agent ~33.6%.

> Note: Agentic AI ka CAGR (~44%) overall AI (~19%) se **kahin zyada** — yani ye sabse tezi se barhne wala hissa hai.

---

## PART 5 — AI Landscape Transition: GenAI → AI Agents → Agentic AI (Slides 69–75)

- **Google Trends (Fig. 1):** **Nov 2022 (ChatGPT era)** ke baad "AI Agents" aur "Agentic AI" ki searches barhti gayi; late 2024–2025 mein bohot tezi.
- Ye shift agent design ke evolution se jura hai: **pre-2022** — constrained, **rule-based** environments; **post-ChatGPT** — **learning-driven, flexible architectures**.
- **ChatGPT release — November 2022** = **pivotal inflection point**: adoption, investment, research mein global surge.
- Landscape shift hua: **standalone LLMs → autonomous, task-oriented frameworks**.
- Do **post-generative phases**: **AI Agents** aur **Agentic AI**.

**Timeline:**
1. **2023 — Generative Agents:** LLM-based systems jo prompts se **novel outputs** (text, images, code) banate hain. Examples: **GitHub Copilot** (conversational/coding assistant), **Jasper** (content generation), **Midjourney** (creative tool). Domains: digital design, marketing, software prototyping.
2. **AI Agents:** Frameworks jaise **AutoGPT** aur **BabyAGI** — LLMs ko **feedback loops** mein embed kar ke **dynamically plan, act, aur adapt** karna, goal-driven environments mein.
3. **Late 2023 — Agentic AI:** Complex **multi-agent systems** jahan **specialized agents** mil kar **goals decompose** karte hain, **communicate** aur **coordinate** karte hain shared objectives ki taraf.
4. **2025 — Google ka Agent-to-Agent (A2A) protocol:** Proposed standard taa ke different frameworks aur vendors ke agents ke beech **seamless interoperability** ho.
5. **CrewAI** jaisi architectures distributed roles mein decision-making **orchestrate** karti hain — high-stakes applications: **autonomous robotics, logistics management, adaptive decision-support**.

### Definitions (VERY IMPORTANT)
- **AI Agents:** Typically **single-entity systems** jo **goal-directed tasks** perform karte hain — **external tools invoke** kar ke, **sequential reasoning** apply kar ke, aur **real-time information** integrate kar ke **well-defined functions** complete karte hain.
- **Agentic AI:** **Multiple, specialized agents** ka system jo **coordinate, communicate**, aur broader workflow mein **subtasks dynamically allocate** karte hain.
- Ye **architectural distinction** scalability, adaptability, aur application scope mein bare differences laata hai.
- **AI Agents → modular, tool-assisted tasks**; **Agentic AI → orchestrated multi-agent operations**.
- Ye farq **benchmarking aur evaluation** ke liye bhi zaroori hai: **performance metrics, safety protocols, resource requirements** individual agents aur distributed systems mein alag hote hain.

---

## PART 6 — Foundational Understanding of AI Agents (Slides 76–83)

- **AI Agents** = **autonomous software entities** jo **bounded digital environments** mein **goal-directed task execution** ke liye engineered hain.
- Ye **structured ya unstructured inputs perceive** karte hain, **contextual information par reason** karte hain, aur objectives ki taraf **actions initiate** karte hain — aksar **human users ya subsystems ke surrogate** (qaim-maqam) ban kar.
- **Conventional automation scripts** **deterministic workflows** follow karte hain; AI agents **reactive intelligence** aur **limited adaptability** dikhate hain — dynamic inputs interpret kar ke outputs reconfigure karte hain.

### Core Characteristics of AI Agents (Fig. 2) — 3 cheezein
1. **Autonomy — "Minimal human intervention":** Deployment ke baad **kam ya baghair human intervention** ke kaam. Initialize hone ke baad environmental inputs perceive, contextual data par reason, aur **real-time** mein predefined/adaptive actions execute.
2. **Task-Specificity — "Narrow, well-defined tasks":** **Purpose-built** narrow tasks ke liye. Fixed domain mein **repeatable operations** — e.g. **email filtering, database querying, calendar coordination.**
3. **Reactivity and Adaptation — "Responding to changes":** Dynamic inputs se interact — real-time stimuli jaise **user requests, external API calls, software environment mein state changes**. Kuch systems mein **rudimentary learning** — **feedback loops, heuristics, ya updated context buffers** se behaviour refine — e.g. **personalized recommendations, conversation flow management**.

### Foundational Models: LLMs aur LIMs ka role
- **LLMs (Large Language Models)** aur **LIMs (Large Image Models)** contemporary agents ke **core reasoning aur perception engines** hain.
- Ye agents ko environment se intelligently interact, **multimodal inputs** samajhne, aur **hard-coded automation se aage complex reasoning** karne dete hain.

**LLMs** — e.g. **GPT-4, PaLM**
- Books, web content, dialogue corpora ke **massive text datasets** par trained.
- **Emergent capabilities:** natural language understanding, question answering, summarization, dialogue coherence, **symbolic reasoning**.
- Agent architecture mein LLM = **primary decision-making engine** — user query **parse**, **multi-step solutions plan**, aur **natural responses generate**.
- Example: **GPT-4 powered customer support agent** — complaint samjhe, **tool integration** se backend systems query kare, aur contextually appropriate aur **emotionally aware** jawab de.

**LIMs** — e.g. **CLIP, BLIP-2**
- **Image-text pairs** par trained; agent ko **visual domain** mein le jaate hain.
- Tasks: **image classification, object detection, vision-language grounding**.
- Domains: **robotics, autonomous vehicles, visual content moderation**.

- LLMs/LIMs aksar **inference APIs** se access hote hain — **OpenAI, HuggingFace, Google Gemini**.
- Ye **composability** prototyping tez karti hai, aur frameworks jaise **LangChain** aur **AutoGen** LLM/LIM outputs ko task workflows mein **orchestrate** karte hain.

**Fig. 3 — Drone example (Sakran, Pakistan):** AI agent–enabled **drone** autonomously **orchard inspect** karta hai, **vision models** se **diseased crops aur damaged branches** (healthy vs unhealthy crop) identify karta hai, aur targeted horticultural interventions ke liye **real-time alerts** trigger karta hai.

---

## PART 7 — Generative AI as a Precursor (Slides 84–90)

- Literature mein common theme: **Generative AI agentic intelligence ka foundational precursor (pehla qadam)** hai.
- Ye **pretrained LLMs aur LIMs** par chalte hain, jo prompts par **novel content** (text, images, audio, code) **synthesize** karte hain.
- Bohot expressive, lekin fundamentally **reactive**: sirf **explicitly prompt** karne par output dete hain; **khud se goals pursue** ya **self-initiated reasoning** nahi karte.

### Generative AI kya hai?
- **Naya content** (text, audio, video) bana sakta hai jo **human-created data** jaisa ho.
- **LLM-based apps:** GPT, Claude, Gemini etc.
- **Diffusion Models** (images): DALL·E etc.
- **Code generation LLM:** CodeLlama.
- **TTS (Text-to-Speech):** ElevenLabs.

### Gen AI vs Traditional AI (slide 86 — sirf title; class mein discuss hua)
- **Traditional AI** — data ko **analyze/classify/predict** karta hai (e.g. spam detection, fraud detection) — **discriminative**.
- **Gen AI** — **naya content create** karta hai — **generative**.

### Example task: "Goal — Hire an AI Engineer" (slide 87)
Steps: 1. Create JD → 2. Post JD on a platform → 3. Shortlisting → 4. Test and Interviews → 5. Offer letters → 6. Joining / Onboarding.
- **Gen AI** sirf ek step kar sakta hai jab bolo (e.g. "JD likh do").
- **AI Agent** ek specific task tools ke saath kar sakta hai (e.g. JD LinkedIn par post kar de).
- **Agentic AI** poora workflow — har step ke liye specialized agent, aur ek orchestrator sab coordinate kare. *(Ye example yahi farq samjhane ke liye hai.)*

### Key Characteristics of Generative AI
1. **Reactivity:** **Non-autonomous**, sirf **input-driven**. User prompts se trigger; **internal states, persistent memory, ya goal-following mechanisms nahi.**
2. **Multimodal Capability:** Narratives, executable code, realistic images, speech transcripts. Examples: **GPT-4, PaLM-E, BLIP-2** — language-to-image, image-to-text, **cross-modal synthesis**.
3. **Prompt Dependency and Statelessness:** **Stateless** — interactions ke darmiyan context retain nahi karte jab tak explicitly na diya jaye. Lekin **GPT-4.1** jaise naye models **1 million tokens** tak ka **context window** support karte hain aur long-text comprehension behtar hai. Phir bhi inmein **intrinsic feedback loops, state management, ya multi-step planning nahi** — jo autonomous decision-making aur iterative goal refinement ke liye zaroori hain.

### Gen AI Canvas — Builder vs User
**Builder Canvas** (jo LLM banata hai):
- **Transformer Architecture** — models: **encoder-only, decoder-only, encoder-decoder**
- **Pre-training** — training objectives, **tokenization strategies**, training strategies, handling challenges
- **Optimization** — training optimization, **model compression**
- **Fine-tuning** — task specificity, **RLHF**, instruction tuning, **continual pre-training**
- **Evaluation**
- **Deployment**

**User Canvas** (jo LLM use kar ke app banata hai):
- **Building basic LLM applications** — open source, closed source
- **Using LLM APIs** — **LangChain, HuggingFace, Ollama** tool
- **Prompt Engineering** — LLM output improve karna
- **Agents**
- **LLMOps**
- Others: **RAG** (apne data par LLM — "train LLMs on your data"), **Fine-tuning**

---

## PART 8 — Agentic AI: Features, Components, Technical Foundations (Slides 91–99)

### Agentic AI Features (6)
1. **Autonomous**
2. **Goal Oriented**
3. **Planning**
4. **Reasoning**
5. **Adaptivity**
6. **Context Aware**

### Agentic AI Components (5)
1. **Brain** — LLM (sochne/reason karne wala)
2. **Tools** — external APIs, search, calculators, databases
3. **Orchestrator — Manager** — agents ko coordinate karta hai, kaam baant'ta hai
4. **Memory** — short-term/long-term context
5. **Supervisor — HIL (Human-in-the-Loop)** — insaan nigrani/approval ke liye

### Technical Foundations of Agentic AI
Source: **D. B. Acharya, K. Kuppan, B. Divya — "Agentic AI: Autonomous Intelligence for Complex Goals — A Comprehensive Survey," IEEE Access, 2025.**
- Core algorithms aur frameworks jo **goal-directed behavior, contextual adaptation, aur autonomous decision-making** enable karein. 3 cheezein:
  1. **Reinforcement Learning**
  2. **Goal-oriented architectures**
  3. **Adaptive control mechanisms**

**Diagram:** Agentic AI Foundations → **Reinforcement Learning** (→ *Trial and Error* → "Learning through interaction"; aur → **Adaptive Control Mechanisms** → *Environmental Adaptation* → "Adjusting to changes for optimal performance") aur → **Goal-Oriented Architectures** (→ *Modular Structure* → "Managing complex objectives").

**1. Reinforcement Learning (RL)**
- Bohot se agentic systems ka **central** hissa; AI models ko **trial and error** se seekhne ki ability deta hai.
- Agents environment se interact kar ke **cumulative rewards maximize** karna seekhte hain, waqt ke saath actions adapt karte hain.
- Agentic AI ke liye useful kyunke system **feedback ki basis par strategies continuously refine** karta hai.

**2. Goal-Oriented Architectures**
- Agentic AI mein **complex objectives manage** karne ka **structural framework**.
- Traditional architectures aksar **single task** par focus karti hain; goal-oriented architectures agents ko **multiple objectives ek saath prioritize aur pursue** karne deti hain.
- **Modular structure** — bare goals ko **manageable sub-goals** mein toda jata hai.

**3. Adaptive Control Mechanisms**
- Agentic AI ko **changing environments** ke mutabiq adjust karne deti hain.
- Agents external variations (jaise **data shifts** ya **unexpected disruptions**) par apne **parameters recalibrate** karte hain.
- **Meta-learning** ("learning to learn" — pichle experiences se adapt karna seekhna) se zyada **resilience aur flexibility**.

> **RL + Goal-oriented architectures + Adaptive control** = Agentic AI ko **autonomy aur resilience** milti hai, diverse environments mein effectively kaam karne ke liye.

### Architectural Approaches in Agentic AI
- Typically **modular aur hierarchical designs**. Common: **MAS, HRL, Goal-Oriented Modular Architectures.**
1. **Multi-Agent Systems (MAS):** Tasks ko **multiple autonomous agents** mein divide karta hai jo common goal ke liye **collaborate ya compete** karte hain. Useful jab complex goal chhote tasks mein decompose ho sake.
2. **Hierarchical Reinforcement Learning (HRL):** Decision-making **hierarchical** — **high-level agents sub-goals define** karte hain, **low-level agents execute** karte hain. Multiple levels of complexity wale tasks ke liye effective.
3. **Goal-Oriented Modular Architectures:** Agent functions ko **modular components** mein organize — har module task ke specific aspect mein specialized. **Flexibility aur scalability** — modules **reconfigure** kar ke different tasks handle.

---

## PART 9 — AI Agents vs Agentic AI vs Generative AI — Comparison Tables (Slides 100–108)

> **Ye tables exam ke liye sabse zaroori hain — "differentiate" wale questions yahin se aate hain.**

### TABLE I: Key Differences — AI Agents vs Agentic AI
| Feature | AI Agents | Agentic AI |
|---|---|---|
| **Definition** | Autonomous software programs jo **specific tasks** perform karein | **Multiple AI agents** ka system jo **complex goals** ke liye collaborate karein |
| **Autonomy Level** | **High autonomy within specific tasks** | **Higher autonomy** — multi-step, complex tasks manage karne ki ability |
| **Task Complexity** | Typically **single, specific tasks** | **Complex, multi-step** tasks jinmein coordination chahiye |
| **Collaboration** | **Independently** operate | **Multi-agent collaboration** aur information sharing |
| **Learning & Adaptation** | Apne **specific domain** mein learn/adapt | **Wider range** of tasks aur environments mein learn/adapt |
| **Applications** | Customer service chatbots, virtual assistants, automated workflows | Supply chain management, business process optimization, virtual project managers |

### Layered view (Cobus Greyling)
- **Agentic AI** (sabse bahar wala box) ke andar **AI Agent**; AI Agent ke andar **multiple LLMs** aur **MCP (Model Context Protocol)**; MCP ke andar **Tools**; Tools ke andar **Integrations**. Bahar se **Environment** aur **Data** connect hote hain.

### Smart Kitchen System example
- **AI Agent (Single Task):** **Oven** khud dish ko assess (dekh) kar ke **oven settings configure** karta hai. Dish → eye (perception) → oven → settings.
- **Agentic AI (Multi-agent, collaborative):** **Smart Kitchen Hub** center mein, aur ye sab agents coordinate karte hain: **Oven** (suggestions based on inventory & auto config), **Energy Management** (time of day), **Coffee machine** (scheduled), **Fridge** (grocery inventory).

### TABLE II: Taxonomy — Conceptual & Cognitive Dimensions
| Dimension | Generative AI | AI Agent | Agentic AI | Generative Agent (Inferred) |
|---|---|---|---|---|
| **Initiation Type** | Prompt-triggered by user/input | Prompt or goal-triggered **with tool use** | **Goal-initiated** or orchestrated task | Prompt or system-level trigger |
| **Goal Flexibility** | (None) fixed per prompt | (Low) executes specific goal | (**High**) decomposes & adapts goals | (Low) guided by subtask goal |
| **Temporal Continuity** | **Stateless**, single-session output | Short-term continuity within task | **Persistent** across workflow stages | Context-limited to subtask |
| **Learning/Adaptation** | Static (pretrained) | (Might in future) tool selection strategies may evolve | (**Yes**) learns from outcomes | Typically static; limited adaptation |
| **Memory Use** | No memory or short context window | Optional memory or tool cache | **Shared episodic/task memory** | Subtask-local or contextual memory |
| **Coordination Strategy** | None (single-step process) | Isolated task execution | **Hierarchical or decentralized coordination** | Receives instructions from system |
| **System Role** | **Content generator** | **Tool-using task executor** | **Collaborative workflow orchestrator** | Subtask-level modular generator |

### TABLE III: Key Attributes
| Aspect | AI Agent | Agentic AI | Generative Agent |
|---|---|---|---|
| **Primary Capability** | Task execution | **Autonomous goal setting** | Content generation |
| **Planning Horizon** | **Single-step** | **Multi-step** | N/A (content only) |
| **Learning Mechanism** | Rule-based or supervised | **Reinforcement / meta-learning** | Large-scale pre-training |
| **Interaction Style** | **Reactive** | **Proactive** | **Creative** |
| **Evaluation Focus** | Accuracy, latency | Engagement, adaptability | Coherence, diversity |

### TABLE IV: Generative AI vs AI Agents vs Agentic AI
| Feature | Generative AI | AI Agent | Agentic AI |
|---|---|---|---|
| **Core Function** | Content generation | Task-specific execution using tools | Complex workflow automation |
| **Mechanism** | **Prompt → LLM → Output** | **Prompt → Tool Call → LLM → Output** | **Goal → Agent Orchestration → Output** |
| **Structure** | Single model | LLM + tool(s) | Multi-agent system |
| **External Data Access** | None (unless added) | Via external APIs | Coordinated multi-agent access |
| **Key Trait** | **Reactivity** | **Tool-use** | **Collaboration** |

### TABLE V: Core Function and Goal
| Feature | Generative AI | AI Agent | Agentic AI | Generative Agent (Inferred) |
|---|---|---|---|---|
| **Primary Goal** | Create novel content based on prompt | Execute a specific task using external tools | Automate complex workflow or achieve high-level goals | Perform a specific generative sub-task |
| **Core Function** | Content generation (text, image, audio, etc.) | Task execution with external interaction | Workflow orchestration and goal achievement | Sub-task content generation within a workflow |

### TABLE VI: Architectural Components
| Component | Generative AI | AI Agent | Agentic AI | Generative Agent (Inferred) |
|---|---|---|---|---|
| **Core Engine** | LLM / LIM | LLM | **Multiple LLMs** (potentially diverse) | LLM |
| **Prompts** | Yes (input trigger) | Yes (task guidance) | Yes (system goal and agent tasks) | Yes (sub-task guidance) |
| **Tools/APIs** | No (inherently) | **Yes (essential)** | Yes (available to constituent agents) | Potentially (if sub-task requires) |
| **Multiple Agents** | No | No | **Yes (essential; collaborative)** | No (is an individual agent) |
| **Orchestration** | No | No | **Yes (implicit or explicit)** | No (is part of orchestration) |

### TABLE VII: Operational Mechanism
| Mechanism | Generative AI | AI Agent | Agentic AI | Generative Agent (Inferred) |
|---|---|---|---|---|
| **Primary Driver** | Reactivity to prompt | Tool calling for task execution | Inter-agent communication and collaboration | Reactivity to input or sub-task prompt |
| **Interaction Mode** | User → LLM | User → Agent → Tool | User → System → Agents | System/Agent → Agent → Output |
| **Workflow Handling** | Single generation step | Single task execution | Multi-step workflow coordination | Single step within workflow |
| **Information Flow** | Input → Output | Input → Tool → Output | Input → Agent1 → Agent2 → … → Output | Input (from system/agent) → Output |

### TABLE VIII: Scope and Complexity
| Aspect | Generative AI | AI Agent | Agentic AI | Generative Agent (Inferred) |
|---|---|---|---|---|
| **Task Scope** | Single piece of generated content | Single, specific, defined task | Complex, multi-faceted goal or workflow | Specific sub-task (often generative) |
| **Complexity** | Low (relative) | Medium (integrates tools) | High (multi-agent coordination) | Low to Medium (one task component) |
| **Example** | **Chatbot** | **Tavily Search Agent** | **YouTube-to-Blog Conversion System** | Title/Description/Conclusion Generator |

> **Generative Agent (Inferred)** kya hai? Agentic AI system ke andar ek individual agent jo sirf ek **generative sub-task** karta hai (e.g. YouTube-to-Blog system mein sirf Title ya Conclusion likhne wala agent). Ye khud orchestrate nahi karta, orchestration ka hissa hota hai.

### Fig. 8: Architectural Evolution — AI Agents → Agentic AI
- **AI Agents** ke core modules: **Perception → Reasoning → Action**.
- **Agentic AI** mein expand ho kar 4 advanced components (aur unki emergent properties):
  | Component | Emergent property |
  |---|---|
  | **Specialized Agents** | **Multi-Agent Collaboration** |
  | **Advanced Reasoning & Planning** | **Task Decomposition** |
  | **Persistent Memory** | **Shared Context** |
  | **Orchestration** | **System Coordination** |
- Dotted boundary = **layered modularity** aur **distributed, adaptive** agentic intelligence ki taraf transition.

---

## PART 10 — Applications (Slides 109, 111)

### Fig. 9: Applications — 8 core functional domains
**AI Agents (4):**
1. **Customer Support Automation and Internal Enterprise Search**
2. **Email Filtering and Prioritization**
3. **Personalized Content Recommendation, Basic Data Analysis and Reporting**
4. **Autonomous Scheduling Assistants**

**Agentic AI (4):**
1. **Multi-Agent Research Assistants**
2. **Intelligent Robotics Coordination**
3. **Collaborative Medical Decision Support**
4. **Multi-Agent Game AI & Adaptive Workflow Automation**

### Fig. 10: AI Agents in enterprise settings
- **(a) Customer Support Automation:** Customer poochta hai "Where is my order?", employee poochta hai "benefits policy changes retrieve karo" → **AI Agent** jo **CRM & APIs** aur **Vector Store** se jawab nikalta hai.
- **(b) Email Filtering:** **High priority**, **task detection**, **reply suggestions** — **user preferences** ke mutabiq.
- **(c) Personalized Content Recommendation + Basic Data Reporting / Data Analysis.**
- **(d) Autonomous Scheduling Assistant:** "Schedule a meeting" → agent **time slots dhoondta** hai → **calendar mein schedules coordinate** karta hai.

### Fig. 11: Agentic AI applications (4 real-world)
- **(a) Grant Proposal Generation:** **Orchestrator** ke under — **Retriever Agent** (prior proposals retrieve), **Alignment Agent** (solicitation ke saath align), **Formatting Agent** (document structure), **Persistent Memory** (evolving drafts store).
- **(b) Robotic harvest (orchard):** Agentic AI se robotic harvest coordinate — **Drone Mapper**, **Picker Robot**, **Transport Robot**, sab ek **Central Memory Layer** share karte hain.
- **(c) Medical (ICU):** **Diagnostic Agents** (vitals & lab results analyze), **History Retrieval Agent** (electronic health records access), **Treatment Planning Agent** (guidelines ke basis par interventions suggest), aur **Orchestrator** (information integrate kare aur conflicts resolve kare).
- **(d) Game AI / adaptive workflow:** **Narrative Generator**, **NPC Agent**, **Goal Module**, **Feedback Loop**, **Memory Store**, **Incident Escalation**, **Legal Compliance**, **Workflow Orchestrator**.

---

## PART 11 — Limitations / Challenges (Slide 110, Fig. 12)

### (a) AI Agents ki limitations (4)
1. **Lack of Causal Understanding** — **correlation ko causation samajh lena**.
2. **Inherited Limitations from LLMs** — prompt **sensitivity, biases, aur high cost** (aur hallucination).
3. **Incomplete Agentic Properties** — **restricted autonomy aur proactivity**.
4. **Limited Long-Horizon Planning and Recovery** — **shallow long-term reasoning**; lambi planning aur ghalti se recover karna mushkil.

### (b) Agentic AI ke challenges (8 — amplified coordination & stability)
1. **Amplified causality challenges** (ek agent ki ghalti doosre tak phail jati hai)
2. **Communication and coordination bottlenecks**
3. **Emergent behavior and predictability** (system ka behaviour predict karna mushkil)
4. **Scalability and debugging complexity**
5. **Trust, explainability, and verification**
6. **Security and adversarial risks**
7. **Ethical and governance challenges**
8. **Immature foundations and research gaps**

---

## Quick Revision — Exam ke liye Top Points

1. **Agent** = perceives via **sensors**, acts via **actuators**. Latin *agere* = to do. "AI agent" term — **Castelfranchi 1998**.
2. **Percept** vs **Percept sequence** (complete history).
3. **Agent function** (abstract, maps percept sequence → action) vs **Agent program** (concrete implementation on physical system).
4. Table-driven agent entries = **Σ_{t=1}^{T} |P|^t** → impossible (car: ~10^600 billion entries/hour).
5. **Simple reflex** — current percept only, condition-action rules, sirf **fully observable** mein kaam; vacuum: 4^T → 4.
6. **Model-based** — internal state + **transition model** (actions ka effect + world evolution) + **sensor model**; partial observability handle.
7. **Goal-based** — goal information + "what if I do action A".
8. **Utility-based** — utility function = internalized performance measure; "how happy".
9. **Learning agent** — Learning element, Performance element, **Critic**, **Problem generator**.
10. Pre-2022: MAS, expert systems (**MYCIN**), reactive agents (**Stanford Cart**), auction-based supply chain.
11. **ChatGPT — Nov 2022** = inflection point. Phases: Generative Agents (2023) → AI Agents (**AutoGPT, BabyAGI**) → Agentic AI (late 2023) → **Google A2A protocol (2025)**; **CrewAI**.
12. **AI Agent** = single entity + tools + sequential reasoning. **Agentic AI** = multiple specialized agents + coordination + dynamic subtask allocation.
13. AI Agent core traits: **Autonomy, Task-Specificity, Reactivity & Adaptation**.
14. **LLMs** (GPT-4, PaLM) = reasoning engine; **LIMs** (CLIP, BLIP-2) = vision; frameworks **LangChain, AutoGen**.
15. GenAI = **reactive, stateless, prompt-dependent**, multimodal; precursor of agentic AI.
16. Agentic AI features: **Autonomous, Goal-oriented, Planning, Reasoning, Adaptivity, Context-aware**.
17. Components: **Brain, Tools, Orchestrator, Memory, Supervisor (HIL)**.
18. Technical foundations: **RL, Goal-oriented architectures, Adaptive control (meta-learning)**.
19. Architectures: **MAS, HRL, Goal-oriented modular**.
20. Mechanisms: GenAI **Prompt→LLM→Output**; AI Agent **Prompt→Tool Call→LLM→Output**; Agentic AI **Goal→Agent Orchestration→Output**.
21. Key traits: GenAI **Reactivity**; AI Agent **Tool-use**; Agentic AI **Collaboration**.
22. Market: AI **$757.58B (2025) → $4,216.29B (2035), CAGR 18.73%**; Agentic AI **$7.55B (2025) → $199.05B (2034), CAGR 43.84%**, North America dominant, Asia Pacific fastest.
