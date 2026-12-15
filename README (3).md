# Single-Cell Drug Perturbation Prediction & LLM Mechanistic Interpreter

A multimodal computational biology pipeline that predicts whole-cell transcriptomic shifts ($\Delta$ expression across 2,000 highly variable genes) for **unseen small-molecule drugs** using **ChemBERTa** molecular embeddings, then translates predicted gene signatures into plain-English mechanism-of-action reports via **Enrichr (Reactome)** and **Gemini**.

## Why This Project?
Traditional computational pharmacology focuses on isolated protein-ligand docking. Living cells respond to drugs as dynamic systems, activating stress responses, feedback loops, and survival pathways. This pipeline models **whole-cell transcriptional shifts** directly from chemical structure and baseline cell state.

## Architecture
1. **Low-RAM Single-Cell Preprocessing:** Streams the McFarland et al. (2020) MIX-Seq dataset (`149,346` drug-treated & control cells) in disk-backed chunks, pseudobulks by `(cell_line, drug)` ($n \ge 30$ cells), removes mitochondrial (`MT-*`) and ribosomal (`RPL*`/`RPS*`) technical artifacts, and selects the top 2,000 variable genes.
2. **Multimodal Perturbation Model:** Concatenates baseline control expression (`2,000`-dim) with pretrained **ChemBERTa** SMILES embeddings (`768`-dim) into a PyTorch MLP predicting $\Delta \mathbf{x} = \mu_{\text{treated}} - \mu_{\text{control}}$.
3. **Strict Drug-Split Generalization:** Trains on 10 drugs and evaluates on 2 completely held-out drugs (**Bortezomib** and **Trametinib**).
4. **Automated Biological Reasoning:** Maps predicted top differentially expressed genes to enriched **Reactome** pathways via `gseapy` (Enrichr API) and synthesizes a structured Mechanism-of-Action & Resistance report using `gemini-3.5-flash`.

## Unseen-Drug Benchmark Results (Clean 2,000 HVGs)

| Held-Out Drug | ChemBERTa + MLP (Mean Pearson *r*) | Mean-Shift Baseline (Mean Pearson *r*) | Lift Over Baseline |
| :--- | :---: | :---: | :---: |
| **Bortezomib** | `0.2781` | `0.3388` | `-0.0607` |
| **Trametinib** | `0.1685` | `0.3093` | `-0.1408` |

![Bortezomib Unseen Prediction](bortezomib_prediction_scatter.png)

## Tech Stack
- **Single-Cell & Bioinformatics:** `pertpy`, `scanpy`, `anndata`, `gseapy` (Enrichr / Reactome)
- **ML & Cheminformatics:** `PyTorch`, `transformers` (`seyonec/PubChem10M_SMILES_BPE_450k`), `RDKit`, `PubChem REST API`
- **LLM Reasoning:** `google-genai` (`gemini-3.5-flash`)

## Future Directions
- Scale chemical diversity from 12 drugs (`MIX-Seq`) to ~188 compounds (`sci-Plex3`) to improve zero-shot target specificity.
- Replace baseline expression vectors with pretrained single-cell foundation model embeddings (`scGPT` / `Geneformer`).
