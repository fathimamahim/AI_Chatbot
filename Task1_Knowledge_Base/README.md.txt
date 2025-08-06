#Task 1: Dynamic Knowledge Base Chatbot

## Goal

Build a chatbot that dynamically updates its knowledge base over time by:
- Scraping text data from the web (e.g., Wikipedia)
- Converting it into vector embeddings using `sentence-transformers`
- Storing the embeddings in a FAISS vector database
- Retrieving relevant answers using semantic search


## Folder Structure
Task1_Knowledge_Base/
├── model.ipynb # Main code notebook
├── requirements.txt # All Python dependencies
├── vector_store/ # Saved FAISS index
│ └── faiss_index.index
├── scraped_data/ # Raw scraped data
│ └── data.txt
└── README.md # Project instructions

## How to Run the Project

Step 1: Install Requirements

pip install -r requirements.txt

OR

inside the notebook:
!pip install beautifulsoup4 requests faiss-cpu sentence-transformers

Step 2: Run model.ipynb
Run each cell step-by-step:

1.Scrape data from the web
2.Create text chunks
3.Generate embeddings
4.Save to FAISS index
5.Query using semantic search

Try a sample question:
search("What is artificial intelligence?", model, index, chunks)

## Libraries Used
1.beautifulsoup4 - Web scraping
2.requests - HTTP requests
3.sentence-transformers - For embedding generation
4.faiss-cpu - Vector database (similarity search)
5.numpy - Array operations

## Output
Scraped web data saved to scraped_data/data.txt
FAISS index stored in vector_store/faiss_index.index
Chatbot returns relevant answers to user queries

## Model Used
Embedding model: all-MiniLM-L6-v2 from sentence-transformers

## Sample Result
Query: What is artificial intelligence?

Response:
Result:
Artificial intelligence (AI) is the capability of computational systems to perform tasks typically ...

Result:
artificial intelligence, including computer vision, speech recognition, natural language processing, ...


Developed By
Fathima Mahim
Intern @ NULLCLASS
