# AWS Services Guide

## �️ Visual Overview

```mermaid
flowchart TB
    AWS[("AWS Services")]
    
    AWS --> Storage
    AWS --> Compute
    AWS --> Containers
    AWS --> Databases
    AWS --> Analytics
    AWS --> AppIntegration[Application Integration]
    AWS --> Blockchain
    AWS --> BusinessApps[Business Applications]
    AWS --> FinMgmt[Cloud Financial Management]
    AWS --> CustomerEnable[Customer Enablement]
    AWS --> DevTools[Developer Tools]
    AWS --> EndUser[End User Computing]
    AWS --> Frontend[Frontend Web & Mobile]
    AWS --> GameTech[Game Tech]
    AWS --> IoT
    AWS --> MLAI[Machine Learning & AI]
    AWS --> MgmtGov[Management & Governance]
    AWS --> Media[Media Services]
    AWS --> Migration[Migration & Transfer]
    AWS --> Networking[Networking & Content Delivery]
    AWS --> Quantum[Quantum Technologies]
    AWS --> Satellite
    AWS --> Security[Security, Identity & Compliance]
    
    Storage --> S3
    Storage --> EFS
    Storage --> EBS
    Storage --> FSx
    Storage --> Glacier
    
    Compute --> EC2
    Compute --> Lambda
    Compute --> ECS
    Compute --> EKS
    Compute --> Fargate
    Compute --> Batch
    Compute --> Outposts
    Compute --> LocalZones[Local Zones]
    Compute --> Wavelength
    
    Containers --> ContECS[ECS]
    Containers --> ContEKS[EKS]
    Containers --> ContFargate[Fargate]
    Containers --> AppRunner[App Runner]
    
    Databases --> RDS
    Databases --> Aurora
    Databases --> DynamoDB
    Databases --> ElastiCache
    Databases --> Neptune
    Databases --> OpenSearch[OpenSearch Service]
    Databases --> QLDB
    Databases --> Timestream
    
    Analytics --> Athena
    Analytics --> Glue
    Analytics --> Redshift
    Analytics --> EMR
    Analytics --> Kinesis
    Analytics --> CloudWatchLogs[CloudWatch Logs Insights]
    Analytics --> Grafana[Managed Grafana]
    Analytics --> Prometheus[Managed Prometheus]
    
    AppIntegration --> SQS
    AppIntegration --> SNS
    AppIntegration --> EventBridge
    AppIntegration --> StepFunctions[Step Functions]
    AppIntegration --> AppSync
    
    Blockchain --> ManagedBlockchain[Managed Blockchain]
    Blockchain --> BlockchainQLDB[QLDB]
    
    BusinessApps --> Connect[Amazon Connect]
    BusinessApps --> ChimeSDK[Amazon Chime SDK]
    BusinessApps --> Honeycode
    
    FinMgmt --> CostExplorer[Cost Explorer]
    FinMgmt --> Budgets[AWS Budgets]
    FinMgmt --> CUR
    FinMgmt --> ComputeOptimizer[Compute Optimizer]
    FinMgmt --> BillingConsole[Billing Console]
    
    CustomerEnable --> Support[AWS Support]
    CustomerEnable --> IQ[AWS IQ]
    CustomerEnable --> RePost[AWS rePost]
    CustomerEnable --> Training[Training & Certification]
    
    DevTools --> CodeCommit
    DevTools --> CodeBuild
    DevTools --> CodeDeploy
    DevTools --> CodePipeline
    DevTools --> Cloud9
    DevTools --> XRay[X-Ray]
    DevTools --> CodeArtifact
    DevTools --> CodeGuru
    
    EndUser --> WorkSpaces
    EndUser --> WorkSpacesWeb[WorkSpaces Web]
    EndUser --> AppStream[AppStream 2.0]
    EndUser --> WorkDocs
    EndUser --> WorkMail
    
    Frontend --> Amplify
    Frontend --> Pinpoint
    Frontend --> DeviceFarm[Device Farm]
    
    GameTech --> GameLift
    GameTech --> GameSparks
    
    IoT --> IoTCore[IoT Core]
    IoT --> Greengrass[IoT Greengrass]
    IoT --> SiteWise[IoT SiteWise]
    IoT --> IoTEvents[IoT Events]
    IoT --> TwinMaker[IoT TwinMaker]
    
    MLAI --> Bedrock
    MLAI --> SageMaker
    MLAI --> Rekognition
    MLAI --> Comprehend
    MLAI --> Transcribe
    MLAI --> Translate
    MLAI --> Polly
    MLAI --> Lex
    MLAI --> Forecast
    MLAI --> Personalize
    
    MgmtGov --> CloudWatch
    MgmtGov --> CloudTrail
    MgmtGov --> Config
    MgmtGov --> CloudFormation
    MgmtGov --> ControlTower[Control Tower]
    MgmtGov --> Organizations
    MgmtGov --> SystemsManager[Systems Manager]
    MgmtGov --> ServiceCatalog[Service Catalog]
    MgmtGov --> OpsWorks
    
    Media --> MediaConvert
    Media --> MediaLive
    Media --> MediaPackage
    Media --> MediaStore
    Media --> KinesisVideo[Kinesis Video Streams]
    
    Migration --> MGN
    Migration --> DRS
    Migration --> DMS
    Migration --> SnowFamily[Snow Family]
    Migration --> DataSync
    Migration --> TransferFamily[Transfer Family]
    
    Networking --> VPC
    Networking --> Route53[Route 53]
    Networking --> CloudFront
    Networking --> LambdaEdge["Lambda@Edge"]
    Networking --> CloudFrontFn[CloudFront Functions]
    Networking --> GlobalAccelerator[Global Accelerator]
    Networking --> APIGateway[API Gateway]
    Networking --> DirectConnect[Direct Connect]
    Networking --> TransitGateway[Transit Gateway]
    Networking --> PrivateLink
    Networking --> NetworkFirewall[Network Firewall]
    
    Quantum --> Braket
    
    Satellite --> GroundStation[Ground Station]
    
    Security --> IAM
    Security --> IdentityCenter[IAM Identity Center]
    Security --> KMS
    Security --> SecretsManager[Secrets Manager]
    Security --> ParameterStore[Parameter Store]
    Security --> WAF
    Security --> Shield
    Security --> GuardDuty
    Security --> Inspector
    Security --> Macie
    Security --> SecurityHub[Security Hub]
    Security --> Detective
    Security --> CertManager[Certificate Manager]
```

