# 53 Cloud Computing

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A1 | Cost Optimization - Day 1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is Lifecycle Configuration set for S3 |  | Optimize storage costs, automate data management | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Does APIGateway has tag |  | Tags in APIGateway facilitate efficient resource management, cost allocation | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Is AWS Batch used |  | Dynamically provisioning the optimal quantity and type of compute resources for batch job | Yes/No | 6 | 1 | 1.00 |
|  |  |  | M | Cost Ratio rate of the solution |  | Ratio of recommended deployment:Full (2 marks) if   .2 <= [CostRatio] <= 1.0Half (1 mark) if   1 < [CostRatio] <= 2.0Partial (0.5 mark) if   2 < [CostRatio] <= 3.0 | .2<=[CR]<=1.0 | 6 | 2 | 2.00 |
| A2 | Cost Optimization - Day 2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Does ECS utilizes Fargate for running containers |  | Seamless, scalable, and cost efficient container management solution | Yes/No | 6 | 1 | 1.00 |
|  |  |  | M | Does Lambda function has tag |  | Tags in Lambda functions facilitate efficient resource management, cost allocation | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Is Lifecycle Configuration set for ECR repository |  | Helps reduce costs by automatically deleting unused images | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Cost Ratio rate of the solution |  | Ratio of recommended deployment:Full (2 marks) if   .2 <= [CostRatio] <= 1.0Half (1 mark) if   1 < [CostRatio] <= 2.0Partial (0.5 mark) if   2 < [CostRatio] <= 3.0 | .2<=[CR]<=1.0 | 6 | 2 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B1 | Operational Excellence - Day 1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is EventBridge Configured with Scheduler |  | Managing scheduled tasks and event-driven workflows | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Has AWS Batch Successfully Executed |  | Efficiently manage batch computing workloads | Yes/No | 7 | 1 | 1.00 |
|  |  |  | M | Is S3 versioning enabled |  | Enhanced data protection and management capabilities | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Does VPC Peering exist |  | Create a cohesive and secure network architecture that spans multiple VPCs | Yes/No | 7 | 1 | 1.00 |
|  |  |  | M | Is DynamoDB deletion protection is enabled |  | Prevents accidental deletion of  tables, ensuring data safety and continuity | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Whether ECR image Tag is imutable |  | Ensure consistency and traceability by preventing changes to critical resource metadata | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Does DynamoDB have tags |  | Tags in DynamoDB facilitate efficient resource management, cost allocation | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | CodePipeline is created and used successfully |  | Automation of application deployment with CodePipeline | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | Is ECR endpoint configured |  | ECR Endpoint is secured and configured | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | Is DynamoDB used? |  | DynamoDB Table is created | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | CodeDeploy is created and used successfully |  | Automation of application deployment with CodeDeploy | Yes/No | 2 | 1 | 0.50 |
| B2 | Operational Excellence - Day 2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is S3 versioning enabled |  | Protects against accidental data loss | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Does VPC has tag |  | Tagging a VPC enables better organization, management, and cost tracking | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Whether ECR image Tag is imutable |  | Ensure consistency and traceability by preventing changes to critical resource metadata | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Does Guardduty has tag |  | Enhances organization and visibility, facilitating easier management and prioritization of alerts | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Is ECR endpoint configured |  | Ensuring efficient, secure, and reliable access to container images. | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Is DynamoDB endpoint configured |  | Improves operational excellence by ensuring high availability, scalability, and optimized access to database resources. | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | Is S3 endpoint configured |  | Ensuring efficient, secure, and reliable access to storage resources. | Yes/No | 7 | 1 | 0.50 |
|  |  |  | M | CodePipeline is created and used successfully |  | Automation of application deployment with CodePipeline | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | CodeBuild is created and used successfully |  | Automation of application deployment with CodeBuild | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | Is DynamoDB used? |  | DynamoDB Table is created | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | CodeDeploy is created and used successfully |  | Automation of application deployment with CodeDeploy | Yes/No | 2 | 1 | 0.50 |
|  |  |  | M | Is ALB log enabled |  | Providing valuable insights into traffic patterns, helping to optimize application performance | Yes/No | 7 | 1 | 1.00 |
|  |  |  | M | Whether Kinesis Analysis has tag |  | Enabling cost allocation, resource management, and compliance tracking across operational workflows | Yes/No | 7 | 1 | 1.00 |
| B3 | Operational Excellence - Day 3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge1 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |
|  |  |  | M | Challenge2 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |
|  |  |  | M | Challenge3 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |
|  |  |  | M | Challenge4 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1 | Security - Day 1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is the DynamoDB table encrypted |  | Enhance the security of Dynamodb data transfer | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is S3 Encryption enabled |  | Provides a foundation for secure data storage and management in the cloud | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is WAF configured |  | Enhances security by protecting your applications from common web exploits and vulnerabilities | Yes/No | 4 | 1 | 2.00 |
|  |  |  | M | Are ECR Resource Policies Being Used |  | Secure access to your container images | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is RDS Deletion Protection enabled |  | Prevents accidental deletion of the database, ensuring operational continuity | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Does Codepipeline have approval stage |  | Enhances control and security by allowing manual verification and approval before progressing | Yes/No | 4 | 1 | 0.50 |
|  |  |  | M | Is DynamoDB deletion protection is enabled |  | Prevents accidental deletion of  tables, ensuring data safety and continuity. | Yes/No | 4 | 1 | 0.50 |
| C2 | Security - Day2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | No inbound rule allow traffic from SSH port in Security Group |  | Enhances network security by reducing exposure to potential unauthorized access | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | No inbound rule of Security Group allow traffic from 0.0.0.0/0 |  | Enhances network security by reducing exposure to potential unauthorized access | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is S3 encrytion enabled |  | Enhances data security by protecting stored objects from unauthorized access or breaches | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is GuardDuty enabled |  | Enhances AWS security by continuously monitoring for malicious activity | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is Kinesis Data Streams encryption enabled |  | Ensures data confidentiality and integrity, safeguarding sensitive information transmitted | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Is RDS Deletion Protection enabled |  | Prevents accidental deletion of the database, ensuring operational continuity | Yes/No | 4 | 1 | 1.00 |
|  |  |  | M | Does Codepipeline have approval stage |  | Enhances control and security by allowing manual verification and approval before progressing | Yes/No | 4 | 1 | 0.50 |
|  |  |  | M | Is DynamoDB deletion protection is enabled |  | Prevents accidental deletion of  tables, ensuring data safety and continuity. | Yes/No | 4 | 1 | 0.50 |
| C3 | Security - Day 3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge5 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 4 | 3 | 2.00 |
|  |  |  | M | Challenge6 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 4 | 3 | 2.00 |
|  |  |  | M | Challenge7 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 4 | 3 | 2.00 |
|  |  |  | M | Complete task3 of Cloud Questing Challenge |  | Enhance security through advanced measures provided by cloud service providers | Yes/No | 2 | 1 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Reliability - Day 1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is the DynamoDB table backed up |  | Ensures data recovery and protection against accidental deletions or corruption | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Is VPC FlowLog enabled |  | Provides detailed visibility into network traffic | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Is RDS config logs |  | Enhances reliability by enabling continuous monitoring and quick identification of database issues | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Whether deletion protection is enabled for DynamoDB table |  | Prevents accidental loss of critical data | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Success Respose Rate (SRR) >= 90% |  | High SRR improve customer satisfaction | SRR >= 90% | 2 | 4 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 80% |  | High SRR improve customer satisfaction | SRR >= 80% | 2 | 5 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 70% |  | High SRR improve customer satisfaction | SRR >= 70% | 2 | 6 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 60% |  | High SRR improve customer satisfaction | SRR >= 60% | 2 | 7 | 0.50 |
| D2 | Reliability - Day 2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is VPC FlowLog enabled |  | Provides detailed visibility into network traffic | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Is CloudWatch Alarm enabled |  | Ensures real-time monitoring and alerts for system reliability | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Is ECS Container Insight enabled |  | Allows for detailed monitoring and troubleshooting of containerized applications | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Whether ECS has AutoScaling Policy (Tasks >= 2) |  | Ensures high reliability by maintaining optimal task availability to handle varying loads | Yes/No | 5 | 1 | 1.00 |
|  |  |  | M | Is ECS Task Definition logging enabled |  | Ensures effective monitoring and troubleshooting of containerized applications | Yes/No | 5 | 1 | 0.50 |
|  |  |  | M | Whether ECR has policy |  | Ensures reliable management of container image access | Yes/No | 5 | 1 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 90% |  | High SRR improve customer satisfaction | SRR >= 90% | 2 | 4 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 80% |  | High SRR improve customer satisfaction | SRR >= 80% | 2 | 5 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 70% |  | High SRR improve customer satisfaction | SRR >= 70% | 2 | 6 | 0.50 |
|  |  |  | M | Success Respose Rate (SRR) >= 60% |  | High SRR improve customer satisfaction | SRR >= 60% | 2 | 7 | 0.50 |
| D3 | Reliability - Day 3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge8 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 5 | 3 | 2.00 |
|  |  |  | M | Challenge9 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 5 | 3 | 2.00 |
|  |  |  | M | Challenge10 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 5 | 3 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | Performancre Efficiency - Day 1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Dynamodb capacity mode (On-demand/Provisioned) |  | Allows for predictable performance with defined throughput | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | API Gateway active tracing by X-Ray |  | Providing detailed insights into request latency and identifying performance bottlenecks | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Is ECS Service Being Used |  | Automating deployment, scaling, and management of containerized applications | Yes/No | 6 | 1 | 0.50 |
| E2 | Performancre Efficiency - Day 2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is CloudFront in use |  | Caching content closer to users, reducing latency and enhancing scalability | Yes/No | 6 | 1 | 0.50 |
|  |  |  | M | Is ALB in use |  | Intelligently distributing incoming application traffic across multiple targets | Yes/No | 3 | 1 | 0.50 |
|  |  |  | M | API Gateway active tracing by X-Ray |  | Providing detailed insights into request latency and identifying performance bottlenecks | Yes/No | 3 | 1 | 0.50 |
|  |  |  | M | Is Kinesis Analysis in use |  | Enabling real-time analysis of streaming data, facilitating timely insights | Yes/No | 3 | 1 | 0.50 |
|  |  |  | M | Is Kinesis Data Stream in use |  | Enabling real-time ingestion and processing of large-scale data streams | Yes/No | 3 | 1 | 0.50 |
|  |  |  | M | Is Kinesis Data Stream provisioned shard = 1 |  | Optimizes performance efficiency by providing cost-effective data ingestion and processing capabilities | Yes/No | 3 | 1 | 0.50 |
|  |  |  | M | DynamoDB TTL is enabled |  | Optimizing storage and improving application performance | Yes/No | 3 | 1 | 0.50 |
| E3 | Performancre Efficiency - Day 3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Challenge11 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |
|  |  |  | M | Challenge12 |  | Completed with 0 clues, full (2 marks) deduct 0.5 for each addtional clue used. | 0 | 3 | 3 | 2.00 |
|  |  |  | M | Finish task2 of Cloud Questing challenge |  | Enhances performance efficiency by ensuring reliable execution of cloud-based operations | Yes/No | 1 | 1 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| F1 | Sustainability - Day1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is Parameter Store Intelligent-Tiering enabled |  | Improves sustainability by automatically optimizing storage costs, reducing operational overhead | Yes/No | 8 | 1 | 1.00 |
|  |  |  | M | Is the backup retention period for the RDS database more than 7 days |  | Enhances sustainability by ensuring long-term data availability and recovery options | Yes/No | 8 | 1 | 1.00 |
| F2 | Sustainability - Day2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Is S3 lifecycle enabled |  | Reducing storage costs and environmental impact through efficient data lifecycle management | Yes/No | 8 | 1 | 2.00 |
|  |  |  | M | Is application running on ECS |  | Reducing server idle time, and minimizing energy consumption | Yes/No | 8 | 1 | 1.00 |
|  |  |  | M | Is the backup retention period for the RDS database more than 7 days |  | Enhances sustainability by ensuring long-term data availability and recovery options | Yes/No | 8 | 1 | 1.00 |
|  |  |  | M | Is GuardDutyFindingExport enabled |  | Promoting resource conservation through streamlined operations | Yes/No | 8 | 1 | 2.00 |
| F3 | Sustainability - Day3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Finish task1 of Cloud Questing challenge |  | Promoting efficient operational practices, thereby minimizing environmental impact | Yes/No | 8 | 1 | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSOS Section | Calculation Row <br>(Export only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G1 | Work organization and management - Day1 | 1 |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance measured by system score board (Well Architecting 1) |  | Player ranking:<br>Full (2 marks) if players ranking 1 to 3 on the score board <br>Half (1 mark) if players ranking 4 to 6 on the score board<br>Partial (0.5 mark) if players ranking 7 to 10 on the scored board |  | 1 | 8 | 2.00 |
| G2 | Work organization and management - Day2 | 2 |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance measured by system score board (Well Architecting 2) |  | Player ranking:<br>Full (2 marks) if players ranking 1 to 3 on the score board <br>Half (1 mark) if players ranking 4 to 6 on the score board<br>Partial (0.5 mark) if players ranking 7 to 10 on the scored board |  | 1 | 8 | 2.00 |
| G3 | Work organization and management - Day3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance measured by system score board (Troubleshooting) |  | Player ranking:<br>Full (2 marks) if players ranking 1 to 3 on the score board <br>Half (1 mark) if players ranking 4 to 6 on the score board<br>Partial (0.5 mark) if players ranking 7 to 10 on the scored board |  | 1 | 8 | 2.00 |
| G4 | Work organization and management - Day3 | 3 |  |  |  |  |  |  |  |  |
|  |  |  | M | Overall performance measured by system score board (Cloud Questing) |  | Player ranking:<br>Full (2 marks) if players ranking 1 to 3 on the score board <br>Half (1 mark) if players ranking 4 to 6 on the score board<br>Partial (0.5 mark) if players ranking 7 to 10 on the scored board |  | 1 | 8 | 2.00 |

## Calculations

```text
Pass/Fail	PASS_FAIL	True	
Full/Half/Quarter 2 Marks	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE3_LABEL:::#x~x#Quarter Marks - 2 < [CR] <= 3#-#CHOICE4_DEDUCTION:::2.00000000#x~x##-#CHOICE4_LABEL:::#x~x#No marks [CR] > 3#-#CHOICE2_DEDUCTION:::1.00000000#x~x##-#CHOICE2_LABEL:::#x~x#Half Marks - 1 < [CR] <= 2#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#Full Marks - .2 <= [CR] <= 1#-#CHOICE3_DEDUCTION:::1.50000000#x~x#
Clues Used	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE3_LABEL:::#x~x#2 clues used#-#CHOICE4_DEDUCTION:::1.50000000#x~x##-#CHOICE4_LABEL:::#x~x#3 clues used#-#CHOICE5_DEDUCTION:::2.00000000#x~x##-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#1 clues used#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE5_LABEL:::#x~x#More than 3 clues or no attempt#-#CHOICE1_LABEL:::#x~x#0 clues used#-#CHOICE3_DEDUCTION:::1.00000000#x~x#
SRR >=90%	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#SRR<90%#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#SRR >=90%
SRR >=80%	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#SRR<80%#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#SRR >=80%
SRR >=70%	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#SRR<70%#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#SRR >=70%
SRR >= 60%	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE2_DEDUCTION:::0.50000000#x~x##-#CHOICE2_LABEL:::#x~x#SRR < 60%#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#SRR >= 60%
Player Ranking	CHOICE	True	DEDUCTION_TYPE:::#x~x#UNIT#-#CHOICE3_LABEL:::#x~x#Quarter marks if players rank 7 to 10#-#CHOICE4_DEDUCTION:::2.00000000#x~x##-#CHOICE4_LABEL:::#x~x#No marks if players rank 11 and above#-#CHOICE2_DEDUCTION:::1.00000000#x~x##-#CHOICE2_LABEL:::#x~x#Half marks if players rank 4 to 6#-#CHOICE1_DEDUCTION:::0E-8#x~x##-#CHOICE1_LABEL:::#x~x#Full marks if players rank 1 to 3#-#CHOICE3_DEDUCTION:::1.50000000#x~x#
```
