### **📖 NeuroNews Usage Guide**  

🚀 **NeuroNews** is an **AI-powered ETL pipeline** designed to **scrape, analyze, and visualize** political and technology news. This guide walks you through **running the scrapers, processing NLP tasks, querying insights, and generating dashboards & reports**.

---

## **📌 Prerequisites**
Before using NeuroNews, ensure you have the following installed:

- **Python 3.8+**
- **AWS CLI** (Configured with valid IAM credentials)
- **Docker** (For local testing and containerized deployment)
- **Terraform** (For infrastructure provisioning)

Install required Python dependencies:
```bash
pip install -r requirements.txt
```

---

## **🛠 Running the Scrapers**
NeuroNews scrapes articles from multiple news sources using **Scrapy, Playwright, and Selenium**.

### **1️⃣ Run the Scraper Locally**
```bash
python src/scraper/main_scraper.py
```
- Scraped articles are stored in **AWS S3 (`/raw_articles/`)**.
- Metadata (title, URL, publication date) is indexed in **DynamoDB**.

### **2️⃣ Run the Scraper in AWS Lambda**
Deploy the scraper to AWS:
```bash
bash deployment/deploy_scraper.sh
```
- Scraper runs **on a schedule** using **AWS EventBridge**.
- Logs are available in **AWS CloudWatch**.

✅ **Output:** Scraped news articles stored in S3.

---

## **📡 Processing NLP Insights**
NeuroNews extracts **sentiment, named entities, and summaries** using AI models.

### **1️⃣ Run Named Entity Recognition (NER)**
```bash
python src/nlp/entity_extraction.py
```
- Extracts **People, Organizations, Technologies, Policies**.
- Stores structured entity data in **AWS Redshift**.

### **2️⃣ Run Sentiment Analysis**
```bash
python src/nlp/sentiment_analysis.py
```
- Classifies articles as **Positive, Neutral, or Negative**.
- Saves sentiment scores in **AWS Redshift**.

### **3️⃣ Run AI-Powered Summarization**
```bash
python src/nlp/summarization.py
```
- Generates **short, medium, and long summaries**.
- Stores summaries in **AWS Redshift**.

✅ **Output:** Structured news insights stored in Redshift.

---

## **🚀 Detecting Events & Trends**
NeuroNews clusters related articles into **emerging events** using **BERT + k-Means**.

### **Run Event Detection**
```bash
python src/event_detection/event_cluster.py
```
- Detects **trending political & tech events**.
- Stores event clusters in **AWS Redshift**.

### **Run AI-Generated Event Summarization**
```bash
python src/event_detection/event_summary.py
```
- Generates AI-powered event summaries.
- Enables **historical event analysis**.

✅ **Output:** Events & summaries available via API.

---

## **📂 Querying the Knowledge Graph**
NeuroNews links **entities, topics, and historical relationships** in **AWS Neptune**.

### **1️⃣ Run the Graph Builder**
```bash
python src/knowledge_graph/graph_builder.py
```
- Inserts named entities into **AWS Neptune**.
- Establishes **relationships between topics & events**.

### **2️⃣ Query the Knowledge Graph**
```bash
python src/knowledge_graph/query_graph.py --entity "Elon Musk"
```
- Retrieves **related entities & historical context**.
- Supports **SPARQL & Gremlin queries**.

✅ **Output:** Relationship data available via API.

---

## **📡 Accessing News Insights via API**
NeuroNews exposes **REST APIs** for querying news sentiment, trends, and historical insights.

### **1️⃣ Start the API Server**
```bash
uvicorn src/api/app:app --host 0.0.0.0 --port 8000
```
- Runs **FastAPI-based API** locally.
- Available at `http://localhost:8000/docs` (Swagger UI).

### **2️⃣ Query News Sentiment**
```bash
curl -X GET "http://localhost:8000/news_sentiment?topic=AI"
```
✅ **Output:**
```json
{
  "topic": "AI",
  "sentiment": "Positive",
  "confidence": 0.92
}
```

### **3️⃣ Query Related Entities**
```bash
curl -X GET "http://localhost:8000/related_entities?entity=Tesla"
```
✅ **Output:** List of **related people, policies, and events**.

---

## **📊 Visualizing Insights with Dashboards**
NeuroNews provides **interactive dashboards** using **AWS QuickSight & Streamlit**.

### **1️⃣ Run the Streamlit Dashboard**
```bash
streamlit run src/dashboards/main.py
```
- Displays **real-time news trends & sentiment charts**.
- Supports **custom filters & entity searches**.

### **2️⃣ Open AWS QuickSight Dashboard**
- Log into **AWS QuickSight**.
- Open the **NeuroNews Dashboard**.
- View **sentiment trends, event timelines, and knowledge graph visualizations**.

✅ **Output:** Interactive news analytics.

---

## **📑 Generating Reports**
NeuroNews allows users to **export insights as PDF & CSV reports**.

### **1️⃣ Generate a Custom Report**
```bash
python src/reports/generate_report.py --topic "Cybersecurity" --period "last_30_days"
```
- Saves report in `/reports/` folder.
- Formats **news trends, events, and sentiment shifts**.

### **2️⃣ Schedule Weekly Report Delivery**
```bash
bash deployment/deploy_report_scheduler.sh
```
- Sends **weekly/monthly PDF reports via AWS SES**.

✅ **Output:** Automated news reports.

---

## **📡 Deploying to AWS**
NeuroNews runs on **AWS cloud services**.

### **1️⃣ Deploy API & Scrapers to AWS**
```bash
bash deployment/deploy_api.sh
```
- Deploys **FastAPI** to **AWS Lambda + API Gateway**.
- Deploys **scrapers to AWS Lambda**.

### **2️⃣ Deploy Knowledge Graph**
```bash
terraform apply
```
- Provisions **AWS Neptune, Redshift, and S3**.

✅ **Output:** Fully deployed system.

---

## **🔍 Debugging & Troubleshooting**
### **1️⃣ Check AWS CloudWatch Logs**
```bash
aws logs tail /aws/lambda/neuronews-scraper --follow
```
- Monitors **scraper errors & execution time**.

### **2️⃣ Check API Logs**
```bash
docker logs api_container
```
- Monitors **API request errors**.

### **3️⃣ Check Database Queries**
```bash
aws redshift-data execute-statement --sql "SELECT * FROM news_articles LIMIT 10"
```
- Retrieves **latest stored news**.

---

## **📅 Upcoming Features**
🚀 **Future Enhancements:**
- 🔹 **Voice-Activated News Summaries (Alexa & Google Assistant)**
- 🔹 **AI-Powered Bias Detection & Fact-Checking**
- 🔹 **Predictive Analytics for Future Trends**
- 🔹 **Blockchain-Based News Verification**

📖 **See full roadmap:** **[[[Roadmap](https://github.com/your-username/neuronews/wiki/Roadmap)](https://github.com/your-username/neuronews/wiki/Roadmap)]**
