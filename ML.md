--------------------------------- 1.  Data Engineering 
                                    (Moving, Storing and Processing data in AWS)

1. S3
Amazon S3 for Machine Learning
Amazon S3 Data Partitioning
S3 Storage Classes
                  • Amazon S3 Standard - General Purpose
                  • Amazon S3 Standard-Infrequent Access (IA)
                  • Amazon S3 One Zone-Infrequent Access

                  • Amazon S3 Glacier Instant Retrieval
                  • Amazon S3 Glacier Flexible Retrieval
                  • Amazon S3 Glacier Deep Archive

                  • Amazon S3 Intelligent Tiering

   - S3 Durability and Availabilit
   - S3 Standard – General Purpose
   - Amazon S3 – Lifecycle Rules
   - Amazon S3 Analytics – Storage Class Analysis                


  - S3
     - All S3 classification
     - S3 Analytics
     - S3 Security
     - S3 Bucket Policies
     - S3 Object Encryption
     - VPC - Endpoint Gateway for S3


     - S3 Object Encryption
       - Server-Side Encryption (SSE)
              - Amazon S3 Encryption – SSE-S3
              - Amazon S3 Encryption – SSE-KMS
              - Amazon S3 Encryption – SSE-C
       - Client-Side Encryption
              - Amazon S3 Client-Side Encryption Library
              - Amazon S3 – Encryption in transit (SSL/TLS)
              - Amazon S3 – Force Encryption in Transit aws:SecureTransport
      
      Amazon S3 – Default Encryption vs. Bucket Policies    

2. FSx ( scalable file storage)

  - FSx (3rd party high-performance file systems on AWS)
     - FSx for Lustre
     - FSx for NetApp ONTAP 
     - FSx for Windows File Server
     - FSx for OpenZFS

      2.1 FSx for Windows File Server




3. Amazon Kinesis Family 

   - Amazon Kinesis Data Streams (Collect and store streaming data in real-time )
   - Amazon Data Firehose
   - Amazon Managed Service for Apache Flink
      - Kinesis Video Stream

      Kinesis Summary – Machine Learning
      • Kinesis Data Stream: create real-time machine learning applications
      • Kinesis Data Firehose: ingest massive data near-real time
      • Managed Service for Apache Flink: real-time ETL / ML algorithms on streams
      • Kinesis Video Stream: real-time video stream to create ML applications


4. Glue Data Catalog

      - Glue Data Catalog - Crawlers
      - Glue and S3 Partitions
      - Glue ETL
      - Glue ETL - Transformations
      - AWS Glue DataBrew


5. AWS Data Stores for Machine Learning
      - Redshift:
      - RDS, Aurora:
      - DynamoDB:
      - S3
      - OpenSearch (previously ElasticSearch):
      - ElastiCache:

6. AWS Data Pipeline Features      
      - AWS Data Pipeline?
      - AWS Data Pipeline vs Glue

7. AWS Batch
    - AWS Batch?
    - AWS Batch vs Glue

8. DMS – Database Migration Service
    AWS DMS vs Glue


9. AWS Step Functions

    Full Data Engineering Pipeline Real-Time Layer
    Full Data Engineering Pipeline Video Layer
    Full Data Engineering Pipeline Batch Layer
    Full Data Engineering Pipeline Analytics layer

10. AWS DataSync
11. MQTT

   

