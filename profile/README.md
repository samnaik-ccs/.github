# Sam Naik | CCS Projects

End-to-end data projects covering ingestion, transformation, data modeling, streaming, reporting, machine learning and generative AI on Azure, AWS, Microsoft Fabric, Power BI and Streamlit.

## Projects

| Project | What it does | Built with | In the repo |
|---|---|---|---|
| [PDF RAG Q&A Assistant](https://github.com/samnaik-ccs/PDF-RAG-QA-Assistant) · [Live demo](https://pdf-rag--question-answer.streamlit.app/) | Answers questions from an uploaded PDF, cites page numbers, and refuses questions the PDF doesn't cover | LangChain, Qdrant, Hugging Face, Groq, Streamlit | App, notebook |
| [Simple RAG with Gemini](https://github.com/samnaik-ccs/Simple-RAG-LangChain-Gemini) | Step-by-step notebook that answers only from a PDF and explains each RAG design choice | LangChain, Gemini, FAISS | Notebook |
| [Hospital Data Pipeline](https://github.com/samnaik-ccs/data-engineering-fabric-hospital-pipeline) | Loads synthetic hospital data incrementally into a star schema, including a 30-day readmission flag | Microsoft Fabric, PySpark, Delta Lake | Notebooks, scripts |
| [Real-Time Stock Streaming](https://github.com/samnaik-ccs/data-engineering-kafka-stock-streaming) | Streams simulated stock prices to S3 and makes them queryable with SQL within seconds | Kafka, EC2, S3, Glue, Athena | Notebooks |
| [Tokyo Olympics Pipeline](https://github.com/samnaik-ccs/data-engineering-tokyo-olympics-azure) | Cleans and validates raw Olympics data and serves it through serverless SQL | Azure Databricks, Synapse, ADLS Gen2 | Notebook, SQL |
| [Azure Sales Pipeline](https://github.com/samnaik-ccs/data-engineering-azure-sales-pipeline) | Builds a sales star schema with seven automated data quality checks | Databricks, Delta Lake, Synapse | Design and key code |
| [Multi-Source Ingestion](https://github.com/samnaik-ccs/data-engineering-adf-multi-source-ingestion) | Brings CSV, Parquet, JSON, REST API and SQL Server data into one data lake | Azure Data Factory, ADLS Gen2 | Design and validation |
| [AdventureWorks Sales Report](https://github.com/samnaik-ccs/power-bi-adventureworks-sales-report) | Explains what drives revenue, margin and year-over-year growth | Power BI, DAX, Power Query | Data model, DAX, insights |
| [Insurance Premium Estimator](https://github.com/samnaik-ccs/Insurance-Premium-Estimator-APP) · [Live demo](https://insurance-premium-estimator-app-by-sam.streamlit.app/) | Estimates annual medical charges from a person's profile and shows how the model performs | scikit-learn, pandas, Streamlit | App, dataset |
| [Newsgroup Text Classifier](https://github.com/samnaik-ccs/News-Group-Classifier) · [Live demo](https://newsgroup-classifier-by-sam.streamlit.app/) | Sorts text into four topics and compares word counts with TF-IDF | scikit-learn, Streamlit | App |

All projects use public, sample or synthetic data.

## Skills covered

- **Pipelines:** batch, incremental and streaming loads
- **Modeling:** medallion architecture, star schemas, surrogate keys
- **Data quality:** row-count reconciliation, duplicate and orphan-key checks
- **Reporting:** DAX, time intelligence, interactive dashboards
- **Machine learning:** regression, text classification, deployed Streamlit apps
- **Generative AI:** retrieval-augmented generation (RAG), vector search, guardrails

---

Maintained by **Sam Naik** · [GitHub profile](https://github.com/Sam5796)
