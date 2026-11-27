[![Linkedin Badge](https://img.shields.io/badge/-abhishek242004-blue?style=flat-square&logo=Linkedin&logoColor=white&link=https://www.linkedin.com/in/abhishek242004/)](https://www.linkedin.com/in/abhishek242004/) [![Gmail Badge](https://img.shields.io/badge/-sahu24abhishek-D14836?style=flat-square&logo=Gmail&logoColor=white&link=mailto:sahu24abhishek@gmail.com)](mailto:sahu24abhishek@gmail.com)

### Works

**Open Source**

1. **[Formal Conjectures](https://github.com/google-deepmind/formal-conjectures)**: Google DeepMind project, 1 merged PR.
   * **Key Contributions:**
     * Added a [Lean alias for the Herzog–Schönheim conjecture](https://github.com/google-deepmind/formal-conjectures/pull/2164), reusing the original statement with `type_of%`.

2. **[skpro](https://github.com/sktime/skpro)**: sktime project, 1 merged PR.
   * **Key Contributions:**
     * [Replaced an `assert` with a proper `TypeError`](https://github.com/sktime/skpro/pull/739) in the `head` and `tail` methods.


**Internships**

1. **BIT Mesra**: Research Intern on RAG-MoLE. Co-developed a Discovery–Retrieval–Composition pipeline with Qwen2.5-3B-Instruct and LoRA for tool retrieval across 47,075 API endpoints.

**Personal**

1. **[Agentic vs. Classical RAG](https://github.com/abhi2oo4/agentic-vs-classical-rag)**: Compares both approaches on **798 HotpotQA questions**.
   * Built a **LangGraph** agent that retrieves, reasons and re-retrieves for up to **3 hops**, alongside a single-pass baseline.
   * Served Qwen2.5 with **vLLM** and built dense retrieval using **BGE-M3** and **FAISS**.
   * The agentic loop improved supporting-title recall from **0.876 to 0.896** but showed no detectable gain in answer quality, at about **5.4× the latency** and **4.7× the tokens**.

2. **[LLM Prompt Sensitivity Tester](https://github.com/abhi2oo4/llm-prompt-sensitivity-tester)**: Pilot study of how prompt design affects LLM responses.
   * Compared **5 prompting strategies**: direct, chain-of-thought, instruction-based, few-shot and role-based.
   * Evaluated **275 responses** across 55 GSM8K and MMLU questions with a modular pipeline and structured logging.
   * Extracted answers differed across prompts on **20 of 55** questions, while the largest accuracy gain over direct prompting was **inconclusive** at this sample size.

3. **[NeuronLab](https://github.com/abhi2oo4/NeuronLab)**: Deep learning framework built from scratch with **NumPy**.
   * Built a PyTorch-style `Sequential` API with **backpropagation** and the **SGD and Adam** optimizers.
   * Added diagnostics for gradient norms, update-to-weight ratios and loss curves to flag **vanishing gradients and divergence**.
   * Created example classifiers for **XOR, Two Moons and handwritten digits**.
