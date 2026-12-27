## 👋 Hi, I'm Elio

I'm currently pursuing an **MSc in Data Science** at [The Chinese University of Hong Kong, Shenzhen](https://www.cuhk.edu.cn/en?utm_source=chatgpt.com), where I've studied machine learning, natural language processing, data mining, optimization, and generative AI. I earned my BEcon at [Huazhong University of Science and Technology](https://english.hust.edu.cn/?utm_source=chatgpt.com). I was admitted to the Honors Class and later received both the Merit Student distinction and a scholarship for academic excellence.

My background in mathematical economics and data science has led me to the intersection of **decision science and AI**. I’m particularly interested in designing and evaluating AI systems that help people make better decisions under uncertainty. During my internship at CUHK-Shenzhen’s AI Decision Making Lab, I worked on [FrontMind](https://www.frontmind.cn/), focusing on **RAG agent evaluation and user experience**.

*🌏 Photography is my way of seeing the world.<br>
📸 I keep a [visual diary](https://heliossoong.github.io/photosophy/en/) of my journeys, from the first blush on Mount Fuji 🗻 unto the last glow upon the Mediterranean 🌊.*

## 🛠️ Selected projects

### [	LLM Instruction Following](https://github.com/heliossoong/llm-sampling-coverage)

I tested how well two versions of Qwen3-1.7B followed instructions. One learned from sample answers, the other from [feedback on its own attempts](https://github.com/heliossoong/llm-sampling-coverage/blob/main/studies/part-ii.md). I trained both with a course framework and different budgets.

I gave both models four tries at each of 541 IFEval tasks. The second produced **20 more answers that followed every instruction**, yet solved **one fewer task** (417 versus 418).

### [HalfBlue, your AI photography coach](https://github.com/heliossoong/halfblue-photography-agent)

Our seven-person course team built HalfBlue to help photographers choose where and when to shoot based on the available light and gear. It [reviews a test shot](https://github.com/heliossoong/halfblue-photography-agent#the-team) and suggests what to change for the next one.

#### My contribution

I **led product design** and defined the photography rules and conversation flow. I also reviewed the interface and approved the release criteria.

### [Fact-Checking a RAG Index](https://github.com/heliossoong/synthetic-rag-index-audit)

Our course team tested whether checking individual claims improves a synthetic RAG index when a failed check replaces the entire passage.

Across two exploratory builds, grounded answers changed from 146/200 to 144/200. The reported 95% paired bootstrap interval was −6 to +4 percentage points.

The public repository includes retrieval checks and offline reproduction of the study tables.

#### My contribution

I was responsible for study design, execution controls, statistical analysis, and reporting. I kept both builds of each question together in the paired analysis. Codex assisted the team with code and analysis.

### [Bank Marketing Optimization](https://github.com/heliossoong/bank-marketing)

Which 1,200 of 8,000 potential depositors should a bank call? I simulated the campaign and tested five model families and [32 selection rules](https://github.com/heliossoong/bank-marketing#reproduce-the-decision) using nested cross-validation.

The ranking of likely depositors improved, but the estimated profit gain of $152.40 per campaign fell short of the $240 threshold for switching models. **The call list stayed the same.**