--------------------------------- 2. Exploratory Data Analysis
   - Python
   - Pandas & numpy
   - Matplotlib
   - Seaborn
   - scikit_learn
   - Jupyter notebooks (very good video)

   - Major Types of Data
    - Numerical
         - Discrete Data
         - Continuous Data
    - Categorical
    - Ordinal  ( Numerical + Categorical)

   - Data Distributions  
      - Normal distribution
      - Probability Mass Function
      - Poisson Distribution
      - Binomial Distribution
      - Bernoulli Distribution
      
   - Time Series Analysis
      - Trends
      - Seasonality
      - Noise
   
   --- Amazon Athena (Serverless interactive queries of S3 data)

      - Athena + Glue
      - Athena cost model
      - Athena Security
      - Athena anti-patterns

   --- Amazon QuickSight (Business analytics and visualizations in the cloud)
      - QuickSight Data Sources (RedShift, RDS, S3, Athena, etc.)
      - SPICE
      - QuickSight Use Cases
      - Machine Learning Insights
      - Quicksight Q
      - Quicksight Paginated Reports
      - QuickSight Anti-Patterns
      - QuickSight Security
      - QuickSight User Management
      - QuickSight Dashboards
      - QuickSight Visual Types
            1 AutoGraph
            2 Bar Charts  ( comparision & distribution(Histogram))
            3 Line graphs (Changes over time)
            4 Scatter plots, heat maps ( correlation)
            5 Pie graphs,( composition & aggregation)
            6. tree maps - hierarchical data
            7 Pivot tables (tabular data)

            8 KPIs : compare key value to target value
            9 Geospatial Visuals
            10. Doughnut Charts
            11. Gauge Charts - compare values in a measure 
            12. Word Clouds - visualize text data (Word frequency) 

   EMR - Elastic MapReduce (Hadoop framework on EC2)
     ( Spark, HBase, Presto, Flink,Hive & more )
      - An EMR Cluster
      - EMR Usage
      - EMR / AWS Integration
      - EMR Storage
      - EMR promises
   
   Hadoop
     - MapReduce
     - YARN
     - HDFS

   Apache Spark
      - MapReduce + Spark
      - YARN
      - HDFS

      - How Spark Works
      - Spark Components
            Spark Streaming  + Spark SQL +  MLLib + GraphX
            SPARK CORE
      - Spark Structured Streaming
      - Spark Streaming + Kinesis
      - Zeppelin + Spark
      - Spark MLLib


      - EMR Notebook
      - EMR Security
      - EMR: Choosing Instance Types
      


----------------------------------------Feature Engineering 
   - The Curse of Dimensionality
   - Imputing Missing Data: Mean Replacement
   - Imputing Missing Data: Dropping
   - Imputing Missing Data: Machine Learning
   - Imputing Missing Data: Just Get More Data

   Handling Unbalanced Data
   - What is unbalanced data?
   - Oversampling
   - Undersampling
   - SMOTE
   - Adjusting thresholds


   Handling Outliers
   - Variance measures how “spread-out” the data is.
   - Standard Deviation 𝜎 is just the square root of the variance
   - Dealing with Outliers


   - Binning
   - Transforming
   - Encoding
   - Scaling / Normalization
   - Shuffling
   
   SageMaker Ground Truth

   - Who are these human labelers?
   - Ground Truth Plus
   - Other ways to generate training labels
   

   Lab: Preparing Data for TFIDF on Spark and EMR

   - TF-IDF
      - TF-IDF Explained
      - TF-IDF In Practice
      - Unigrams, bigrams 
      - Using TF-IDF
   
-------------------------------------------3.  Modeling Part 1:
                                           General Deep Learning and Machine Learning 

