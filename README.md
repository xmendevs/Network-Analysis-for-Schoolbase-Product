# Network Analysis Project Report

## Table of Contents
- [Abstract](#abstract)
- [1. Introduction](#1-introduction)
- [2. Dataset Description](#2-dataset-description)
- [3. Methods Used](#3-methods-used)
- [4. Key Network Metrics](#4-key-network-metrics)
- [5. Results](#5-results)
  - [RQ1: Network Structure](#rq1-what-is-the-structure-of-the-ego-facebook-network)
  - [RQ2: Influential Nodes](#rq2-which-nodes-are-the-most-influential-degree-betweenness-closeness-eigenvector)
  - [RQ3: Communities](#rq3-how-many-communities-exist-in-the-network-and-how-are-they-structured)
  - [RQ4: Clustering Coefficient](#rq4-what-is-the-clustering-coefficient-of-the-network)
  - [RQ5: Shortest Path & Diameter](#rq5-what-are-the-average-shortest-path-length-and-network-diameter)
  - [RQ6: Bottlenecks & Vulnerabilities](#rq6-are-there-bottlenecks-or-vulnerabilities-in-the-network)
- [6. Implications for Digitalizing Nigerian Schools](#6-implications-for-digitalizing-nigerian-schools)
- [7. Conclusion & Recommendation](#7-conclusion--recommendation)
- [8. Appendix / Deliverables](#8-appendix--deliverables)
- [9. References](#9-references)




---

## **ABSTRACT**
This project analyzes the structure and behavior of the **ego-Facebook social network**, a real dataset containing approximately **4,000 nodes** and **80,000 edges**. The aim is to understand the network’s connectivity, communities, influential individuals, and bottlenecks, then map these insights to **SchoolBase.Africa**—a digital solution intended to help Nigerian schools transition from manual processes to an efficient, fully digital workflow. Results show strong natural clusters, influential administrative-like roles, fast information pathways, and opportunities for workflow automation and improved inter-department collaboration.

---

## **1. INTRODUCTION**
Nigerian schools struggle with paper-based processes, fragmented communication, and dependency on single officers for critical operations. To understand how a digital system like **SchoolBase.Africa** would operate inside a real social environment, we examined the **ego-Facebook dataset**, which resembles how schools behave: communities, hubs, bottlenecks, and information flow patterns.

The study aims to answer:
- What the network structure looks like
- Who the key influencers are
- How many communities exist
- How tightly people are grouped
- How information flows
- Where bottlenecks could disrupt operations

---

## **2. DATASET DESCRIPTION**
The ego-Facebook dataset from Stanford SNAP includes:
- **4,039 nodes (individuals)**
- **88,234 edges (connections)**
- Multiple overlapping communities
- Natural influencers
- Dense collaboration patterns

The dataset is ideal for modeling school-like structures because it mirrors real-world communication behaviors.

---

## **3. METHODS USED**

### **• Centrality Analysis**
Measures used to identify influential roles:
- Degree Centrality
- Betweenness Centrality
- Closeness Centrality
- Eigenvector Centrality

### **• Louvain Community Detection**
Used to discover natural groups similar to school departments.

### **• Clustering Coefficient**
Evaluates how strongly connected friend groups are.

### **• Shortest Path Analysis**
Shows how fast information spreads.

### **• k-Core Decomposition**
Identifies the densest, most active sub-network.

### **• Bridge Node Identification**
Finds nodes acting as connectors between communities.

---

## **4. KEY NETWORK METRICS**
- **Density:** Low (normal for social networks)
- **Average Degree:** ~43.69
- **Median Degree:** ~32
- **Largest Connected Component:** 4,039 nodes

---

## **5. RESULTS**

### **RQ1: What is the structure of the ego-Facebook network?**
The network contains approximately **4,000 nodes** and **80,000 edges** with low density but high connectivity. The degree distribution is right-skewed—most users have few connections, while a few have many. Assortativity is slightly positive (**0.0635**), showing mild preference for connecting with similar-degree nodes.

**Implication:** Information can flow across the entire school, but communication may be uneven.

<img width="675" height="50" alt="image" src="https://github.com/user-attachments/assets/51a5093a-2a50-4b09-94c2-aa28ef73dc69" />


---

### **RQ2: Which nodes are the most influential (degree, betweenness, closeness, eigenvector)?**
Most influential nodes identified:
- **107** – highest degree & betweenness  
- **1684**  
- **1912** – top eigenvector centrality  
- **3437**  
- **0**  
- **2543**

**School interpretation:** These represent roles like Registrar, Exams Officer, Principal’s Office, and Department Heads.

**Chart Placeholder:**  
<img width="636" height="733" alt="image" src="https://github.com/user-attachments/assets/e178ffe6-cd9b-415d-9d4d-0e7bb72d0c1d" />
<img width="619" height="289" alt="image" src="https://github.com/user-attachments/assets/68e610ba-89ca-4c7e-a2c0-a351e5ec7ea3" />



---

### **RQ3: How many communities exist in the network, and how are they structured?**
Using Louvain:
- **15 communities** detected  
- Largest communities >500 members  
- Smallest <20 members  
- Strong modular structure  

These resemble departmental clusters or class arms.

<img width="171" height="292" alt="image" src="https://github.com/user-attachments/assets/74f6d93b-c3ab-4ec4-9d1a-72d7cd5b34c5" />
<img width="957" height="780" alt="image" src="https://github.com/user-attachments/assets/2a4a4b5a-d81c-4b7d-8787-ccb33b7d154f" />



---

### **RQ4: What is the clustering coefficient of the network?**
Results:
- **Average clustering coefficient:** 0.606  
- **Triangles:** 1,612,010  

**Meaning:** Users are part of tightly knit circles—ideal for collaborative digital tools like dashboards and group announcements.

<img width="685" height="472" alt="image" src="https://github.com/user-attachments/assets/803ca203-4ed0-4186-bf95-65079f47d703" />

---

### **RQ5: What are the average shortest path length and network diameter?**
- **Average shortest path:** 3.68  
- **Effective diameter:** 5  

**Meaning:** It takes only 3–4 steps for information to reach anyone—similar to paper documents moving across offices.

<img width="585" height="378" alt="image" src="https://github.com/user-attachments/assets/de40b3f5-26d1-48d6-8e68-5496b88b6d0e" />


---

### **RQ6: Are there bottlenecks or vulnerabilities in the network?**
Critical bottleneck nodes:
- 107  
- 1684  
- 1912  
- 1085  
- 3437  
- 0  

These are cross-community connectors. In schools, such roles are single points of failure (Registrar, Bursar, Exams). Digitalization reduces risk through automation and backup roles.

<img width="878" height="710" alt="image" src="https://github.com/user-attachments/assets/c81eee91-375f-4831-b4a3-92288c459864" />

<img width="665" height="469" alt="image" src="https://github.com/user-attachments/assets/cd9195e4-52d8-4e1e-935f-3986832639f9" />


---

## **6. IMPLICATIONS FOR DIGITALIZING NIGERIAN SCHOOLS**

### **A. Automate High-Centrality Roles**
Registrar, Exams & Records, and Admin offices have the biggest network influence.

### **B. Build Modular Systems Based on Community Structure**
Align SchoolBase.Africa modules with:
- Academics  
- Finance  
- Student Management  

### **C. Leverage High Clustering for Collaboration Tools**
Ideal for class dashboards, shared scheduling, and team workflows.

### **D. Streamline Approval Chains**
Target processes with 3–4 hops and reduce them digitally.

### **E. Add Redundancy for Bridge Roles**
Use role-based access, backup accounts, and automated workflows.

---

## **7. CONCLUSION & RECOMMENDATION**
- Begin rollout with the **max k-core users (k=115, 158 nodes)**.  
- Automate Registrar/Exams workflows first.  
- Build modular systems based on community clusters.  
- Use clustering insights to deploy group features.  
- Streamline approval paths exceeding 3–4 steps.  
- Create redundancy for bridge roles.  

---

## **8. APPENDIX / DELIVERABLES**
Delivered items include:
- All charts (**PNG**)  
- All computed metrics (**CSV**)  
- Centrality tables  
- Community visualizations  
- Shortest path summaries  
- Bridge node ranking tables  
- Extracted k-core subgraph  

---

## **9. REFERENCES**
- Leskovec, J., & McAuley, J. (2012). Learning to discover social circles in ego networks.  
- SNAP (2024). Facebook Ego Network Dataset.  
- NetworkX Developers (2023). NetworkX Documentation.  
