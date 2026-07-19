# Hi, I'm Teoman 👋

CS graduate from **Sabancı University**, working as a Software Product Design Engineer at P.I. Works. I like building things end-to-end. Data, baseline, model, evaluation with actual numbers, and the interface on top.

📫 [teo123man@gmail.com](mailto:teo123man@gmail.com) · [LinkedIn](https://www.linkedin.com/in/teomanarabul/)

## What I've built

**📚 InfoGuide**: RAG question answering over corporate documents with cited sources (private repo, happy to walk through it). FastAPI backend with hybrid retrieval (FAISS + BM25, multi-query RRF), BGE-M3 embeddings, cross-encoder reranking, GPT-4o-mini generation. React chat frontend.
*My part:* the NotebookLM-style, multi-session chat interface with citations that jump to the exact page of the source document, and the FinanceBench retrieval evaluation - adapting the corpus into the pipeline's retrieval format (fixed-size overlapping chunking, rebuilt Chroma and BM25 indices), running top-k recall–precision analysis via SLURM on the university HPC cluster, and catching that previously reported results came from a different dataset than claimed.

**🧠 [fit-my-resume](https://github.com/eka026/fit-my-resume)**: resume-job matching with a Qwen2.5-7B student fine-tuned with QLoRA on DeepSeek teacher scores (team project).
*My part:* designed and built the baseline evaluation pipeline - BM25, Sentence-Transformer, and zero-shot Qwen baselines with Pearson/Spearman/MAE - so the fine-tuned model's gains (0.635 → 0.816 Pearson on the held-out test set) were measured against an honest reference point.

**🛒 [E-commerce bookstore](https://github.com/dmuratli/cs308-spring2025-group-project)**: full-stack web app (Django + React), 6-person team, CS308 Software Engineering.
*My part:* wishlist feature shipped with 13 unit tests, PDF invoice generation with email delivery, JWT auth integration, and connecting the React frontend to the Django backend.

**🧭 [IndoorQRGuide](https://github.com/teo123man/IndoorQRGuide)**: browser-based indoor navigation using printed QR codes as position markers (CS449 HCI project). React + TypeScript + Vite. Shortest-path routing over a node graph. No GPS and no app install needed.

**♟️ [N-Queens Solver](https://github.com/teo123man/N-Queens-Problem-Solver)**: generalized N-Queens in C++ with iterative, stack-based backtracking and a custom template stack (no recursion). This was my Data Structures course load.

## Tools I use

`Python` · `SQL (Oracle · Postgres · ClickHouse)` · `C++` · `TypeScript` · `PyTorch` · `HuggingFace` · `React` · `Django` · `Git`
