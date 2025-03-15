# 🛠 Getting Started with NeuroNews

Welcome to **NeuroNews** – an AI-powered ETL pipeline for collecting, analyzing, and visualizing political and technology news in real time. This guide will help you set up the project, run the pipeline, and start exploring insights.

---

## 📌 Prerequisites
Before you begin, ensure you have the following:
- **Python 3.8+** installed
- **AWS account** with IAM permissions for S3, Lambda, Redshift, Neptune, and API Gateway
- **Terraform** (for infrastructure deployment)
- **Docker** (optional for local execution)
- **Git** for cloning the repository
- **VS Code/PyCharm** (recommended for development)

### Required Python Packages
Install dependencies using pip:
```bash
pip install -r requirements.txt
```

---

## 🚀 Installation & Setup

### 1️⃣ Clone the Repository
```bash
git clone https://github.com/Ikey168/NeuroNews.git
cd NeuroNews
```

### 2️⃣ Set Up Environment Variables
Create a `.env` file in the root directory:
```env
AWS_ACCESS_KEY_ID=your_aws_access_key
AWS_SECRET_ACCESS_KEY=your_aws_secret_key
DATABASE_URL=your_redshift_connection_string
```

Export environment variables (Linux/Mac):
```bash
export $(cat .env | xargs)
```

For Windows (PowerShell):
```powershell
$env:AWS_ACCESS_KEY_ID="your_aws_access_key"
$env:AWS_SECRET_ACCESS_KEY="your_aws_secret_key"
```

### 3️⃣ Deploy Infrastructure (AWS)
Use Terraform to provision AWS services:
```bash
cd deployment/terraform
terraform init
terraform apply
```

This will set up **S3, Redshift, Neptune, Lambda, and API Gateway**.

### 4️⃣ Run Web Scrapers
Execute the scrapers to collect news articles:
```bash
python src/scraper/scraper.py --source cnn
```
Scraped data is stored in **AWS S3**.

### 5️⃣ Process Data with NLP
Run the NLP pipeline for entity extraction and sentiment analysis:
```bash
python src/nlp/nlp_processor.py
```
Processed data is stored in **AWS Redshift & Neptune**.

### 6️⃣ Start API Server
Run the FastAPI server locally:
```bash
uvicorn src.api.app:app --host 0.0.0.0 --port 8000
```
API will be accessible at: `http://localhost:8000/docs`

### 7️⃣ Query Data from the Knowledge Graph
Use the API to query entity relationships:
```bash
curl -X GET "http://localhost:8000/related_entities?entity=Google"
```

---

## Next Steps
- Explore **[[API Documentation](https://github.com/Ikey168/NeuroNews/wiki/API-Documentation)](https://github.com/Ikey168/NeuroNews/wiki/API-Documentation)**.
- Visualize insights with **[[Dashboards & Reports](https://github.com/Ikey168/NeuroNews/wiki/Usage)](https://github.com/Ikey168/NeuroNews/wiki/Usage)**.
- Contribute by **[[submitting issues or pull requests](https://github.com/Ikey168/NeuroNews/wiki/Contributing)](https://github.com/Ikey168/NeuroNews/wiki/Contributing)**.
