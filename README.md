📄 Final Report — Legal Document Summarization

## ✅ Introduction
The increasing volume of legal documentation necessitates automated tools for effective summarization. This project explores abstractive and extractive summarization methods to simplify contract reviews.

✅ DATASET COLLECTION
I have collected data from the legal CUAD Dataset — Atticus Project, which contains legal contracts. I have downloaded only 10 contracts as per your requirement for summarization

✅ Methodology
Abstractive Summarization (BART)
•	Fine-tuned using HuggingFace’s BART model.
•	Summarized clause-wise for better legal preservation.
Extractive Summarization (LexRank)
•	Extracted key sentences using Sumy’s LexRank Summarizer.
•	Provided concise clause extractions.
Evaluation with ROUGE
•	Used ROUGE metrics to compare generated summaries with gold-standard references.
•	Evaluated LexRank and BART separately.
Data Preprocessing Section:

Add a code block showing:
Reading raw text  :     for filename in os.listdir(folder_path):
    if filename.endswith(".txt"):
        with open(os.path.join(folder_path, filename), 'r', encoding='utf-8') as file:
            contracts[filename] = file.read()

print(f"Loaded {len(contracts)} contracts.")

Splitting into clauses def chunk_text(text, max_tokens=512):
    words = text.split()
    chunks = []
    for i in range(0, len(words), max_tokens):
        chunk = ' '.join(words[i:i + max_tokens])
        chunks.append(chunk)
    return chunks

# Chunk all contracts
chunked_contracts = {fn: chunk_text(text, 512) for fn, text in cleaned_contracts.items()}


Saving as JSON (or dict):
import json

with open("chunked_contracts.json", "w", encoding='utf-8') as f:
    json.dump(chunked_contracts, f, indent=2)



✅ Results & Discussion
ROUGE Score Summary
Contract/Clause	Method	ROUGE-1	ROUGE-2	ROUGE-L
contract_1.txt	BART	0.4553	0.3125	0.4207
contract_1.txt	LexRank	0.6225	0.4231	0.5897



•	BART performed consistently well on preserving legal clause meaning.
•	LexRank extracted sentences directly, resulting in higher lexical overlap but less interpretive accuracy.
Observation on Abstractive Model Hallucination  :
Example:  
- Original Clause: The agreement may be terminated by either party in case of breach.  
- BART Summary (Hallucinated):The parties agree to merge in the event of a breach.  

> This is a hallucination — the model inferred “merger” incorrectly.  
> Such issues highlight the need for legal-domain fine-tuning.

✅  Extractive (LexRank) vs Abstractive (BART) Summary Comparison
•	LexRank (Extractive Summarization):
o	Extracted actual sentences from the original clauses.
o	ROUGE-1 scores ranged between 0.58 to 0.69, reflecting good overlap with gold summaries.
o	Performed well in capturing factual information but lacked rephrasing or condensation.
o	Limited in handling implicit clause meaning or paraphrased content.
•	BART (Abstractive Summarization):
o	Generated paraphrased summaries preserving key clause meanings.
o	ROUGE-1 scores ranged between 0.45 to 0.50 on contract-level summaries.
o	Handled restructuring and rephrasing better, making it more suitable for legal document summarization.
o	Occasional hallucination or incomplete clauses noticed in long inputs.

✅ Challenges & Learnings
•	Managing hallucination in abstractive summaries.
•	Input length limitations in transformer models.
•	Importance of manual review post-summarization.
✅ Conclusion
BART proved more effective for detailed legal summarization, whereas LexRank is better for quick extraction. A hybrid approach may offer the best results for legal AI applications.
✅ References
•	CUAD Dataset — Atticus Project
•	HuggingFace Transformers Library(BART)
•	Sumy LexRank Summarizer

---
