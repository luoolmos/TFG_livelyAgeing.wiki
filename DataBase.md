** 1. The features to have into account: **
* Real.time information.
* Big amount of data.
* Big number of insertions.
*

---

**2. Database Options Evaluated**

### 2.1. InfluxDB
**Advantages:**
- Optimized for time-series data with high ingestion rates.
- Excellent for real-time analytics and monitoring.
- Automatic retention and downsampling of historical data.

**Disadvantages:**
- Limited support for complex relational data and queries.
- Query language is less familiar compared to SQL.
- Requires separate solutions for relational data handling.

### 2.2. TimescaleDB
**Advantages:**
- Built as an extension of PostgreSQL, supporting full SQL for complex queries.
- Optimized for time-series data with hypertables.
- Supports data retention and compression policies.
- Ideal for mixed workloads (time-series and relational data).
- Strong support for analytics and aggregations.

**Disadvantages:**
- Slightly higher complexity in managing large-scale deployments.
- Manual tuning may be required for large data volumes.

### 2.3. MongoDB
**Advantages:**
- Flexible schema design, ideal for evolving data structures.
- Highly scalable and easy to manage in cloud environments.
- Simple to start and iterate with rapidly changing datasets.

**Disadvantages:**
- Not optimized for time-series data analytics.
- Less efficient for handling complex aggregations on large datasets.
- Requires custom handling for data retention and lifecycle management.

### 2.4. PostgreSQL (Standard)
**Advantages:**
- Powerful relational database with strong SQL support.
- Reliable and widely adopted with robust community support.

**Disadvantages:**
- Not optimized for high-ingestion time-series data.
- Requires additional design considerations for handling large volumes of historical data.

---

**3. Chosen Solution: TimescaleDB**

After a thorough evaluation, **TimescaleDB** was selected for the following reasons:
- **Time-Series Optimization:** Its hypertable feature is ideal for managing time-series data like heart rate, sleep patterns, and activity logs efficiently.
- **SQL Familiarity:** Being an extension of PostgreSQL, it supports standard SQL, making it easier to perform complex queries and aggregations.
- **Mixed Workload Support:** It accommodates both time-series and relational data, reducing the need for multiple database systems.
- **Retention and Compression:** Built-in policies simplify data lifecycle management, ensuring efficient storage usage over time.
- **Scalability and Flexibility:** Capable of scaling as the dataset grows while maintaining query performance.

---

**4. Deployment Considerations**
- **AWS Deployment:** TimescaleDB can be deployed on AWS using EC2, Timescale Cloud (managed service), or Kubernetes (EKS).
- **Cost Efficiency:** The open-source version is free to use, with optional upgrades for advanced features.
- **Optimization:** Compression and retention policies will be utilized to optimize storage and performance.

---

This report provides a comprehensive overview of the decision-making process and outlines why TimescaleDB is the optimal solution for the given data management needs.