--  Deep Learning 101 And AWS Best Practices

   - The biological inspiration
   - Cortical columns
   - Deep Neural Networks
   - Deep Learning Frameworks
         Tensorflow / Keras
         MXNet
   - Types of Neural Networks
         - Feedforward Neural Network
         - Convolutional Neural Networks (CNN)
         - Recurrent Neural Networks (RNNs) 

   1. Activation Functions (Defining the output of a neuron/node for given input)
      1 Linear activation function
      2 Binary step function
      3 non-linear activation functions
      4 Sigmoid / Logistic / TanH
      5 Rectified Linear Unit (ReLU)
      6 Leaky ReLU
      7 Parametric ReLU (PReLU)
            Other ReLU variants
              - Exponential Linear Unit (ELU)
              - Swish
              - Maxout
      8 Softmax

      Choosing an activation function?
   
   2. CNN - (Images)
      CNN’s: what are they for? - (Images)
      CNN’s: how do they work?
      CNN’s with Keras / Tensorflow
      CNN’s are hard

      Specialized CNN architectures
            LeNet-5
            AlexNet
            GoogLeNet
            ResNet (Residual Network)


   3. Recurrent Neural Networks (RNN) -  Time-series data 

         - recurrent neuron
         - A layer of recurrent neurons
         - RNN topologies
            - Sequence to sequence
            - Sequence to vector
            - Vector to Sequence
            - Encoder to Decoder
         - Training rnn’s
            - Backpropagation through time
            - 

 
  4. Modern Natural Language Processing
       - Transformers 
             - Self Attention
             - BERT ( Bi-directional Encoder Representations from Transformers)
             - GPT (Generative Pre-trained Transformer)
   
  5. Transfer Learning
         - Transfer Learning: BERT example
         - Transfer Learning approaches
         - Deep Learning on EC2 / EMR
         
  6. Tuning Neural Networks
         - Learning Rate
         - Effect of learning rate
         - Batch Size
         
         
  7. Neural Network Regularization Techniques

      - What is regularization?
      - Too many layers? Too many neurons?
      - Dropout
      - Early Stopping

      7.1 Deep Learning on EC2/EMR 

   8. L1 and L2 Regularization
      - What’s the difference?
      - Why would you want L1?

   9. Grief with Gradients
      - The Vanishing Gradient Problem
      - Fixing the Vanishing Gradient Problem
      - Gradient Checking
   

   
   10. Confusion Matrix
         - Binary confusion matrix
         - Multi-class confusion matrix + heat map
         - Example from the AWS docs

   11. Measuring your Models
         - Confusion Matrix
         - Recall
         - Precision
         - Specificity
         - F1 Score
         - RMSE
         - ROC (Receiver Operating Characteristic) Curve
         - AUC (Area Under the Curve)
         - P-R Curve (Precision-Recall Curve)

    12. Ensemble Learning (Bagging & Boosting)

      - Ensemble methods (Random Forests, Gradient Boosting, etc.)
      - Bagging
      - Boosting
      - Bagging vs. Boosting
      


