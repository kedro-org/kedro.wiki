Original issue: https://github.com/kedro-org/kedro/issues/3933

## Data versioning ([Miro Board](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593273996059&cot=14))

### Why "data versioning" is important?

Data versioning is the practice of tracking and managing changes to datasets over time. This includes capturing versions of data as it evolves, enabling reproducibility, rollback capabilities, and auditability. Data versioning is crucial for maintaining data integrity and ensuring that data pipelines and machine learning models are reproducible and reliable.

### Feature Comparison Matrix
![image](https://github.com/kedro-org/kedro/assets/57324395/6e8dc9d0-e9cc-470e-b20b-8d0832cbd067)

### **1. Delta Lake**
[Click here to see Data Lake's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594200080081&cot=14)

Delta Lake, by Databricks, is an open-source storage that enables building a Lakehouse architecture on top of data lakes. It is designed to provide ACID (Atomicity, Consistency, Isolation, Durability) transactions, scalable metadata handling, and unified streaming and batch data processing. Delta Lake is built on top of Apache Spark and enhances the capabilities of data lakes by addressing common challenges like data reliability and consistency.

**Strengths**
1. **ACID Transactions**: Delta Lake provides strong consistency guarantees through ACID transactions, ensuring data integrity and reliability.
2. **Unified Batch and Streaming Processing**: Delta Lake supports both batch and streaming data processing in a unified manner.
3. **Time Travel**: Delta Lake's time travel feature allows users to query historical versions of data.
4. **Schema Enforcement and Evolution**: Delta Lake enforces schemas at write time and supports schema evolution, allowing changes to the schema without breaking existing queries.
5. **Scalability and Performance**: Delta Lake optimizes storage and querying through techniques like data compaction and Z-Ordering.
6. **Integration with Spark**: Built on top of Apache Spark, Delta Lake integrates seamlessly with the Spark ecosystem, enabling powerful data processing capabilities.
7. **Rich Ecosystem and Enterprise Support backed by Databricks**

**Weaknesses**
1. **Limited Direct Support for Unstructured Data**: Delta Lake is primarily designed for structured and semi-structured data.
2. **Complexity in Setup and Management**: Setting up and managing Delta Lake can be complex, particularly for teams not familiar with Spark.
3. **Tight Coupling with Apache Spark**: Delta Lake is heavily dependent on Apache Spark for its operations.

### **2. DVC**
[Click here to see DVC's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594200080081&cot=14)

DVC, or Data Version Control, is an open-source tool specifically designed for data science and machine learning projects. It combines the version control power of Git with functionalities tailored for large datasets, allowing users to track data changes, collaborate efficiently, and ensure project reproducibility by referencing specific data versions. Imagine DVC as a special organizer for your data science projects. Just like how Git keeps track of changes you make to your code, DVC keeps track of changes you make to your data. DVC is your “Git for data”!

**Strengths**
1. **Integration with Git**: DVC seamlessly integrates with Git, leveraging familiar version control workflows for managing datasets and models. This integration makes it easy for teams already using Git to adopt DVC without significant changes to their workflow.
2. **Efficient Large File Management**: DVC efficiently handles large files by storing them in remote storage backends and only keeping metadata in the Git repository. This avoids bloating the Git repository and ensures efficient data management.
3. **Reproducibility**: DVC's pipeline management and experiment tracking features ensure that data workflows are reproducible. Users can recreate specific experiment runs by tracking versions of data, models, and code.
4. **Flexible Remote Storage**: DVC supports various remote storage options, including AWS S3, Google Cloud Storage, Azure Blob Storage, and more. This flexibility allows users to choose storage solutions that best fit their needs.
5. **Experiment Management**: DVC's experiment management capabilities, including checkpointing and comparing experiment runs, provide a robust framework for tracking and optimizing machine learning experiments.
6. **Open Source and Community Support**: DVC is open source, with an active community contributing to its development and providing support. This ensures continuous improvement and a wealth of shared knowledge and resources.

**Weaknesses**
1. **CLI Focused**: DVC introduces new concepts and CLI commands that users need to learn, which can be a barrier for those not familiar with command-line tools or version control systems.
2. **Limited Scalability for Very Large Datasets**: Managing very large projects with complex data pipelines can become cumbersome with DVC, as it requires careful organization and management of DVC files and configurations.
3. **Limited Native UI**: While DVC provides a powerful CLI, its native graphical user interface (UI) options are limited. Users often rely on third-party tools or custom-built interfaces for visualization and management.
4. **Dependency on Git**: DVC's strong dependency on Git means that it might not be suitable for environments where Git is not the primary version control system, or where users are not familiar with Git workflows.
5. **Complexity of Collaborative Configurations**: Collaboration with others requires multiple configurations such as setting up remote storage, defining roles, and providing access to each contributor, which can be frustrating and time-consuming.
6. **Inefficient Data Addition Process**: Adding new data to the storage requires pulling the existing data, then calculating the new hash before pushing back the whole data.
7. **Lack of Relational Database Features**: DVC lacks crucial relational database features, making it an unsuitable choice for those familiar with relational databases.

### **3. Apache Hudi**
[Click here to see Hudi's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594200080081&cot=14)

Apache Hudi (Hadoop Upserts Deletes and Incrementals) is an open-source data management framework that helps manage large datasets stored in data lakes. It brings core warehouse and database functionality directly to a data lake. Hudi is designed to provide efficient data ingestion, storage, and query capabilities with strong support for incremental data processing. It enables data engineers to build near real-time data pipelines with support for transactions, indexing, and upserts (updates and inserts).

**Strengths**
1. Efficient Incremental Processing: Hudi excels at incremental data processing, allowing for efficient upserts (updates and inserts) and deletes.
2. ACID Transactions: Hudi supports ACID transactions, ensuring data consistency and reliability.
3. Real-Time Data Ingestion: Hudi is designed to support near real-time data ingestion and processing, making it suitable for streaming data applications.
4. Time Travel and Historical Queries: Hudi supports time travel queries, allowing users to access historical versions of data efficiently.
5. Schema Evolution: Supports schema evolution, allowing for changes to the schema without significant overhead.
6. Integration with Big Data Ecosystem: Hudi integrates seamlessly with Apache Spark, Apache Hive, Presto, and other big data tools.

**Weaknesses**
1. Complexity in Setup and Management: Hudi can be complex to set up and manage, particularly for teams not familiar with the Hadoop ecosystem.
2. Limited Support for Unstructured Data: Hudi is primarily focused on structured and semi-structured data.
3. Performance Overhead: Managing frequent updates and maintaining indexes can introduce performance overhead.
4. Maturity and Ecosystem: While rapidly maturing, Hudi’s ecosystem may not be as mature as some traditional data management tools.

### **4. Apache Iceberg**
[Click here to see Iceberg's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594200080081&cot=14)

Apache Iceberg is an open-source table format for managing large-scale datasets in data lakes, designed for petabyte-scale data. It ensures data consistency, integrity, and performance, and works efficiently with big data processing engines like Apache Spark, Apache Flink, and Apache Hive. Iceberg combines the reliability and simplicity of SQL tables with high performance, enabling multiple engines to safely work with the same tables simultaneously.

**Strengths**
1. **Schema and Partition Evolution**: Supports non-disruptive schema changes and partition evolution, allowing tables to adapt to changing requirements without data rewriting.
2. **Snapshot Isolation and Time Travel**: Offers robust snapshot isolation, enabling time travel to query historical versions of data.
3. **Hidden Partitioning**: Abstracts partitioning details from users, simplifying query writing while ensuring efficient data access.
4. **Integration with Multiple Big Data Engines**: Supports integration with Apache Spark, Flink, Hive, and other big data processing engines.
5. **Atomic Operations**: Ensures atomicity for operations like appends, deletes, and updates, providing strong consistency guarantees.
6. **Integration with Multiple Big Data Engines**: including Spark, Flink, and Hive.

**Weaknesses**
1. **Complexity in Setup and Management**: Setting up and managing Iceberg tables can be complex, particularly for teams not familiar with big data ecosystems.
2. **Limited Direct Support for Unstructured Data**: Primarily designed for structured and semi-structured data.
3. **Ecosystem Maturity**: While rapidly maturing, Apache Iceberg's ecosystem is newer compared to some competitors like Delta Lake.

### **5. Pachyderm**
[Click here to see Pachyderm's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594200080081&cot=14)

Pachyderm is an open-source data engineering platform that provides data versioning, pipeline management, and reproducibility for large-scale data processing. It combines data lineage and version control with the ability to manage complex data pipelines, making it an ideal tool for data science and machine learning workflows.

**Strengths**
1. **Comprehensive Data Lineage**: Automatically tracks data transformations, making it easy to audit and trace the source of any data.
2. **Robust Versioning**: Provides Git-like version control for data, ensuring all changes are tracked and reproducible.
3. **Scalability and Performance**: Built to handle large datasets and complex workflows efficiently.
4. **Integration with Kubernetes**: Benefits from Kubernetes’ powerful orchestration capabilities for scaling and managing resources.
5. **Reproducibility**: Ensures that every step in a data pipeline can be reproduced exactly, which is critical for reliable data science and machine learning workflows.

**Weaknesses**
1. **Complexity**: Can be complex to set up and manage, especially for users unfamiliar with Kubernetes.
2. **Learning Curve**: Has a steep learning curve due to its powerful but intricate features.
3. **Resource Intensive**: Requires significant computational resources, particularly for large-scale data processing tasks.

---

## Code versioning ([Miro Board](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593838287749&cot=14))

### Why "code versioning" is important?
Code versioning is the practice of managing changes to source code over time. It involves tracking and controlling modifications to the codebase to ensure that all changes are recorded, identifiable, and reversible. Code versioning is a fundamental practice in software development and is typically facilitated by version control systems (VCS).

### Key Aspects of Code Versioning
1. **Version Control Systems (VCS)**
- Centralized VCS: A single central repository where all versions of the code are stored.
- Distributed VCS: Each developer has a local copy of the repository, including its full history.
2. **Repositories**: A repository is a storage location for the codebase, including all versions of the code and its history.
3. **Commits**: A commit is a record of changes made to the code. Each commit includes a unique identifier, a message describing the changes, and metadata such as the author and timestamp.
4. **Branches**: Branches allow developers to work on different features, bug fixes, or experiments in parallel without affecting the main codebase. Branches can be merged back into the main branch once the changes are ready.
5. **Tags**: Tags are used to mark specific points in the repository's history as significant, such as releases or milestones.
6. **Merging**: Merging combines changes from different branches into a single branch, resolving any conflicts that arise from simultaneous modifications.
7. **Conflict Resolution**: When changes from different branches conflict, developers must resolve these conflicts to integrate the changes.

### Feature Comparison Matrix
![image](https://github.com/kedro-org/kedro/assets/57324395/5b154fc2-f17c-4822-a2dc-be5bb795cbbe)

[Click here to see Git's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593840203069&cot=14)

---

## Model versioning ([Miro Board](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764592671749054&cot=14))

### Why "model versioning" is important?
Model versioning refers to the practice of managing different versions of machine learning models to track changes, ensure reproducibility, and manage deployments. It involves maintaining records of model parameters, architecture, training data, and performance metrics for each version of the model. This practice is crucial for model experimentation, collaboration, auditability, and continuous integration/continuous deployment (CI/CD) processes in machine learning workflows.

### Feature Comparison Matrix
![image](https://github.com/kedro-org/kedro/assets/57324395/c405c9aa-a115-4a96-977d-baac0ae93aca)

### 1. MLflow
[Click here to see MLflow's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593852434251&cot=14)

### 2. DVC
[Click here to see DVC's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593854170048&cot=14)

### 3. WeightS & Biases
[Click here to see W&B's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764593859987955&cot=14)

### 4. TensorBoard
[Click here to see TensorBoard's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594197620586&cot=14)

### 5. Neptune.ai
[Click here to see Neptune.ai's versioning workflow](https://miro.com/app/board/uXjVK9U8mVo=/?moveToWidget=3458764594199683994&cot=14)
