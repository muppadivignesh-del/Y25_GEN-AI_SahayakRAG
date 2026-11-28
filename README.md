# Y25_GEN-AI_SahayakRAG
# SahayakRAG

SahayakRAG is a Grounded Multilingual AI Operations Assistant for MSMEs. It helps small and medium businesses find information from their own documents using a simple chat interface.

Users can upload business documents such as invoices, purchase orders, HR policies, product details, standard operating procedures, and compliance files. After that, they can ask questions in English or their preferred Indian language. SahayakRAG searches the relevant information from the uploaded documents and provides a clear answer with the source reference.

The project uses Retrieval Augmented Generation, also known as RAG. This means the AI does not depend only on general knowledge. It first retrieves information from the company documents and then generates an answer using that information. This makes the answers more accurate, useful, and trustworthy.

## Features

- Upload and search business documents
- Ask questions in simple natural language
- Get answers from uploaded company documents
- Support for multiple Indian languages
- Source-based answers for better trust
- Reduce time spent searching for information
- Simple chat interface for non-technical users
- Useful for business owners, employees, and support teams

## How It Works

SahayakRAG works in the following way.

First, the user uploads business documents to the system. The documents are read and divided into smaller parts called chunks. Each chunk is converted into a vector embedding and stored in a vector database.

When a user asks a question, the system converts the question into a vector and searches the vector database. It retrieves the most relevant document chunks. These chunks are then sent to a Large Language Model, which creates a final answer using only the retrieved information.

Finally, the answer is displayed to the user along with the document source. This helps the user verify where the information came from.

## Technologies Used

- Python
- Streamlit or Flask for the web interface
- LangChain for the RAG workflow
- OpenAI API or an open-source Large Language Model
- Sentence Transformers or OpenAI Embeddings
- FAISS, Chroma, or Pinecone vector database
- PyPDF2 or pdfplumber for reading PDF documents
- HTML and CSS for frontend design

## Installation

Follow these steps to run the project on your system.

1. Install Python on your computer.
2. Clone this repository.
3. Open the project folder in VS Code or any code editor.
4. Create a virtual environment.
5. Install the required Python packages.
6. Add your API key in the environment file.
7. Run the Streamlit application.
8. Open the local URL in your browser.

Example commands:

git clone [https://github.com/muppadivignesh-del/Y25_GEN-AI_SahayakRAG]

cd SahayakRAG

python -m venv venv

venv\Scripts\activate

pip install -r requirements.txt

streamlit run app.py

## Usage

1. Open the SahayakRAG web application.
2. Upload your business documents.
3. Wait until the documents are processed and stored.
4. Type your question in the chat box.
5. Select your preferred language if language selection is available.
6. Click on the submit button.
7. Read the answer and check the source reference.

## Example

Question: What is the return policy for damaged products?

Answer: Damaged products must be reported within seven days of delivery. After checking the product, a replacement or refund will be processed.

Source: Return Policy Document, Page 3

## Applications

SahayakRAG can be used in many areas of an MSME.

It helps businesses quickly search and find information from invoices, contracts, policies, and reports.

It can also support customers by answering questions about products, prices, delivery status, and return policies. For employees, it provides information about leave rules, salary process, attendance, and company policies.

In inventory management, SahayakRAG helps users find stock details, supplier information, purchase orders, and reorder details. It also supports sales teams with product information, pricing, quotations, and customer details.

The assistant can help find GST, tax, license, safety, and legal compliance information. It also helps new employees understand company processes and standard operating procedures.

In addition, SahayakRAG allows users to communicate in their preferred regional language and helps MSME owners find government schemes, subsidies, and eligibility details.

## Advantages

SahayakRAG saves time by helping users find information quickly. It reduces manual document searching and provides answers from trusted company documents.

It supports multilingual users and reduces dependence on English-only software. It also helps employees get quick answers, improves customer support, and makes AI easy to use for non-technical users.

## Limitations

The accuracy of the answers depends on the quality of the uploaded documents. Documents should be updated regularly to keep the information correct.

The system may not answer a question if the required information is not available in the uploaded documents. Large documents may require more storage and processing time. Proper data privacy and access control are also required for confidential business documents.

## Future Scope

In the future, SahayakRAG can support more Indian languages, voice-based questions, and WhatsApp integration. It can also support Excel files, scanned documents, images, and audio files.

Other future improvements include role-based access for owners, managers, and employees, automatic document updates, analytics for frequently asked questions, and offline support using local language models.

## Conclusion

SahayakRAG makes Generative AI practical for MSMEs. It turns scattered business documents into an intelligent, multilingual, and reliable knowledge assistant.

By using SahayakRAG, businesses can save time, find information faster, improve employee productivity, and make better business decisions.
