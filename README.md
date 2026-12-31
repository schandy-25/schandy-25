![Sandra Kettidathil Chandy — Software Engineering and Applied AI](./skills-wave.svg)

**I build software that helps engineers find the cause of a failure.** At Staples, that meant connecting scattered logs and traces. At Indiana University, I study a related question in machine learning — when can we trust a model’s answer?

**M.S. in Data Science** · Indiana University Bloomington · Available full-time in **May 2027**

[Portfolio](https://schandy-25.github.io/)  ·  [Résumé](https://schandy-25.github.io/Sandra_Chandy_Resume.pdf)  ·  [LinkedIn](https://www.linkedin.com/in/sandra-k-chandy-799486287/)  ·  [Email](mailto:sandrakettidathilchandy@gmail.com)

## Technical skills

|  | Area | Languages, tools and methods |
| :---: | :--- | :--- |
| <img src="./motion/backend.svg" width="36" alt="" align="middle"> | **Backend engineering** | Java, Kotlin, Python, REST APIs, GraphQL |
| <img src="./motion/ai.svg" width="36" alt="" align="middle"> | **Applied AI** | Retrieval-augmented generation (RAG), LangChain, tool calling, MCP |
| <img src="./motion/ml.svg" width="36" alt="" align="middle"> | **Machine learning** | PyTorch, scikit-learn, Transformers, YOLOv8, DINOv2 |
| <img src="./motion/data.svg" width="36" alt="" align="middle"> | **Data and evaluation** | SQL, PostgreSQL, Snowflake, pandas, NumPy, A/B testing |
| <img src="./motion/monitor.svg" width="36" alt="" align="middle"> | **Infrastructure and monitoring** | AWS, Docker, Linux, Git, Datadog, Grafana, Splunk |

## Engineering in practice

![Staples — runbook search time fell from 27 to 3 minutes and investigation time fell 73%. IBS Software for Expedia — page loads were 32% faster.](./motion/results.svg)

| Workflow | What changed |
| :---: | :--- |
| <img src="./motion/trace.svg" width="136" alt="" align="middle"> | **Finding the right runbook · Staples**<br>I filtered telemetry before retrieving runbooks. That cut input tokens by **56%** while keeping human review and failure reporting in the workflow. |
| <img src="./motion/parallel.svg" width="136" alt="" align="middle"> | **Speeding up page loads · IBS Software for Expedia**<br>I ran GraphQL requests in parallel and removed redundant Java and Kotlin service calls. I also used PostgreSQL and Snowflake to analyze A/B tests that guided launch and rollback decisions. |
| <img src="./motion/compare.svg" width="136" alt="" align="middle"> | **Comparing language models · NLP evaluation**<br>I used the same Python test harness for two Qwen models across five NLP tasks, varying the number of examples from **0 to 64**. [Explore the code](https://github.com/schandy-25/metacognition_LLM) |

## Questions I’ve explored

<details>
<summary><strong>How do you keep one outage from creating duplicate tickets?</strong></summary>

At Staples, I checked incoming Zabbix events against existing ServiceNow references before creating an incident. I handled missing fields, resolved events and API failures separately. The workflow automated **93% of ticket creation and routing**.

</details>

<details>
<summary><strong>Can a graph help flag unusual medical claims?</strong></summary>

I represented patients and providers as two groups of nodes, then used GraphSAGE embeddings and Isolation Forest to rank providers. Among the highest-risk 10% on the test set, precision rose from **8.3% to 16.7%** compared with a tabular Isolation Forest baseline.

[See the graph analysis](https://github.com/schandy-25/Medical-Claim-Fraud-Detection)

</details>

<details>
<summary><strong>How can a vision model recognize toys near a child’s hands?</strong></summary>

At Indiana University’s Cognitive Development Lab, I used DINOv2 embeddings to compare objects near the hands with examples from **24 toy classes**. I saved predictions frame by frame so individual matches could be inspected.

</details>

---

**Working on AI infrastructure, backend systems or model evaluation?** [Let’s talk](mailto:sandrakettidathilchandy@gmail.com) · [Browse my repositories](https://github.com/schandy-25?tab=repositories)
