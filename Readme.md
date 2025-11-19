mindmap
  root((AWS Services))

    %% =======================
    %% STORAGE
    %% =======================
    Storage
      S3
        ::: Storage
        ("Static website hosting")
        ("Static file & media storage")
        ("Logs & data lake storage")
        ("Backup & archival (Glacier tiers)")
      EFS
        ("Shared file system for EC2 & containers")
      EBS
        ("Block storage for EC2")
        ("Snapshots & backups")
      FSx
        ("Windows File Server")
        ("Lustre for HPC")
        ("NetApp ONTAP")
        ("OpenZFS")
      Glacier
        ("Low-cost long term archival")

    %% =======================
    %% COMPUTE
    %% =======================
    Compute
      EC2
        ("Virtual machines")
        ("Custom OS-level control")
      Lambda
        ("Serverless functions")
        ("Event-driven workloads")
      ECS
        ("Container orchestration")
      EKS
        ("Managed Kubernetes")
      Fargate
        ("Serverless containers")
      Batch
        ("Batch & HPC workloads")
      Outposts
        ("AWS infrastructure on-premises")
      Local_Zones
        ("Low-latency local extensions of AWS Regions")
      Wavelength
        ("Edge compute with telco providers")

    %% =======================
    %% CONTAINERS
    %% =======================
    Containers
      ECS
      EKS
      Fargate
      App_Runner
        ("Simple container app deployment")

    %% =======================
    %% DATABASES
    %% =======================
    Databases
      RDS
        ("Managed relational DBs")
        ("MySQL, PostgreSQL, Oracle, SQL Server, MariaDB")
      Aurora
        ("MySQL/PostgreSQL-compatible high performance DB")
      DynamoDB
        ("Serverless NoSQL key-value store")
      ElastiCache
        ("Redis / Memcached in-memory cache")
      Neptune
        ("Graph database")
      OpenSearch_Service
        ("Search & analytics engine")
      QLDB
        ("Immutable ledger database")
      Timestream
        ("Time-series database")

    %% =======================
    %% ANALYTICS
    %% =======================
    Analytics
      Athena
        ("Serverless SQL on S3")
      Glue
        ("ETL & Data Catalog")
      Redshift
        ("Cloud data warehouse")
      EMR
        ("Managed Hadoop/Spark/Presto clusters")
      Kinesis
        ("Real-time data streams")
      OpenSearch_Analytics
        ("Log & metric analytics")
      CloudWatch_Logs_Insights
        ("Query logs with SQL-like syntax")
      Managed_Grafana
        ("Dashboards & visualization")
      Managed_Prometheus
        ("Metrics collection & monitoring")

    %% =======================
    %% APPLICATION INTEGRATION
    %% =======================
    Application_Integration
      SQS
        ("Message queues")
      SNS
        ("Pub/Sub notifications")
      EventBridge
        ("Event bus & routing")
      Step_Functions
        ("Workflow orchestration")
      AppSync
        ("Managed GraphQL APIs")

    %% =======================
    %% BLOCKCHAIN
    %% =======================
    Blockchain
      Managed_Blockchain
        ("Managed Hyperledger Fabric / Ethereum infrastructure")
      QLDB
        ("Ledger DB for blockchain-like use cases")

    %% =======================
    %% BUSINESS APPLICATIONS
    %% =======================
    Business_Applications
      Amazon_Connect
        ("Cloud contact center")
      Amazon_Chime_SDK
        ("Real-time audio/video & chat in apps")
      Honeycode
        ("No-code apps & workflows")

    %% =======================
    %% CLOUD FINANCIAL MANAGEMENT
    %% =======================
    Cloud_Financial_Management
      Cost_Explorer
        ("Visualize & explore costs")
      AWS_Budgets
        ("Set budgets & alerts")
      CUR
        ("Cost & Usage Reports")
      Compute_Optimizer
        ("Right-size compute resources")
      Billing_Console
        ("Billing & account management")

    %% =======================
    %% CUSTOMER ENABLEMENT
    %% =======================
    Customer_Enablement
      AWS_Support
        ("Support plans & guidance")
      AWS_IQ
        ("On-demand experts marketplace")
      AWS_rePost
        ("Community Q&A")
      Training_and_Certification
        ("Learning paths & certs")

    %% =======================
    %% DEVELOPER TOOLS
    %% =======================
    Developer_Tools
      CodeCommit
        ("Private Git repositories")
      CodeBuild
        ("Build & test automation")
      CodeDeploy
        ("Automated deployments")
      CodePipeline
        ("CI/CD pipelines")
      Cloud9
        ("Cloud-based IDE")
      XRay
        ("Distributed tracing")
      CodeArtifact
        ("Artifact & package management")
      CodeGuru
        ("Code reviews & performance profiling")

    %% =======================
    %% END USER COMPUTING
    %% =======================
    End_User_Computing
      WorkSpaces
        ("Managed virtual desktops")
      WorkSpaces_Web
        ("Secure browser-based access")
      AppStream_2_0
        ("App streaming to any device")
      WorkDocs
        ("File collaboration & storage")
      WorkMail
        ("Managed business email")

    %% =======================
    %% FRONT-END WEB & MOBILE
    %% =======================
    Frontend_Web_and_Mobile
      Amplify
        ("Frontend CI/CD & hosting")
      Amplify_Library
        ("Frontend & mobile client SDKs")
      Amplify_Hosting
        ("Static & SSR app hosting")
      Pinpoint
        ("User engagement & analytics")
      Device_Farm
        ("Test apps on real devices")

    %% =======================
    %% GAME TECH
    %% =======================
    Game_Tech
      GameLift
        ("Managed game server hosting")
      GameSparks
        ("Game backend services")

    %% =======================
    %% INTERNET OF THINGS (IoT)
    %% =======================
    IoT
      IoT_Core
        ("Secure device connectivity")
      IoT_Greengrass
        ("Local compute & messaging")
      IoT_SiteWise
        ("Industrial IoT data collection")
      IoT_Events
        ("IoT event detection")
      IoT_TwinMaker
        ("Digital twins for IoT")

    %% =======================
    %% MACHINE LEARNING / AI
    %% =======================
    Machine_Learning_and_AI
      Bedrock
        ("Foundation models & GenAI APIs")
      SageMaker
        ("Build, train & deploy ML models")
      Rekognition
        ("Image & video analysis")
      Comprehend
        ("NLP & text analysis")
      Transcribe
        ("Speech to text")
      Translate
        ("Language translation")
      Polly
        ("Text to speech")
      Lex
        ("Chatbots with ASR + NLU")
      Forecast
        ("Time-series forecasting")
      Personalize
        ("Recommendations engine")

    %% =======================
    %% MANAGEMENT & GOVERNANCE
    %% =======================
    Management_and_Governance
      CloudWatch
        ("Metrics, logs & alarms")
      CloudTrail
        ("API auditing & logging")
      Config
        ("Resource configuration history & rules")
      CloudFormation
        ("Infrastructure as Code")
      Control_Tower
        ("Landing zone & guardrails")
      Organizations
        ("Multi-account management & SCPs")
      Systems_Manager
        ("Fleet management & automation")
      Service_Catalog
        ("Curated product portfolio")
      OpsWorks
        ("Configuration management (Chef/Puppet)")

    %% =======================
    %% MEDIA SERVICES
    %% =======================
    Media_Services
      MediaConvert
        ("File-based video transcoding")
      MediaLive
        ("Live video encoding")
      MediaPackage
        ("Video packaging & origination")
      MediaStore
        ("Media-optimized storage")
      Kinesis_Video_Streams
        ("Video ingestion & processing")

    %% =======================
    %% MIGRATION & TRANSFER
    %% =======================
    Migration_and_Transfer
      MGN
        ("Application Migration Service")
      DRS
        ("Elastic Disaster Recovery")
      DMS
        ("Database Migration Service")
      Snow_Family
        ("Snowcone / Snowball / Snowmobile")
      DataSync
        ("Online data transfer & sync")
      Transfer_Family
        ("SFTP/FTPS/FTP to S3")

    %% =======================
    %% NETWORKING & CONTENT DELIVERY
    %% =======================
    Networking_and_Content_Delivery
      VPC
        ("Isolated virtual network")
      Route_53
        ("DNS, health checks & routing")
      CloudFront
        ("Global CDN")
      Lambda_at_Edge
        ("Custom logic at edge")
      CloudFront_Functions
        ("Lightweight JS at edge")
      Global_Accelerator
        ("Anycast IPs & global routing")
      API_Gateway
        ("Managed API front door")
      Direct_Connect
        ("Dedicated network links")
      Transit_Gateway
        ("Hub-and-spoke VPC routing")
      PrivateLink
        ("Private service endpoints")
      Network_Firewall
        ("Managed network firewall")

    %% =======================
    %% QUANTUM TECHNOLOGIES
    %% =======================
    Quantum_Technologies
      Braket
        ("Run quantum algorithms on managed hardware & simulators")

    %% =======================
    %% SATELLITE
    %% =======================
    Satellite
      Ground_Station
        ("Satellite communications service")

    %% =======================
    %% SECURITY, IDENTITY & COMPLIANCE
    %% =======================
    Security_Identity_and_Compliance
      IAM
        ("Identity & access management")
      IAM_Identity_Center
        ("SSO for workforce identities")
      KMS
        ("Key Management Service")
      Secrets_Manager
        ("Store & rotate secrets")
      Parameter_Store
        ("Config & secure parameters")
      WAF
        ("Web Application Firewall")
      Shield
        ("DDoS protection")
      GuardDuty
        ("Threat detection")
      Inspector
        ("Vulnerability scanning")
      Macie
        ("Sensitive data discovery in S3")
      Security_Hub
        ("Centralized security posture")
      Detective
        ("Security investigations")
      Certificate_Manager
        ("SSL/TLS certificate management")

    %% =======================
    %% STORAGE (ALREADY ABOVE, BUT CATEGORY REFERENCE)
    %% =======================
    %% (Storage category already defined near top)
