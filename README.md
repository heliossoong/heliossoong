## 👋 Hi, I'm Elio

I'm currently pursuing an **MSc in Data Science** at [The Chinese University of Hong Kong, Shenzhen](https://www.cuhk.edu.cn/en?utm_source=chatgpt.com). I earned my BEcon at [Huazhong University of Science and Technology](https://english.hust.edu.cn/?utm_source=chatgpt.com). I was admitted to the Honors Class and later received both the Merit Student distinction and a scholarship for academic excellence.

My background in mathematical economics and data science has led me to the intersection of **decision science and AI**. I’m particularly interested in designing and evaluating AI systems that help people make better decisions under uncertainty. During my internship at CUHK-Shenzhen’s AI Decision Making Lab, I worked on [FrontMind](https://www.frontmind.cn/), focusing on **RAG agent evaluation and user experience**.

🌏 Photography is my way of seeing the world.<br>
📸 I keep a visual diary of my journeys, from the first blush on Mount Fuji 🗻 unto the last glow upon the Mediterranean 🌊.<br>
[Take the route →](https://heliossoong.github.io/photosophy/)

## 🛠️ Selected projects

### [	LLM Instruction Following](https://github.com/heliossoong/llm-sampling-coverage)

I tested how well two versions of Qwen3-1.7B followed instructions. One learned from sample answers, the other from [feedback on its own attempts](https://github.com/heliossoong/llm-sampling-coverage/blob/main/studies/part-ii.md). I trained both with a course framework and different budgets.

I gave both models four tries at each of 541 IFEval tasks. The second produced **20 more answers that followed every instruction**, yet solved **one fewer task** (417 versus 418).

### [HalfBlue – AI Photo Coach](https://github.com/heliossoong/halfblue-photography-agent)

HalfBlue plans a shoot around the picture you want, the local forecast and the gear you have. It uses plain language so even beginners can agree on what to try before the light changes. [Feedback on a test shot](https://github.com/heliossoong/halfblue-photography-agent#the-team) can guide a quick adjustment or explain why it works and what to practice next.

#### My contribution
I **led our seven-person team** in building HalfBlue with Python, Streamlit and PostgreSQL. Drawing on my experience as a photographer, I set product priorities and defined the photography rules and conversation flow behind our two Dify workflows for shoot planning and photo review. I also helped improve mobile usability and system performance.

### [Fact-Checking a RAG Index](https://github.com/heliossoong/synthetic-rag-index-audit)

Our team tested whether fact-checking a search index improved a chatbot’s answers about Python. If one claim failed, we replaced the entire AI summary with the source text. [In our audit](https://github.com/heliossoong/synthetic-rag-index-audit#key-findings), **three supported claims disappeared. All three unsupported claims survived.**

#### My contribution

I was responsible for study design, execution controls, and statistical analysis. I kept both builds of each question together in the paired analysis. Codex assisted the team with code and analysis.

### [Bank Marketing Optimization](https://github.com/heliossoong/bank-marketing)

Which 1,200 of 8,000 potential depositors should a bank call? I simulated the campaign and tested five model families and [32 selection rules](https://github.com/heliossoong/bank-marketing#reproduce-the-decision) using nested cross-validation.

The ranking of likely depositors improved, but the estimated profit gain of $152.40 per campaign fell short of the $240 threshold for switching models. **The call list stayed the same.**
