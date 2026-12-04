**AI Customer Support Assistant 🤖**

An AI-powered customer support assistant built using Google Gemini API and Prompt Engineering.

The system accepts customer and product details along with a customer query, analyzes the query, identifies the issue category, and generates a professional customer-support response in structured JSON format.

**🚀 Features**

- AI-powered customer support using Gemini
- Prompt engineering for customer query handling
- Automatic issue classification
- Professional AI-generated responses
- Query summarization
- Structured JSON output
- Customer and product information included in the response
- API key protected using environment variables
- JSON response saved as a file

**🧠 Issue Categories**

The assistant can classify customer queries into categories such as:

- Product Issue
- Technical Issue
- Payment Issue
- Delivery Issue
- Refund Request
- Account Issue
- Complaint
- General Query
- Other

🛠️ Technologies Used

- Python
- Google Gemini API
- Generative AI
- Prompt Engineering
- JSON
- Jupyter Notebook
- python-dotenv

**📂 Project Structure**
```text
AI-Customer-Support-Assistant/
│
├── AI_Customer_support_assistant.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── sample_output.json
```
**⚙️ How It Works**

1. Enter the customer name.
2. Enter the product name.
3. Enter the customer's query.
4. The prompt sends the information to the Gemini model.
5. Gemini analyzes and categorizes the query.
6. Gemini generates a professional support response.
7. The result is returned in JSON format.
8. The JSON response can be saved for further use.

**📄 Example**

Customer Query

Mobile is not charging

**AI Response**

{
    "assistant_message": "I'm sorry to hear that your mobile is not charging. Please check the charging cable, adapter, power source, and charging port. If the issue continues, please contact support for further assistance.",
    "customer_name": "Alex",
    "product_name": "Mobile",
    "customer_query": "Mobile is not charging",
    "issue_category": "Technical Issue",
    "query_summary": "Mobile device fails to charge."
}

**🔐 API Key Security**

The Gemini API key is stored using an environment variable and is not hard-coded in the source code.

The ".env" file is excluded from GitHub using ".gitignore".

**▶️ Installation**

Install the required packages:

pip install -r requirements.txt

Create a ".env" file in the project directory:

GEMINI_API_KEY=your_api_key_here

Then open:

AI_Customer_support_assistant.ipynb

and run the notebook cells.

## 📸 Project Demo

![AI Customer Support Assistant Demo](./project_demo.png)

## 🔄 Project Workflow

![AI Customer Support Assistant Workflow](./project_workflow.png)

**🎯 Learning Outcomes**

This project demonstrates practical implementation of:

- Generative AI
- Large Language Models
- Prompt Engineering
- API integration
- JSON structured output
- Environment variable management
- AI-based customer query classification

**🔮 Future Improvements**

- Add a Streamlit web interface
- Add conversation history
- Store customer queries in a database
- Add multilingual customer support
- Add sentiment analysis
- Deploy the application as a web service

**👩‍💻 Author**

Divya Sagar Patil
.
