# Chatbot RAG UNM Mini

Tugas Pertemuan 14 - Sistem Temu Kembali Informasi.

## Fitur
- 20 dokumen UNM (contoh), chunking 400 kata + overlap 50 kata
- Retrieval: BM25 + Dense (Sentence-Transformers, Chroma) -> RRF -> filter metadata tahun -> Cross-Encoder rerank
- Prompt anti-halusinasi (hanya dari konteks, menolak bila tidak ada, sumber di akhir jawaban)
- Generation memakai LLM (gpt-4o-mini) lewat OpenAI API
- Evaluasi: Context Precision, Context Recall, Faithfulness, Answer Relevance (manual) dan MRR

## Cara menjalankan
1. `pip install -r requirements.txt`
2. Atur API key: `set OPENAI_API_KEY=sk-...` (Windows) atau `export OPENAI_API_KEY=sk-...` (Mac/Linux)
3. Buka `Tugas_Pertemuan_14_RAG_UNM.ipynb` di VS Code lalu Run All.

## Struktur
- `data/` korpus dan pertanyaan, `hasil/` keluaran evaluasi.
