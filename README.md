## 👋 Hi, I'm Elio

I'm currently pursuing an **MSc in Data Science** at [The Chinese University of Hong Kong, Shenzhen](https://www.cuhk.edu.cn/en?utm_source=chatgpt.com), where I've studied machine learning, natural language processing, data mining, optimization, and generative AI. I earned my BEcon at [Huazhong University of Science and Technology](https://english.hust.edu.cn/?utm_source=chatgpt.com). I was admitted to the Honors Class and later received both the Merit Student distinction and a scholarship for academic excellence.

My background in mathematical economics and data science has led me to the intersection of **decision science and AI**. I’m particularly interested in designing and evaluating AI systems that help people make better decisions under uncertainty. During my internship at CUHK-Shenzhen’s AI Decision Making Lab, I worked on [FrontMind](https://www.frontmind.cn/), focusing on **RAG agent evaluation and user experience**.

*🌏 Photography is my way of seeing the world.<br>
📸 I keep a [visual diary](https://heliossoong.github.io/photosophy/en/) of my journeys, from the first blush on Mount Fuji 🗻 unto the last glow upon the Mediterranean 🌊.*

## 🛠️ Selected projects

### [Testing how well AI follows instructions](https://github.com/heliossoong/llm-sampling-coverage)

I used a course framework to train two versions of Qwen3-1.7B on different budgets. One studied sample answers. The other learned from [feedback on its own attempts](https://github.com/heliossoong/llm-sampling-coverage/blob/main/studies/part-ii.md).

I gave both models four tries at each of 541 IFEval tasks. The second produced **20 more answers that followed every instruction**, yet solved **one fewer task** (417 versus 418).

### [HalfBlue, your AI photography coach](https://github.com/heliossoong/halfblue-photography-agent)

Our seven-person course team built a photography coach that plans shoots around light and gear and suggests what to change after a trial shot.
The repository includes two scripted sessions you can replay offline in Streamlit.

#### My contribution

I led product decisions and defined the photography rules and conversation flow. I limited trial feedback to two adjustments a photographer could try on the next frame.
Codex assisted with the interface, tests, and replay adaptation.

### [Synthetic RAG Index Audit](https://github.com/heliossoong/synthetic-rag-index-audit)

Our course team tested whether checking individual claims improves a synthetic RAG index when a failed check replaces the entire passage.

Across two exploratory builds, grounded answers changed from 146/200 to 144/200. The reported 95% paired bootstrap interval was −6 to +4 percentage points.

The public repository includes retrieval checks and offline reproduction of the study tables.

#### My contribution

I was responsible for study design, execution controls, statistical analysis, and reporting. I kept both builds of each question together in the paired analysis. Codex assisted the team with code and analysis.

### [Who gets a call from the bank?](https://github.com/heliossoong/bank-marketing)

In my simulation, a bank could afford to call 1,200 of 8,000 potential depositors. I tested five model families and [32 selection rules](https://github.com/heliossoong/bank-marketing#reproduce-the-decision) using nested cross-validation.

The ranking of likely depositors improved, but the estimated profit gain of $152.40 per campaign fell short of the $240 threshold for switching models. **The call list stayed the same.**
