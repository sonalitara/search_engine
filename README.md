This was a semester long project meant to introduce us to the ins and outs of building search engines. 
Working with Microsoft’s MS-MARCO passage ranking dataset, we parsed the 8.8 million passages and used them to create a compressed inverted index, and built a memory / I/O efficient query processor to take in a user’s query and provide the top ten results using the BM25 ranking function. 
We then created a dense vector retrieval (HNSW) search engine using Python’s faiss library, and compared the results of BM25 and HNSW using TREC Deep Learning passage ranking evaluation from 2019 and 2020. 
Inspired by Cho and Nogueira’s paper on document expansion by query prediction, we decided to compare the results of BM25 and HNSW with a document expanded dataset.
We used Meta’s Llama 3.2 and Ollama to generate a variety of expanded datasets, and did further comparison and analysis with the results.


Post project note: we didn’t know that if you don’t specify the inner product for creating an index in faiss, it defaults to Euclidean distance, which does not align with how our embeddings were trained/scored (dot product). 
This resulted in an altered HNSW performance. 
