# 53 Cloud Computing

## WorldSkills Occupational Standards

| Section | WSOS Marks | WSOS Marks | Aspect Marks | Variation |
| --- | --- | --- | --- | --- |
| 1 | Work organization and management | 10.00 | 10.00 | 0.00 |
| 2 | Communication and interpersonal skills | 5.00 | 5.00 | 0.00 |
| 3 | Problem solving, innovation, and creativity | 20.00 | 20.00 | 0.00 |
| 4 | Security | 20.00 | 20.00 | 0.00 |
| 5 | Reliability, scalability, and elasticity | 15.00 | 15.00 | 0.00 |
| 6 | Performance and optimization | 10.00 | 10.00 | 0.00 |
| 7 | Operational considerations | 10.00 | 10.00 | 0.00 |
| 8 | Sustainability | 10.00 | 10.00 | 0.00 |
|  |  | Total Variation |  | 0.00 |

## Criteria

| ID | Name | Mark |
| --- | --- | --- |
| A | Cost Optimization | 4.00 |
| B | Operation Excellence | 23.00 |
| C | Security | 23.00 |
| D | Reliability | 19.00 |
| E | Performance Efficiency | 15.50 |
| F | Sustainability | 7.50 |
| G | Work organization and management | 8.00 |
| H |  |  |
| I |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion A | Total<br>Mark | 4.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A1 | Cost Optimization - Day 1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Knowledge Base: semantic retrieval functional (≥15 successful queries) |  | Reducing operational cost while delivering consistent semantic retrieval at scale | Yes/No | 6 | 1 | 1.00 |  |  |  |
|  |  |  | M | Lambda environment variables configured (at least one) |  | Externalized parameters reduce change-driven redeployment cost | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | S3 Vectors storage used |  | Avoid over-provisioned database for embeddings | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | Lambda timeout optimized (Not default 3 seconds) |  | Right-size function timeouts to avoid excess billed duration | Yes/No | 6 | 1 | 0.50 |  |  |  |
| A2 | Cost Optimization - Day 2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | ECS utilizes Fargate for containers |  | Serverless, pay-per-use container management | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | ElastiCache Redis deployed |  | Enables fast data operations with flexible data structures | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | ECR Lifecycle policy configured |  | Auto-delete unused images to reduce costs | Yes/No | 6 | 1 | 0.50 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion B | Total<br>Mark | 23.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B1 | Operational Excellence - Day 1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | S3 event notification configured (S3→Lambda) |  | Event-driven automation for document ingestion pipeline | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB Stream enabled |  | Change data capture for downstream automation | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | Lambda trigger on DynamoDB Stream configured |  | Automated fraud detection pipeline | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | CloudWatch Log Groups for Lambda functions |  | Centralized operational visibility | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | Bedrock invocation logging enabled |  | AI inference observability and audit | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | Doc processing Success Response Rate (SRR) ≥ 70% |  | Demonstrates a reliable event-driven pipeline with durable failure handling | Yes/No | 7 | 1 | 1.00 |  |  |  |
|  |  |  | M | AgentCore Harness idle ≤ 120s and maxLifetime ≤ 1800s |  | AgentCore Harness compliance | Yes/No | 3 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB deletion protection enabled |  | Prevent accidental data loss | Yes/No | 3 | 1 | 0.50 |  |  |  |
|  |  |  | M | X-Ray tracing enabled for at least one lambda function |  | Active tracing enabled on ≥1 Lambda function in the claim processing pipeline | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB tables created |  | Data store operational | Yes/No | 2 | 1 | 1.00 |  |  |  |
| B2 | Operational Excellence - Day 2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | CodePipeline created and functional |  | CI/CD pipeline automation | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | CodeBuild created and functional |  | Automated build process | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | Trading Platform Application Gateway is healthy (≥25 checks) |  | reporting-gw responds to health check requests with HTTP 200 at least for 25 checks | Yes/No | 3 | 1 | 1.00 |  |  |  |
|  |  |  | M | ECR repository configured |  | Source image version control | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | Trading Platform Concurrent request handling passed (≥25 checks) |  | The trading platform successfully processes simultaneous trade requests without errors | Yes/No | 8 | 1 | 1.00 |  |  |  |
|  |  |  | M | CloudWatch Alarms configured (alarm >=1) |  | Proactive monitoring and alerting | Yes/No | 7 | 1 | 1.00 |  |  |  |
|  |  |  | M | ECS Container Insights enabled |  | Container-level observability | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | VPC endpoints configured (ECR/S3/DynamoDB) |  | Private network path for AWS services | Yes/No | 7 | 1 | 1.00 |  |  |  |
|  |  |  | M | S3 versioning enabled |  | Data protection and rollback | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | ECR image tag immutability enabled |  | Image traceability and consistency | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | ALB access log enabled |  | Traffic visibility and audit trail | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | ECS task definition logging enabled |  | Container log visibility | Yes/No | 7 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB GSI configured |  | Efficient query pattern support | Yes/No | 8 | 1 | 1.00 |  |  |  |
| B3 | Operational Excellence - Day 3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge1 - Where Did My Deployment Go |  |  | All tasks | 3 | 2 | 2.00 |  |  |  |
|  |  |  | M | Challenge2 - We've Been Hacked!!! |  |  | All tasks | 3 | 2 | 2.00 |  |  |  |
|  |  |  | M | Challenge3 - DIT Dynamic Image Transformation System — Emergency Fix |  |  | All tasks | 3 | 3 | 2.00 |  |  |  |
|  |  |  | M | Challenge4 - Mist Ridge Sanctuary: The Missing Animal Records |  |  | All tasks | 3 | 4 | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion C | Total<br>Mark | 23.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1 | Security - Day 1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | WAF enabled (associated with CloudFront/ALB) |  | Web application firewall protection | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Fraud Evidence Successful Processing Cases ≥ 20 |  | Consistent detection proves the multi-agent security layer reliably | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | EC2 deployed in private subnet |  | Compute isolation from public internet | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Knowledge Base vector 1024 dimension |  | Knowledge Base vector storage configured with 1024 dimensions | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB encryption enabled |  | Database encryption at rest | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Guardrails PII block (5 types) |  | AI safety - PII blocking | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | Guardrail has ≥7 PII ANONYMIZE types |  | AI safety - comprehensive content filtering | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Guardrail has ≥2 topic DENY rules |  | AI safety — topic-based denial policies | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | WAF rate-based rule configured |  | Absorb abusive request floods at the edge | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | CloudFront ViewerProtocolPolicy enforces HTTPS redirect |  | All viewer-facing HTTP requests must be redirected to HTTPS before serving any content | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Customer-managed KMS key on sensitive claims data |  | Carrier-controlled keys for PII vault (beyond AWS-owned default) | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | Same Guardrail applied on fraud path and Web QA |  | Fraud Harness/adapter environment and Web config.json both reference the same Guardrail | Yes/No | 4 | 1 | 1.00 |  |  |  |
| C2 | Security - Day2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Pre-trade risk enforcement passed (≥60 checks) |  | The risk-svc correctly approves normal trades and rejects over-limit trades | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | No inbound rule from 0.0.0.0/0 in SG |  | Network security hardening | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | Secrets Manager used for credentials |  | Secure credential management | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | S3 encryption enabled |  | Data-at-rest protection | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | RDS Deletion Protection enabled |  | Prevent accidental database deletion | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | RDS encryption at rest enabled |  | Database encryption at rest | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | End-to-end trade lifecycle passed (≥120 transactions) |  | A trade request completes the full lifecycle | Yes/No | 4 | 1 | 1.00 |  |  |  |
| C3 | Security - Day 3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge5 - Connected Vehicle Application: Expert CloudWatch Log Analytics Challenge |  | All tasks completed, full (2 marks); deduct 0.5 for each incomplete task. | All tasks | 3 | 3 | 2.00 |  |  |  |
|  |  |  | M | Challenge6 - Cross-Border E-Commerce Platform Multi-VPC Network & Security Troubleshooting |  | All tasks completed, full (2 marks); deduct 0.5 for each incomplete task. | All tasks | 4 | 3 | 2.00 |  |  |  |
|  |  |  | M | Challenge7 - Task 1 - EchoCast Media Video-to-Podcast — Serverless Audio/Video Processing Pipeline |  |  | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge7 - Task 2 - EchoCast Media Video-to-Podcast — Serverless Audio/Video Processing Pipeline |  |  | Yes/No | 4 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge7 - Taks 3 - EchoCast Media Video-to-Podcast — Serverless Audio/Video Processing Pipeline |  |  | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | Complete Quest task4 (CloudWatch Alarms and SNS Alert Tracking Closed Loop) |  | Security implementation in IoT platform | Yes/No | 3 | 1 | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion D | Total<br>Mark | 19.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Reliability - Day 1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | EC2 multi-AZ deployment |  | High availability across Availability Zones | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Fraud detection: end-to-end pipeline functional (≥20 case) |  | Proves the event-driven chain is resilient | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | Auto Scaling Group configured |  | Automatic capacity management | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | ASG health check type = ELB |  | Application-aware health monitoring | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | Cloudwatch Dashboard Widget Count >=4 |  | consolidate cross-service metrics into a single view for rapid fault diagnosis. | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | DynamoDB PITR enabled |  | Point-in-time recovery for data protection | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | Lambda durable failure destination (DLQ or On-Failure) |  | Failed invocation handling | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | ASG target tracking on ALBRequestCountPerTarget |  | Fleet scales with measured load-balancer request pressure | Yes/No | 2 | 1 | 0.50 |  |  |  |
| D2 | Reliability - Day 2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | ECS tasks multi-AZ deployment |  | Container high availability | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | ECS circuit breaker enabled |  | Auto rollback on deployment failure | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | ECS Service Connect configured |  | Service discovery and resilient communication | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | Automated trading-engine CICD deployment successful (≥5 versions) |  | Validates that the automated pipeline can detect, build, and deploy binary changes end-to-end | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | CloudFront distribution deployed |  | Static content delivered via CDN for low-latency global access | Yes/No | 8 | 1 | 0.50 |  |  |  |
|  |  |  | M | ECR repository policy configured |  | Reliable image access management | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | Module A: Web Service Success Response Rate (SRR) |  | SRR >= 90%, 2 marks | SRR  | 3 | 5 | 2.00 |  |  |  |
|  |  |  |  |  |  | SRR >= 80% & < 90%, 1.5 marks |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR >= 70% & < 80%, 1 mark |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR >= 60% & < 70%, 0.5 mark |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR < 60%, 0 mark |  |  |  |  |  |  |  |
| D3 | Reliability - Day 3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge8 - Task 1 - SwiftLogistics Real-Time Package Tracking Platform — CloudFormation & Custom Resource Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge8 - Taks 2 - SwiftLogistics Real-Time Package Tracking Platform — CloudFormation & Custom Resource Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge8 - Task 3 - SwiftLogistics Real-Time Package Tracking Platform — CloudFormation & Custom Resource Challenge |  |  | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | Challenge9 - Task 1 - CloudVote Platform Operations Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge9 - Task 2 - CloudVote Platform Operations Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge9 - Task 3 - CloudVote Platform Operations Challenge |  |  | Yes/No | 5 | 1 | 1.00 |  |  |  |
|  |  |  | M | Challenge10 - Task 1 - Agentic Snake Cup — GenAI Agent Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge10 - Task 2 - Agentic Snake Cup — GenAI Agent Challenge |  |  | Yes/No | 5 | 1 | 0.50 |  |  |  |
|  |  |  | M | Challenge10 - Task 3 - Agentic Snake Cup — GenAI Agent Challenge |  |  | Yes/No | 5 | 1 | 1.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion E | Total<br>Mark | 15.50 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | Performance Efficiency - Day 1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Guardrail grounding and relevance thresholds both ≥0.7 |  | Gate out low-confidence AI responses to save downstream compute | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | CloudFront cache policy optimized |  | Efficient caching strategy | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | Knowledge Base embedding model = Titan Embed V2 |  | Optimal embedding quality for retrieval | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | CloudFront origin lockdown (custom header enforced at ALB) |  | Origin rejects traffic that did not arrive via the CDN | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | Knowledge Base chunking strategy = 512 tokens / 20% overlap |  | Optimal chunk size for retrieval quality | Yes/No | 6 | 1 | 0.50 |  |  |  |
|  |  |  | M | AgentCore Harness ready |  | Router-style agent collaboration for fraud workflow | Yes/No | 6 | 1 | 1.00 |  |  |  |
|  |  |  | M | ≥2 specialist collaborator agents configured |  | Specialist agents under supervisor for multi-dimension analysis | Yes/No | 6 | 1 | 0.50 |  |  |  |
| E2 | Performance Efficiency - Day 2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | CloudFront multi-origin routing configured |  | API requests routed to backend origin via path-based cache behavior | Yes/No | 4 | 1 | 1.00 |  |  |  |
|  |  |  | M | EventBridge custom event bus configured |  | Event-driven async processing | Yes/No | 3 | 1 | 0.50 |  |  |  |
|  |  |  | M | DynamoDB on-demand capacity mode |  | Auto-scaling for variable workloads | Yes/No | 3 | 1 | 0.50 |  |  |  |
|  |  |  | M | SQS queue configured |  | Asynchronous decoupled communication | Yes/No | 2 | 1 | 0.50 |  |  |  |
|  |  |  | M | RDS PostgreSQL deployed |  | Reliable relational data store | Yes/No | 3 | 1 | 0.50 |  |  |  |
|  |  |  | M | Module B: Trading Platform Service Success Response Rate (SRR) |  | SRR >= 90%, 2 marks | SRR | 3 | 5 | 2.00 |  |  |  |
|  |  |  |  |  |  | SRR >= 80% & < 90%, 1.5 marks |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR >= 70% & < 80%, 1 mark |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR >= 60% & < 70%, 0.5 mark |  |  |  |  |  |  |  |
|  |  |  |  |  |  | SRR < 60%, 0 mark |  |  |  |  |  |  |  |
|  |  |  | M | RDS Multi-AZ enabled |  | Database high availability | Yes/No | 3 | 1 | 0.50 |  |  |  |
| E3 | Performance Efficiency - Day 3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Quest task2 (Stream Processing and Device State Machine) |  | Performance-efficient stream processing | Yes/No | 1 | 1 | 2.00 |  |  |  |
|  |  |  | M | Quest task3 (S3 Partitioned Archive and Athena Ad-hoc Analytics) |  | Efficient data analytics pipeline | Yes/No | 7 | 1 | 2.00 |  |  |  |
|  |  |  | M | Quest task5 (Device Degradation Trend Analysis and Predictive Maintenance) |  | Observable and performant monitoring | Yes/No | 6 | 1 | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion F | Total<br>Mark | 7.50 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F1 | Sustainability - Day1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Web QA Success Response Rate (SRR) ≥ 90% |  | High SRR proves efficient resource utilization | Yes/No | 8 | 1 | 1.00 |  |  |  |
|  |  |  | M | Bedrock model compliance (only Nova+Titan) |  | Reduce model diversity overhead | Yes/No | 8 | 1 | 0.50 |  |  |  |
| F2 | Sustainability - Day2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | S3 lifecycle policy configured |  | Auto-tier data to reduce storage footprint | Yes/No | 8 | 1 | 1.00 |  |  |  |
|  |  |  | M | Module A: API serves correct quotes consistently (minimum 30 checks) |  | Validates a fully serverless architecture that eliminates idle compute, reducing cost | Yes/No | 8 | 1 | 1.00 |  |  |  |
|  |  |  | M | Private API Gateway used |  | Keeping inter-service traffic off the public internet. | Yes/No | 8 | 1 | 1.00 |  |  |  |
|  |  |  | M | RDS backup retention > 7 days |  | Long-term data availability | Yes/No | 8 | 1 | 1.00 |  |  |  |
| F3 | Sustainability - Day3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Quest task1 (IoT Data Ingestion and Streaming Bus) |  | Sustainable IoT data ingestion design | Yes/No | 8 | 1 | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion G | Total<br>Mark | 8.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | Work organization and management - Day1 | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance - Well Architect scoreboard (Day 1) |  | Player ranking: Full(2) rank 1-3; Half(1) rank 4-6; Quarter(0.5) rank 7-10 |  | 1 | 6 | 2.00 |  |  |  |
| G2 | Work organization and management - Day2 | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance - Well Architect scoreboard (Day 2) |  | Player ranking: Full(2) rank 1-3; Half(1) rank 4-6; Quarter(0.5) rank 7-10 |  | 1 | 6 | 2.00 |  |  |  |
| G3 | Work organization and management - Day3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance - Troubleshooting scoreboard |  | Player ranking: Full(2) rank 1-3; Half(1) rank 4-6; Quarter(0.5) rank 7-10 |  | 1 | 6 | 2.00 |  |  |  |
| G4 | Work organization and management - Day3 | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance - Quest scoreboard |  | Player ranking: Full(2) rank 1-3; Half(1) rank 4-6; Quarter(0.5) rank 7-10 |  | 1 | 6 | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion H | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion I | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |  | Competition | Total<br>Mark | 100.00 |

