

# AWS Well-Architected & Cloud Adoption Framework Assessment

## Overview

This repository contains my solution for the lab titled **“Design and Evaluate an AWS Solution Using the Well-Architected and Cloud Adoption Frameworks.”**
The goal of this lab was to evaluate an existing on-premises two-tier web application and redesign it on AWS using AWS best practices, while also assessing organizational readiness for cloud adoption.

---

## My Approach

I approached this lab in a structured way, following the tasks provided and aligning each step with AWS frameworks.

### **Step 1: Review of the Existing Architecture**

I started by understanding the current on-premises setup, which consisted of a frontend web server and a backend database hosted on local servers. I identified the core components of the workload and analyzed the risks, such as single points of failure, lack of high availability, no automated backups, limited security controls, and manual scaling. This helped me understand why migrating to AWS would add value.

---

### **Step 2: AWS Well-Architected Framework Evaluation**

Next, I evaluated the workload using the **five pillars of the AWS Well-Architected Framework**:
Operational Excellence, Security, Reliability, Performance Efficiency, and Cost Optimization.

For each pillar, I identified:

* One strength of the current or proposed setup
* One key weakness or gap
* An improvement recommendation supported by a specific AWS service

I summarized this analysis in a table to clearly show how each AWS service helps improve the architecture.

---

### **Step 3: Cloud Adoption Framework (CAF) Analysis**

I then applied the **AWS Cloud Adoption Framework** to assess organizational readiness across the six perspectives: Business, People, Governance, Platform, Security, and Operations.
For each perspective, I analyzed the current state and identified key actions needed to support a successful migration. This step emphasized that cloud adoption is not only a technical change, but also an organizational and operational transformation.

---

### **Step 4: Improved Architecture Design**

Based on the findings from WAF and CAF, I designed an improved AWS architecture. The design uses managed AWS services such as Route 53, Application Load Balancer, EC2 Auto Scaling, Amazon RDS (Multi-AZ), and Amazon S3, all deployed within a VPC.
This architecture improves availability, security, scalability, performance, and cost efficiency, while aligning with AWS best practices.

---

## Repository Contents

* **aws_waf_caf_assessment.md / PDF** – Full lab report including WAF table, CAF summaries, and reflection
* **Architecture Diagram** – Visual representation of the proposed AWS architecture
* **README.md** – Explanation of my approach and methodology

---

## Tools & Services Used

* AWS Well-Architected Framework

* AWS Cloud Adoption Framework

* draw.io (diagrams.net) for architecture diagram

* Markdown / PDF for documentation

## Reflection

This lab helped me understand how cloud architecture decisions go beyond just choosing services. Using AWS frameworks made it easier to evaluate workloads systematically and design solutions that align with both technical and business requirements.


