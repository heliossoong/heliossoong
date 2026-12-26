## 👋 Hi, I'm Elio

I'm currently pursuing an MSc in Data Science at The Chinese University of Hong Kong, Shenzhen, where I've studied machine learning, natural language processing, data mining, optimization, and generative AI. I earned my BEcon at Huazhong University of Science and Technology. I was admitted to the Honors Class and later received both the Merit Student distinction and a scholarship for academic excellence.

My interests lie at the intersection of decision science and AI. Drawing on my background in mathematical economics and data science, I’m particularly interested in designing and evaluating AI systems that help people make better decisions under uncertainty. During my internship at CUHK-Shenzhen’s AI Decision Making Lab, I worked on FrontMind, focusing on RAG agent evaluation and user experience.

What draws me to both data science and economics is how people make decisions and how AI can help. I worked on [FrontMind](https://www.frontmind.cn/) during my internship at CUHK-Shenzhen's AI Decision Making Lab.

🌏 Photography is my way of seeing the world.<br>
📸 I keep a [visual diary of my journeys](https://heliossoong.github.io/photosophy/en/), from the first blush on Mount Fuji 🗻 unto the last glow upon the Mediterranean 🌊.

## 🛠️ Selected projects

### [Language Model Sampling Coverage](https://github.com/heliossoong/llm-sampling-coverage)

I trained two Qwen3-1.7B LoRA adapters with a course framework and compared supervised fine-tuning with on-policy distillation.

On IFEval, distillation yielded 1,487 passing responses versus 1,467 for supervised fine-tuning, from 2,164 draws per adapter. Across four draws per prompt, it covered 417 of 541 prompts versus 418. The two training configurations used different budgets.

The repository includes offline table checks and separate studies on checkpoint selection and GRPO rewards.

### [HalfBlue](https://github.com/heliossoong/halfblue-photography-agent) - AI Photography Agent

Our seven-person course team built a photography coach that plans shoots around light and gear and suggests what to change after a trial shot.
The repository includes two scripted sessions you can replay offline in Streamlit.

#### My contribution

I led product decisions and defined the photography rules and conversation flow. I limited trial feedback to two adjustments a photographer could try on the next frame.
Codex assisted with the interface, tests, and replay adaptation.

### [Bank Marketing Prediction and Profit Optimization](https://github.com/heliossoong/bank-marketing)

I engineered features from contact history and compared five model families to predict term deposit subscriptions. I used nested cross-validation to evaluate 32 targeting rules for a $24,000 campaign and checked for data leakage at the time of customer selection.

Mean ROC AUC rose from 0.80276 to 0.80397, but the estimated profit gain fell short of the threshold for switching models. All 26,246 out-of-fold contact decisions stayed the same.

You can recalculate estimated profit offline without customer records. AI assisted with implementation, review, and the replay.

### [Synthetic RAG Index Audit](https://github.com/heliossoong/synthetic-rag-index-audit)

Our course team tested whether checking individual claims improves a synthetic RAG index when a failed check replaces the entire passage.

Across two exploratory builds, grounded answers changed from 146/200 to 144/200. The reported 95% paired bootstrap interval was −6 to +4 percentage points.

The public repository includes retrieval checks and offline reproduction of the study tables.

#### My contribution

I was responsible for study design, execution controls, statistical analysis, and reporting. I kept both builds of each question together in the paired analysis. Codex assisted the team with code and analysis.