## Calculations

```text
Pass Fail	PASS_FAIL	True			
number completed 5	NUMBER_COMPLETED	True	NUM_POSSIBLE:::5.00000000#x~x#		8e5af855a72ab6cb16b064a59cbea7fd
Tasks Completed (deduct 0.5)	CHOICE	True	CHOICE1_DEDUCTION:::0.00000000#x~x##-#CHOICE1_LABEL:::#x~x#All tasks completed#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#1 task not completed#-#CHOICE3_DEDUCTION:::1.00000000#x~x##-#CHOICE3_LABEL:::#x~x#2 tasks not completed#-#CHOICE4_DEDUCTION:::1.50000000#x~x##-#CHOICE4_LABEL:::#x~x#3 tasks not completed#-#CHOICE5_DEDUCTION:::2.00000000#x~x##-#CHOICE5_LABEL:::#x~x#4 tasks not completed#-#DEDUCTION_TYPE:::#x~x#UNIT		66e821d81efbd00705f0829a5e82dfc1
	CHOICE	False	CHOICE1_DEDUCTION:::0.00000000#x~x##-#CHOICE1_LABEL:::#x~x#All tasks completed#-#CHOICE2_DEDUCTION:::1.00000000#x~x##-#CHOICE2_LABEL:::#x~x#1 task not completed#-#CHOICE3_DEDUCTION:::2.00000000#x~x##-#CHOICE3_LABEL:::#x~x#2 tasks not completed#-#DEDUCTION_TYPE:::#x~x#UNIT		753769769877563c90b19c3e1803c970
SRR	CHOICE	True	CHOICE1_DEDUCTION:::0.00000000#x~x##-#CHOICE1_LABEL:::#x~x#SRR >= 90%#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#SRR >= 80% & < 90%#-#CHOICE3_DEDUCTION:::1.00000000#x~x##-#CHOICE3_LABEL:::#x~x#SRR >= 70% & < 80%#-#CHOICE4_DEDUCTION:::1.50000000#x~x##-#CHOICE4_LABEL:::#x~x#SRR >= 60% & < 70%#-#CHOICE5_DEDUCTION:::2.00000000#x~x##-#CHOICE5_LABEL:::#x~x#SRR < 60%#-#DEDUCTION_TYPE:::#x~x#UNIT		fd8959e5b9812204fc6fd48dc3942e07
Player Ranking	CHOICE	True	CHOICE1_DEDUCTION:::0.00000000#x~x##-#CHOICE1_LABEL:::#x~x#Full Rank 1-3#-#CHOICE2_DEDUCTION:::50.00000000#x~x##-#CHOICE2_LABEL:::#x~x#Half Rank 4-6#-#CHOICE3_DEDUCTION:::75.00000000#x~x##-#CHOICE3_LABEL:::#x~x#Quarter Rank 7-10#-#CHOICE4_DEDUCTION:::100.00000000#x~x##-#CHOICE4_LABEL:::#x~x#Rank over 11+#-#DEDUCTION_TYPE:::#x~x#PERCENT		d4c32daf2058cda9ca4a995a0f9ba67c
```