----------------------------------------------4.  Modeling Part 2: Amazon SageMaker

     1. Amazon SageMaker

         - SageMaker Training & Deployment
         - SageMaker Notebooks can direct the process
         - SageMaker console
         - Data prep on SageMaker
         - SageMaker Processing
         - Training on SageMaker
         - Deploying Trained Models
         

     2. ----- SageMaker’s Built-In Algorithms ----

      1. Linear Learner
      2. XGBoost
      3. Seq2Seq
      4. DeepAR
      5. BlazingText
      6. Object2Vec
      7. Object Detection
      8. Image Classification
      9. Semantic Segmentation
      10. Random Cut Forest
      11. Neural Topic Model
      12. LDA
      13. KNN 
      14. K-Means
      15. PCA
      16. Factorization Machines
      17. IP Insights
      18. Reinforcement Learning
      19. Q-Learning
      







         1. Linear Learner
               Linear Learner: What’s it for?
               Linear Learner: What training input does it expect?
               Linear Learner: How is it used?
               Linear Learner: Important Hyperparameters
               Linear Learner: Instance Types
               Example
         2. XGBoost
               XGBoost: What’s it for?
               XGBoost: What training input does it expect?
               XGBoost: How is it used?
               XGBoost: Important Hyperparameters
               XGBoost: Important Hyperparameters
               XGBoost: Instance Types
         3. Seq2Seq
               Seq2Seq: What’s it for?
               Seq2Seq: What training input does it expect?
               Seq2Seq: How is it used?
               Seq2Seq: Important Hyperparameters  
               Seq2Seq: Instance Types
         4. DeepAR
               DeepAR: What’s it for?
               DeepAR: What training input does it  expect?
               DeepAR: How is it used?
               DeepAR: Important Hyperparameters
               DeepAR: Instance Types

         5. BlazingText
               BlazingText: What’s it for?
               BlazingText: What training input does it expect?
               BlazingText: How is it used?
               BlazingText: Important Hyperparameters
               BlazingText: Instance Types
         6. Object2Vec
               Object2Vec: What’s it for?
               Object2Vec: What training input does it expect?
               Object2Vec: How is it used?
               Object2Vec: Important Hyperparameters
               Object2Vec: Instance Types
         7. Object Detection
               Object Detection: What’s it for?
               Object Detection: What training input does it expect?
               Object Detection: How is it used?
               Object Detection: Important Hyperparameters
               Object Detection: Instance Types
         8. Image Classification
               Image Classification: What’s it for?
               Image Classification: What training input does it expect?
               Image Classification: How is it used?
               Image Classification: Important Hyperparameters
               Image Classification: Instance Types
         9. Semantic Segmentation
               Semantic Segmentation: What’s it for?
               Semantic Segmentation: What training input does it expect?
               Semantic Segmentation: How is it used?
               Semantic Segmentation: Important Hyperparameters
               Semantic Segmentation: Instance Types
         10. Random Cut Forest
               Random Cut Forest: What’s it for?
               Random Cut Forest: What training input does it expect?
               Random Cut Forest: How is it used?
               Random Cut Forest: Important Hyperparameters
               Random Cut Forest: Instance Types
         11. Neural Topic Model
               Neural Topic Model: What’s it for?
               Neural Topic Model: What training input does it expect?
               Neural Topic Model: How is it used?
               Neural Topic Model: Important Hyperparameters
               Neural Topic Model: Instance Types
         12. LDA
               LDA: What’s it for?
               LDA: What training input does it expect?
               LDA: How is it used?
               LDA: Important Hyperparameters
               LDA: Instance Types
        13. KNN 
               KNN: What’s it for?
               KNN: What training input does it expect?
               KNN: How is it used?
               KNN: Important Hyperparameters
               KNN: Instance Types
        14. K-Means
               K-Means: What’s it for?
               K-Means: What training input does it expect?
               K-Means: How is it used?
               K-Means: Important Hyperparameters
               K-Means: Instance Types  
        15. PCA 
               PCA: What’s it for?
               PCA: What training input does it expect?
               PCA: How is it used?
               PCA: Important Hyperparameters
               PCA: Instance Types
        16. Factorization Machines 
               Factorization Machines: What’s it for?
               Factorization Machines: What training input does it expect?
               Factorization Machines: How is it used?
               Factorization Machines: Important Hyperparameters
               Factorization Machines: Instance Types 
        17. IP Insights   
               IP Insights : What’s it for?
               IP Insights : What training input does it expect?
               IP Insights : How is it used?
               IP Insights : Important Hyperparameters
               IP Insights : Instance Types
         18. Reinforcement Learning 
               Reinforcement Learning  : What’s it for?
               Reinforcement Learning  : What training input does it expect?
               Reinforcement Learning  : How is it used?
               Reinforcement Learning  : Important Hyperparameters
               Reinforcement Learning  : Instance Types   
         19. Q-Learning
         20. The exploration problem
         21. Fancy Words      
               - Markov Decision Process     
      

         Automatic Model Tuning With SageMaker

     - Hyperparameter tuning
     - Automatic Model Tuning: Best Practices
    


   3.  SageMaker and Spark

     - Integrating SageMaker and Spark


     Modern SageMaker - The SageMaker Studio era

     - SageMaker Studio
     - SageMaker Notebooks
     - SageMaker Experiments
     - SageMaker Debugger
     - Even Newer SageMaker Debugger Features
     - SageMaker Autopilot
     - SageMaker Autopilot workflow
     - Autopilot Training Modes
     - Autopilot Explainability
     - SageMaker Model Monitor
     - SageMaker Model Monitor + Clarify
     - Pre-training Bias Metrics in Clarify
     - Deployment Safeguards
     - Putting them together
          SageMaker Studio
          SageMaker Autopilot  + SageMaker Model Monitor
          SageMaker Notebooks + SageMaker Experiments
                                    SageMaker Debugger
                                    Automatic M

     - SageMaker: More Features    
     - SageMaker Feature Store
            - Where the features come from is up to you
            - How SageMaker Feature Store Organizes Your Data
            - 
            - Data Ingestion (streaming or batch)
            - SageMaker Feature Store Security
      - SageMaker ML Lineage Tracking
            - Lineage Tracking Entities
            - Querying Lineage Entities
            - 
      - SageMaker Data Wrangler
            - Data Wrangler sources
            - Data Wrangler: Import Data
            - Data Wrangler: Preview Data
            - Data Wrangler: Visualize Data
            - Data Wrangler: Transform Data
            - Data Wrangler: Quick Model
            - Data Wrangler: Export Data Flow
            - Data Wrangler Troubleshooting
      - SageMaker Canvas
            - SageMaker Canvas: The Finer Points
            - SageMaker Training Compiler


