#  Distributed File System Comparison (GFS vs DHT)

Comparative study of centralized (GFS) and decentralized (DHT) systems using simulation.

---
##  Project Overview

This project simulates and compares two distributed storage architectures:

- **Centralized (GFS)** → uses a master server for coordination  
- **Decentralized (DHT)** → uses peer-to-peer nodes with hash-based routing  

###  Goal
Analyze key system properties:
- Latency  
- Throughput  
- Concurrency  
- Fault Tolerance  
- Scalability  

---

##  Technologies Used

- Python  
- NumPy  
- Matplotlib  
- Threading (for concurrency simulation)

---

##  System Models

###  GFS (Centralized)
- Master node manages metadata  
- Chunk servers store data
- - Queue-based request handling → bottleneck under load  


### DHT (Decentralized)
- No central server
- Hash-based routing:
- Node = Hash(Key) mod N
- Parallel request handling
- Better scalability


### Throughput Formula
Throughput = Total Requests / Total Time


--- Key Results

| Metric       | GFS        | DHT        | Improvement     |
|--------------|------------|------------|-----------------|
| Latency      | 0.61 sec   | 0.52 sec   | ↓ Lower         |
| Recovery     | 2.68 sec   | 0.56 sec   | ~65% faster     |
| Concurrency  | 0.424 sec  | 0.044 sec  | ~90% faster     |
| Throughput   | 471 req/s  | 4592 req/s | ~10× higher     |
| Scalability  | Poor       | Strong     | ↑ Better        |
---

##  Insights

- DHT reduces latency by eliminating central coordination  
- Faster recovery due to distributed redundancy  
- Handles concurrent requests efficiently via parallel processing  
- Achieves significantly higher throughput  
- Scales better under increasing load  

---

##  Monte Carlo Simulation

Multiple randomized runs were used to:
- Ensure stability of results  
- Reduce randomness bias  
- Provide statistically reliable outcomes  

---

##  How to Run

1. Open the notebook in Google Colab or Jupyter  
2. Run all cells  
3. View:
 - Graphs  
 - Performance comparison  
 - Final results  

---

##  Conclusion

This project demonstrates how architectural design impacts system performance.  
It highlights the limitations of centralized systems under heavy load and shows how decentralized approaches improve scalability, fault tolerance, and efficiency — which are critical in modern distributed systems like cloud storage, peer-to-peer networks, and blockchain systems.
---

##  Author

Kishore Kumar
 