## �📋 Table of Contents
- [Storage](#storage)
- [Compute](#compute)
- [Containers](#containers)
- [Databases](#databases)
- [Analytics](#analytics)
- [Application Integration](#application-integration)
- [Blockchain](#blockchain)
- [Business Applications](#business-applications)
- [Cloud Financial Management](#cloud-financial-management)
- [Customer Enablement](#customer-enablement)
- [Developer Tools](#developer-tools)
- [End User Computing](#end-user-computing)
- [Frontend Web & Mobile](#frontend-web--mobile)
- [Game Tech](#game-tech)
- [Internet of Things (IoT)](#internet-of-things-iot)
- [Machine Learning & AI](#machine-learning--ai)
- [Management & Governance](#management--governance)
- [Media Services](#media-services)
- [Migration & Transfer](#migration--transfer)
- [Networking & Content Delivery](#networking--content-delivery)
- [Quantum Technologies](#quantum-technologies)
- [Satellite](#satellite)
- [Security, Identity & Compliance](#security-identity--compliance)

---

## Storage

### **S3**
- Static website hosting
- Static file & media storage
- Logs & data lake storage
- Backup & archival (Glacier tiers)

### **EFS**
- Shared file system for EC2 & containers

### **EBS**
- Block storage for EC2
- Snapshots & backups

### **FSx**
- Windows File Server
- Lustre for HPC
- NetApp ONTAP
- OpenZFS

### **Glacier**
- Low-cost long term archival

---

## Compute

### **EC2**
- Virtual machines
- Custom OS-level control

### **Lambda**
- Serverless functions
- Event-driven workloads

### **ECS**
- Container orchestration

### **EKS**
- Managed Kubernetes

### **Fargate**
- Serverless containers

### **Batch**
- Batch & HPC workloads

### **Outposts**
- AWS infrastructure on-premises

### **Local Zones**
- Low-latency local extensions of AWS Regions

### **Wavelength**
- Edge compute with telco providers

---

## Containers

### **ECS**
- Container orchestration

### **EKS**
- Managed Kubernetes

### **Fargate**
- Serverless containers

### **App Runner**
- Simple container app deployment

---

## Databases

### **RDS**
- Managed relational DBs
- MySQL, PostgreSQL, Oracle, SQL Server, MariaDB

### **Aurora**
- MySQL/PostgreSQL-compatible high performance DB

### **DynamoDB**
- Serverless NoSQL key-value store

### **ElastiCache**
- Redis / Memcached in-memory cache

### **Neptune**
- Graph database

### **OpenSearch Service**
- Search & analytics engine

### **QLDB**
- Immutable ledger database

### **Timestream**
- Time-series database

---

## Analytics

### **Athena**
- Serverless SQL on S3

### **Glue**
- ETL & Data Catalog

### **Redshift**
- Cloud data warehouse

### **EMR**
- Managed Hadoop/Spark/Presto clusters

### **Kinesis**
- Real-time data streams

### **OpenSearch Analytics**
- Log & metric analytics

### **CloudWatch Logs Insights**
- Query logs with SQL-like syntax

### **Managed Grafana**
- Dashboards & visualization

### **Managed Prometheus**
- Metrics collection & monitoring

---

## Application Integration

### **SQS**
- Message queues

### **SNS**
- Pub/Sub notifications

### **EventBridge**
- Event bus & routing

### **Step Functions**
- Workflow orchestration

### **AppSync**
- Managed GraphQL APIs

---

## Blockchain

### **Managed Blockchain**
- Managed Hyperledger Fabric / Ethereum infrastructure

### **QLDB**
- Ledger DB for blockchain-like use cases

---

## Business Applications

### **Amazon Connect**
- Cloud contact center

### **Amazon Chime SDK**
- Real-time audio/video & chat in apps

### **Honeycode**
- No-code apps & workflows

---

## Cloud Financial Management

### **Cost Explorer**
- Visualize & explore costs

### **AWS Budgets**
- Set budgets & alerts

### **CUR**
- Cost & Usage Reports

### **Compute Optimizer**
- Right-size compute resources

### **Billing Console**
- Billing & account management

---

## Customer Enablement

### **AWS Support**
- Support plans & guidance

### **AWS IQ**
- On-demand experts marketplace

### **AWS rePost**
- Community Q&A

### **Training and Certification**
- Learning paths & certs

---

## Developer Tools

### **CodeCommit**
- Private Git repositories

### **CodeBuild**
- Build & test automation

### **CodeDeploy**
- Automated deployments

### **CodePipeline**
- CI/CD pipelines

### **Cloud9**
- Cloud-based IDE

### **X-Ray**
- Distributed tracing

### **CodeArtifact**
- Artifact & package management

### **CodeGuru**
- Code reviews & performance profiling

---

## End User Computing

### **WorkSpaces**
- Managed virtual desktops

### **WorkSpaces Web**
- Secure browser-based access

### **AppStream 2.0**
- App streaming to any device

### **WorkDocs**
- File collaboration & storage

### **WorkMail**
- Managed business email

---

## Frontend Web & Mobile

### **Amplify**
- Frontend CI/CD & hosting

### **Amplify Library**
- Frontend & mobile client SDKs

### **Amplify Hosting**
- Static & SSR app hosting

### **Pinpoint**
- User engagement & analytics

### **Device Farm**
- Test apps on real devices

---

## Game Tech

### **GameLift**
- Managed game server hosting

### **GameSparks**
- Game backend services

---

## Internet of Things (IoT)

### **IoT Core**
- Secure device connectivity

### **IoT Greengrass**
- Local compute & messaging

### **IoT SiteWise**
- Industrial IoT data collection

### **IoT Events**
- IoT event detection

### **IoT TwinMaker**
- Digital twins for IoT

---

## Machine Learning & AI

### **Bedrock**
- Foundation models & GenAI APIs

### **SageMaker**
- Build, train & deploy ML models

### **Rekognition**
- Image & video analysis

### **Comprehend**
- NLP & text analysis

### **Transcribe**
- Speech to text

### **Translate**
- Language translation

### **Polly**
- Text to speech

### **Lex**
- Chatbots with ASR + NLU

### **Forecast**
- Time-series forecasting

### **Personalize**
- Recommendations engine

---

## Management & Governance

### **CloudWatch**
- Metrics, logs & alarms

### **CloudTrail**
- API auditing & logging

### **Config**
- Resource configuration history & rules

### **CloudFormation**
- Infrastructure as Code

### **Control Tower**
- Landing zone & guardrails

### **Organizations**
- Multi-account management & SCPs

### **Systems Manager**
- Fleet management & automation

### **Service Catalog**
- Curated product portfolio

### **OpsWorks**
- Configuration management (Chef/Puppet)

---

## Media Services

### **MediaConvert**
- File-based video transcoding

### **MediaLive**
- Live video encoding

### **MediaPackage**
- Video packaging & origination

### **MediaStore**
- Media-optimized storage

### **Kinesis Video Streams**
- Video ingestion & processing

---

## Migration & Transfer

### **MGN**
- Application Migration Service

### **DRS**
- Elastic Disaster Recovery

### **DMS**
- Database Migration Service

### **Snow Family**
- Snowcone / Snowball / Snowmobile

### **DataSync**
- Online data transfer & sync

### **Transfer Family**
- SFTP/FTPS/FTP to S3

---

## Networking & Content Delivery

### **VPC**
- Isolated virtual network

### **Route 53**
- DNS, health checks & routing

### **CloudFront**
- Global CDN

### **Lambda@Edge**
- Custom logic at edge

### **CloudFront Functions**
- Lightweight JS at edge

### **Global Accelerator**
- Anycast IPs & global routing

### **API Gateway**
- Managed API front door

### **Direct Connect**
- Dedicated network links

### **Transit Gateway**
- Hub-and-spoke VPC routing

### **PrivateLink**
- Private service endpoints

### **Network Firewall**
- Managed network firewall

---

## Quantum Technologies

### **Braket**
- Run quantum algorithms on managed hardware & simulators

---

## Satellite

### **Ground Station**
- Satellite communications service

---

## Security, Identity & Compliance

### **IAM**
- Identity & access management

### **IAM Identity Center**
- SSO for workforce identities

### **KMS**
- Key Management Service

### **Secrets Manager**
- Store & rotate secrets

### **Parameter Store**
- Config & secure parameters

### **WAF**
- Web Application Firewall

### **Shield**
- DDoS protection

### **GuardDuty**
- Threat detection

### **Inspector**
- Vulnerability scanning

### **Macie**
- Sensitive data discovery in S3

### **Security Hub**
- Centralized security posture

### **Detective**
- Security investigations

### **Certificate Manager**
- SSL/TLS certificate management