-------------------------------- 5.  Modeling, Part 3: High-Level ML Services

    ---- Higher-Level AI/ML Services ---

    1. Amazon Comprehend
      - Entities
      - Key Phrases
      - Language
      - Sentiment
      - Syntax
      - 
    2. Amazon Translate
    3. Amazon Transcribe
      - Amazon Transcribe Use Cases
      - 
    4. Amazon Polly     
      - 
    5. Rekognition
      - Rekognition: The Nitty Gritty
      - Rekognition Custom Labels
      - 
    6. Amazon Forecast
      - More on Forecast algorithms
      - 
    7. Amazon Lex
      - Amazon Lex Automated Chatbot Designer
    8. Amazon Personalize
      - Amazon Personalize Features
      - Amazon Personalize Terminology
      - Amazon Personalize Hyperparameters
      - Maintaining Relevance
      - Amazon Personalize Security
      - Amazon Personalize Pricing
      
   Other ML Service
      
      The Best of the Rest
    9. Amazon Textract
    10. AWS DeepRacer

      Industrial Applications
    11. Amazon Lookout
    12. Amazon Monitron

    13. TorchServe and Neuron
    14. AWS DeepComposer
    15. Amazon Fraud Detector
    16. Amazon CodeGuru
    17. Contact Lens for Amazon Connect
    18. Amazon Kendra
    19. Amazon Augmented AI (A2I)
    


-------------------------------------------- Modeling, Part 4: Wrapping up LabActivity

            Build your own Alexa!
                        Transcribe -> Lex -> Polly
            Make a universal translator!
                        Transcribe -> Translate -> Polly
            Are people on the phone happy?
                        Transcribe -> Comprehend

---------------------------------------------- ML Implementation & Operations


      1. SageMaker and Docker Containers
            - SageMaker + Docker
            - Using Docker
            - Amazon SageMaker Containers
            - Structure of a training container
            - Structure of a Deployment Container
            - Structure of your Docker image
            - Assembling it all in a Dockerfile
            - Environment variables
            - Using your own image
            - Production Variants
            - 
      2. SageMaker on the Edge
            - SageMaker Neo
            - Neo + AWS IoT Greengrass
            
      3. SageMaker Security
            - General AWS Security
            - Protecting your Data at Rest in SageMaker
            - Protecting Data in Transit in SageMaker
            - SageMaker + VPC
            - SageMaker + IAM
            - SageMaker Logging and Monitoring
      
      4. Managing SageMaker Resources
            - Choosing your instance types
            - Managed Spot Training
            - Elastic Inference
            - Automatic Scaling
            - Serverless Inference
            - Amazon SageMaker Inference Recommender
            - SageMaker and Availability Zones
      5. MLOps with SageMaker
            - MLOps with SageMaker and Kubernetes
            - SageMaker Operators for Kubernetes
            - SageMaker Components for Kubeflow Pipelines
            - SageMaker Projects
            - SageMaker Projects

      6. Inference Pipelines
            - 

--------------------------------------------- Transformers and Generative AI
  (Large language models, transformers, GPT, and AWS support)


      - The Transformer Architecture
            And how self-attention works its magic
      - The Evolution of Transformers
      - “Attention is all you need”
      - Transformers
      - Self-Attention (in more depth)
      - Masked Self-Attention
      - Multi-Headed Self-Attention
      - Applications of Transformers
      - 

      From Transformers to GPT (Generative Pre-Trained Transformers)

      - GPT
      - GPT: Input processing
      - GPT: Output processing
      - Transfer Learning (Fine Tuning) with Transformers

      Generative AI in AWS

      - Foundation Models
      - AWS Foundation Models
      - Amazon SageMaker Jumpstart with Generative AI
      - Amazon Bedrock
      - Amazon CodeWhisperer
      - 








                        





      
         
         




 




  