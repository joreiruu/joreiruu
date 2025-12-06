# Hi there, I'm Joriel! 👋
### Junior Backend Developer | Cloud Engineer

I specialize in building production-ready cloud infrastructure, bridging the gap between **Serverless Agility** and **Traditional Cloud Reliability**.

---

## 🏗️ Featured System Design
**Project:** Cloud-Native E-Commerce API
*This architecture demonstrates a hybrid-cloud deployment connecting Dockerized Node.js services to a managed RDS database.*

```mermaid
graph TD
    User((User)) -->|HTTP/3000| Firewall[AWS Security Group]
    Firewall -->|Allow| EC2[EC2 Server<br>Node.js + Docker]
    EC2 -->|SSL/5432| RDS[(AWS RDS<br>PostgreSQL)]
    GitHub[GitHub Repo] -->|Action| CI_CD{CI/CD Pipeline}
    CI_CD -->|SSH Deploy| EC2
```

[**View Source Code & Documentation**](https://github.com/joreiruu/cloud-shop-api)

---

## 🛠️ Technical Projects

### ☁️ [Cloud-Native E-Commerce API](https://github.com/joreiruu/cloud-shop-api)
**Stack:** AWS EC2, Docker, PostgreSQL, Node.js, GitHub Actions
> A production-ready inventory system featuring ACID-compliant transactions and zero-downtime CI/CD deployments.
> * **Design Challenge:** Migrated from local storage to managed AWS RDS to ensure data persistence during server restarts.

### ⚡ [Serverless Trust Monitor](https://github.com/joreiruu/aws-trust-monitor)
**Stack:** AWS Lambda, DynamoDB, SNS, PHP
> An automated website health monitor that triggers self-healing alerts via EventBridge.
> * **Design Challenge:** Architected an event-driven workflow to decouple monitoring logic from alerting logic.

### 🛡️ [Serverless Incident Reporter](https://github.com/joreiruu/serverless-incident-reporter)
**Stack:** AWS Lambda, API Gateway, DynamoDB
> A secure ticketing API handling sensitive user data with strict validation policies.

---

## 🔧 Core Tech Stack
* **Languages:** JavaScript (Node.js), PHP, Python, SQL
* **Cloud (AWS):** EC2, RDS, Lambda, DynamoDB, S3, IAM
* **DevOps:** Docker, GitHub Actions, CI/CD, Linux (Ubuntu)
* **Tools:** Git, Postman, VS Code

---
*Open to Junior Backend & Cloud Engineering roles.*
