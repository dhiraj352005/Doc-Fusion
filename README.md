# 📄 Doc Fusion
Doc Fusion is an automated multi-document summarization tool that processes PDFs and LaTeX files using AI models. It enables efficient information extraction and querying from large text sources. Powered by Google AI Gemini API, Pandoc, and Milvus vector database.

## Preview
<img width="1599" height="825" alt="image" src="https://github.com/user-attachments/assets/26984c9a-5134-48e0-b0e5-44527dbb4462" />



<img width="1600" height="812" alt="image" src="https://github.com/user-attachments/assets/7a6a1824-abd4-4e30-97c3-2a871dda713d" />


<img width="1597" height="815" alt="image" src="https://github.com/user-attachments/assets/1781dcae-7d1f-48d3-a1b2-5d85791b8e88" />


<img width="1583" height="805" alt="image" src="https://github.com/user-attachments/assets/92240024-5007-4f53-9514-92a7c2087e23" />





## 🚀 Features
📚 Multi-PDF summarization with automation.py
🔍 Searchable knowledge base using vector embeddings
🧠 Integration with Gemini API from Google AI Studio
📄 Output in PDF & LaTeX format
🌐 Streamlit web app interface
## 🧰 Installation & Setup
### 🔧 Local Python Setup
python -m venv myenv .\myenv\Scripts\Activate # Windows source myenv/bin/activate # macOS/Linux

pip install -r requirements.txt

python parse.py python newparse.py

Milvus Setup with Docker
docker compose up -d

1. Connect to Milvus
from pymilvus import MilvusClient, utility, connections

client = MilvusClient(uri="http://localhost:19530", token="root:Milvus")

2. Create a test collection
client.create_collection("test", dimension=5)

3. List collections
client.list_collections()

4. Drop collection
utility.drop_collection("test")

## Running the Project
Summarize documents:
python automation.py dump .\data\demo.pdf output

### Search a query:
python automation.py search "keyword"

### Run Streamlit UI:
python app.py streamlit run app.py

## 📦 Requirements
Python 3.10+
Pandoc (Install from pandoc.org)
Google AI Studio Gemini API Key
Docker + Docker Compose
Milvus Vector Database
MikTex
Llama parse
