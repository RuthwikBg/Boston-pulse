# Boston Pulse: Subreddit Sentiment Analysis Platform

Boston Pulse is a comprehensive data platform that automatically captures and analyzes conversations from the r/boston subreddit to measure the city's public sentiment. The project transforms unstructured social media discussions into clean, visual insights through a complete data engineering pipeline.

## 🏗️ Project Architecture

```
boston_pulse/
├── terraform/           # AWS infrastructure as code
│   └── main.tf         # S3 buckets, IAM roles, and policies
├── scripts/            # Core data processing scripts
│   ├── scraper.py      # Reddit data collection
│   └── nlp_processor.py # PySpark NLP analysis
├── airflow/            # Data pipeline orchestration
│   └── dags/
│       └── boston_pulse_dag.py # Daily pipeline DAG
└── dashboard/          # Data visualization
    └── app.py          # Streamlit dashboard
```

## 🚀 Quick Start

### Prerequisites

- Python 3.8+
- AWS Account with appropriate permissions
- Reddit API credentials
- Apache Airflow (for orchestration)
- Terraform (for infrastructure)

### 1. Infrastructure Setup

First, deploy the AWS infrastructure using Terraform:

```bash
cd terraform
terraform init
terraform plan
terraform apply
```

This will create:
- Two S3 buckets (raw data and processed data)
- IAM role for AWS Glue jobs
- Necessary permissions and policies

### 2. Environment Setup

Install required Python packages:

```bash
pip install -r requirements.txt
```

Create a `requirements.txt` file with:

```
praw>=7.7.0
pandas>=1.5.0
pyspark>=3.4.0
spacy>=3.5.0
streamlit>=1.25.0
plotly>=5.15.0
boto3>=1.26.0
apache-airflow>=2.6.0
apache-airflow-providers-amazon>=8.0.0
```

### 3. Configuration

#### Reddit API Setup
1. Go to https://www.reddit.com/prefs/apps
2. Create a new app (select "script")
3. Note your `client_id` and `client_secret`
4. Update `scripts/scraper.py` with your credentials

#### AWS Configuration
1. Configure AWS credentials (`aws configure`)
2. Update the following files with your specific values:
   - `airflow/dags/boston_pulse_dag.py`: AWS connection ID, bucket names, Glue job name
   - `dashboard/app.py`: S3 bucket name for processed data

## 📊 Data Pipeline

### 1. Data Collection (`scripts/scraper.py`)
- Fetches top 50 "hot" posts from r/boston
- Extracts post titles, scores, URLs, and top 10 comments
- Saves data as CSV format

### 2. NLP Processing (`scripts/nlp_processor.py`)
- Uses PySpark for distributed processing
- Applies spaCy for sentiment analysis and entity extraction
- Outputs processed data in Parquet format

### 3. Orchestration (`airflow/dags/boston_pulse_dag.py`)
- Daily scheduled pipeline
- Automates scraping and processing
- Handles data movement between S3 buckets

### 4. Visualization (`dashboard/app.py`)
- Interactive Streamlit dashboard
- Real-time sentiment analysis
- Entity frequency analysis
- Time series trends

## 🔧 Usage

### Running the Scraper Locally

```bash
cd scripts
python scraper.py
```

### Running the NLP Processor

```bash
cd scripts
python nlp_processor.py --input s3://your-bucket/raw-data.csv --output s3://your-bucket/processed-data/
```

### Running the Dashboard

```bash
cd dashboard
streamlit run app.py
```

### Deploying the Airflow DAG

1. Copy `airflow/dags/boston_pulse_dag.py` to your Airflow DAGs folder
2. Configure the Airflow connection for AWS
3. Update the configuration variables in the DAG
4. Enable the DAG in the Airflow UI

## 📈 Dashboard Features

The Streamlit dashboard provides:

- **Real-time Metrics**: Total records, average sentiment, positive/negative content percentages
- **Data Preview**: Sample of processed posts and comments
- **Sentiment Distribution**: Histogram showing sentiment score distribution
- **Entity Analysis**: Most common named entities (places, organizations, people)
- **Time Series**: Daily sentiment trends over time
- **Top Posts**: Highest engagement posts with sentiment scores

## 🔒 Security Considerations

- Store sensitive credentials in environment variables or AWS Secrets Manager
- Use IAM roles with minimal required permissions
- Enable S3 bucket encryption
- Consider VPC endpoints for S3 access
- Implement proper logging and monitoring

## 🛠️ Customization

### Adding New Data Sources
1. Create a new scraper in `scripts/`
2. Update the Airflow DAG to include the new source
3. Modify the NLP processor to handle new data formats

### Extending NLP Analysis
1. Enhance the `analyze_text()` function in `nlp_processor.py`
2. Add new sentiment models or entity recognition
3. Update the dashboard to display new metrics

### Scaling the Pipeline
- Increase Spark executor memory for larger datasets
- Add more Airflow workers for parallel processing
- Implement data partitioning strategies
- Consider using AWS EMR for heavy processing

## 🐛 Troubleshooting

### Common Issues

1. **Reddit API Rate Limits**: Implement exponential backoff in scraper
2. **S3 Access Denied**: Verify IAM roles and bucket policies
3. **Glue Job Failures**: Check Spark logs and memory configuration
4. **Dashboard Loading Issues**: Verify S3 bucket permissions and data format

### Logging

All components include comprehensive logging:
- Scraper: Logs scraping progress and errors
- NLP Processor: Logs processing statistics and Spark metrics
- Airflow DAG: Logs task execution and data transfer
- Dashboard: Logs data loading and visualization errors

## 📚 Learning Resources

- [Reddit API Documentation](https://praw.readthedocs.io/)
- [PySpark Documentation](https://spark.apache.org/docs/latest/api/python/)
- [spaCy Documentation](https://spacy.io/usage)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Apache Airflow Documentation](https://airflow.apache.org/docs/)
- [Terraform AWS Provider](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Reddit community for providing the data
- Open source contributors for the libraries used
- Boston community for inspiration

---

**Note**: This is a learning project. For production use, consider additional security measures, error handling, and scalability optimizations.
