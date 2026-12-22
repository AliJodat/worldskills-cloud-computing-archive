# 53 Cloud Computing

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| A1 | Cost Optimization - Day 1 | 1 |  |  |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 3.0 |  | 0.50 |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 2.0 |  | 1.00 |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 1.0 |  | 1.50 |
|  |  |  | M | Use of application caching solution. | Has CloudFront been configured? |  | 2.00 |
| A2 | Cost Optimization - Day 2 | 2 |  |  |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 1.2 |  | 0.50 |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 0.7 |  | 1.00 |
|  |  |  | M | Ratio of overall load to infrastructure deployment size | Ratio of recommended deployment size to actual. Full marks if   .2 <= [CostRatio] <= 0.4 |  | 1.50 |
|  |  |  | M | Use of application caching solution. | Has CloudFront been configured? |  | 2.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| B1 | Operational Excellence - Day 1 | 1 |  |  |  |  |  |
|  |  |  | M | Recover more easily from both unintended user actions and application failures | Is S3 bucket versioning enabled ? | Yes/No | 0.50 |
|  |  |  | M | Convenient to troubleshoot network problems | Is VPC flow log enabled ? | Yes/No | 1.00 |
|  |  |  | M | Effient way to categorize resources in different ways | Is EC2 instance tagged ? | Yes/No | 0.50 |
|  |  |  | M | Shorten system boot time | Is there any self baked AMI ? | Yes/No | 1.00 |
|  |  |  | M | Cloudwatch Alarm to monitor instance status | Has Cloudwatch alarm defined mean full marks, No Cloudwatch alarm defined mean zero mark | Yes/No | 1.00 |
| B2 | Operational Excellence - Day 2 | 2 |  |  |  |  |  |
|  |  |  | M | Recover more easily from both unintended user actions and application failures | Is S3 bucket versioning enabled ? | Yes/No | 0.50 |
|  |  |  | M | Convenient to troubleshoot network problems | Is VPC flow log enabled ? | Yes/No | 1.00 |
|  |  |  | M | Effient way to categorize resources in different ways | Is EC2 instance tagged ? | Yes/No | 0.50 |
|  |  |  | M | Use network sharing file system | Is EFS used ? | Yes/No | 0.50 |
|  |  |  | M | Sufficient logging for key EKS components | Is there at least 1 EKS logging type exsiting ? | Yes/No | 0.50 |
|  |  |  | M | Cloudwatch Alarm to monitor instance status | Has Cloudwatch alarm defined mean full marks, No Cloudwatch alarm defined mean zero mark |  | 1.00 |
| B3 | Operational Excellence - Day 3 | 3 |  |  |  |  |  |
|  |  |  | M | Challenge1 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge1 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge1 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge1 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge2 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge2 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge2 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge2 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge3 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge3 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge3 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge3 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
| B4 | Operational Excellence - Day 4 | 4 |  |  |  |  |  |
|  |  |  | M | Challenge4 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge4 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge4 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge4 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| C1 | Security - Day 1 | 1 |  |  |  |  |  |
|  |  |  | M | Assign resources least-privilege security policies and permissions | Is there less than 2 securiy groups having ingress rule which source is 0.0.0.0/0 ? | Yes/No | 0.50 |
|  |  |  | M | Assign resources least-privilege security policies and permissions | Is there securiry group open port 22 to internet ? | Yes/No | 0.50 |
|  |  |  | M | Database security | Is DynamoDB  encryption enabled? | Yes/No | 0.50 |
|  |  |  | M | Better isolation for computing instances | Is EC2 (besides bastion host) in private subnets ? | Yes/No | 0.50 |
|  |  |  | M | Data encryption | Is S3 bucket encryption enabled ? | Yes/No | 0.50 |
|  |  |  | M | Data encryption in flight | HTTPS URL submitted mean full marks, HTTP URL submitted mean zero mark |  | 0.50 |
|  |  |  | J | Assign resources least-privilege security policies and permissions |  |  | 0.50 |
|  |  |  |  |  | All services (S3 and instances) are utilizing defined and recommended security policies |  |  |
|  |  |  |  |  | Only Instances are utilizing defined security policies |  |  |
|  |  |  |  |  | Only S3 are utilizing defined security policies |  |  |
|  |  |  |  |  | No definied security policies |  |  |
| C2 | Security - Day 2 | 2 |  |  |  |  |  |
|  |  |  | M | Assign resources least-privilege security policies and permissions | Is there less than 2 securiy groups having ingress rule which source is 0.0.0.0/0 ? | Yes/No | 0.50 |
|  |  |  | M | Assign resources least-privilege security policies and permissions | Is there securiry group open port 22 to internet ? | Yes/No | 0.50 |
|  |  |  | M | Data encryption | Is S3 bucket encryption enabled ? | Yes/No | 0.50 |
|  |  |  | M | Limit the impact in the case of a leaked secret | Secret rotation enabled for the secrets in secret manager | Yes/No | 0.50 |
|  |  |  | M | API server endpoint access | API server endpoint access (public & private) | Yes/No | 0.50 |
|  |  |  | M | Data encryption in flight | HTTPS URL submitted mean full marks, HTTP URL submitted mean zero mark |  | 0.50 |
|  |  |  | J | ECR security configration |  |  | 0.50 |
|  |  |  |  |  | ECR image tag immutable, Image scanning, Encryption (3/3) |  |  |
|  |  |  |  |  | ECR image tag immutable, Image scanning, Encryption (2/3) |  |  |
|  |  |  |  |  | ECR image tag immutable, Image scanning, Encryption (1/3) |  |  |
|  |  |  |  |  | No definied security policies |  |  |
| C3 | Security - Day 3 | 3 |  |  |  |  |  |
|  |  |  | M | Challenge5 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge5 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge5 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge5 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge6 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge6 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge6 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge6 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge7 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge7 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge7 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge7 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
| C4 | Security - Day 4 | 4 |  |  |  |  |  |
|  |  |  | M | Challenge8 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge8 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge8 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge8 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge9 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge9 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge9 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge9 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge10 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge10 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge10 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge10 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| D1 | Reliability - Day 1 | 1 |  |  |  |  |  |
|  |  |  | M | Better isolation and reduce blast radius | Are multi subnets defined accros Azs ? | Yes/No | 0.50 |
|  |  |  | M | Application able to serve public traffic across multiple local networks | Are there multiple subnets in application deployment? | Yes/No | 0.50 |
|  |  |  | M | Efficiently distributing incoming network traffic | Is ALB used ? | Yes/No | 0.50 |
|  |  |  | M | Transaction timeout response rate per day | Total network request timeouts<br>< 10% receives full marks; < 20% receives half marks; < 40% receives quarter marks | Check timeout rate | 1.00 |
|  |  |  | M | Data Reliability | Is DynamoDB has backup configured | Yes/No | 1.00 |
|  |  |  | J | Computing instances reliability and scalability |  |  | 1.00 |
|  |  |  |  |  | ASG used and has target tracing policy and scale based on alb requests |  |  |
|  |  |  |  |  | ASG used and has target tracing policy |  |  |
|  |  |  |  |  | ASG is used |  |  |
|  |  |  |  |  | ASG not used |  |  |
| D2 | Reliability - Day 2 | 2 |  |  |  |  |  |
|  |  |  | M | Better isolation and reduce blast radius | Are multi subnets defined accros Azs ? | Yes/No | 0.50 |
|  |  |  | M | Application able to serve public traffic across multiple local networks | Are there multiple subnets in application deployment? | Yes/No | 0.50 |
|  |  |  | M | Efficiently distributing incoming network traffic | Is ALB used ? | Yes/No | 0.50 |
|  |  |  | M | Transaction timeout response rate per day | Total network request timeouts<br>< 10% receives full marks; < 20% receives half marks; < 40% receives quarter marks | Check timeout rate | 1.00 |
|  |  |  | M | Data Reliability | Has RDS backup been configured? | Yes/No | 1.00 |
|  |  |  | J | Computing instances reliability and scalability |  |  | 1.00 |
|  |  |  |  |  | ASG used and has target tracing policy and scale based on alb requests |  |  |
|  |  |  |  |  | ASG used and has target tracing policy |  |  |
|  |  |  |  |  | ASG is used |  |  |
|  |  |  |  |  | ASG not used |  |  |
| D3 | Reliability - Day 3 | 3 |  |  |  |  |  |
|  |  |  | M | Challenge11 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge11 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge11 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge11 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
| D4 | Reliability - Day 4 | 4 |  |  |  |  |  |
|  |  |  | M | Challenge12 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge12 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge12 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge12 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge13 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge13 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge13 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge13 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| E1 | Performancre Efficiency - Day 1 | 1 |  |  |  |  |  |
|  |  |  | M | Daily overall response time average | If less than 4 seconds mean full marks | < 4 seconds | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=90% (Availability) | Availability >90% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=80% (Availability) | Availability 80% ~ 90% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=70% (Availability) | Availability 70% ~ 80% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=60% (Availability) | Availability 60% ~ 70% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=30% (Availability) | Availability 30% ~  60% |  | 0.50 |
|  |  |  | J | Overall performance measured by system score board |  |  | 1.50 |
|  |  |  |  |  | Players 1 to 3 on the score board get  1.5 point |  |  |
|  |  |  |  |  | Players 4 to 6 on the score board get 1 point |  |  |
|  |  |  |  |  | Players 7 and 8 on the score board get 0.5 point |  |  |
|  |  |  |  |  | All other player get 0 point |  |  |
| E2 | Performancre Efficiency - Day 2 | 2 |  |  |  |  |  |
|  |  |  | M | Daily overall response time average | If less than 4 seconds full marks | < 4 seconds | 0.50 |
|  |  |  | M | Add exception handling to simplify the flow of control | If larger than 10 full marks |  | 1.00 |
|  |  |  | M | Percentage of messages accepted for process >=90% (Availability) | Availability >90% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=80% (Availability) | Availability 80% ~ 90% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=70% (Availability) | Availability 70% ~ 80% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=60% (Availability) | Availability 60% ~ 70% |  | 0.50 |
|  |  |  | M | Percentage of messages accepted for process >=30% (Availability) | Availability 30% ~  60% |  | 0.50 |
|  |  |  | J | Overall performance measured by system score board |  |  | 1.50 |
|  |  |  |  |  | Players 1 to 3 on the score board get  1.5 point |  |  |
|  |  |  |  |  | Players 4 to 6 on the score board get 1 point |  |  |
|  |  |  |  |  | Players 7 and 8 on the score board get 0.5 point |  |  |
|  |  |  |  |  | All other players get 0 point |  |  |
| E3 | Performancre Efficiency - Day 3 | 3 |  |  |  |  |  |
|  |  |  | M | Challenge14 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge14 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge14 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge14 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | J | Overall performance measured by system score board |  |  | 1.50 |
|  |  |  |  |  | Players 1 to 3 on the score board get  1.5 point |  |  |
|  |  |  |  |  | Players 4 to 6 on the score board get 1 point |  |  |
|  |  |  |  |  | Players 7 and 8 on the score board get 0.5 point |  |  |
|  |  |  |  |  | All other players get 0 point |  |  |
| E4 | Performancre Efficiency - Day 4 | 4 |  |  |  |  |  |
|  |  |  | M | Challenge15 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge15 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge15 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge15 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge16 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge16 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge16 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | M | Challenge16 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
|  |  |  | J | Overall performance measured by system score board |  |  | 1.50 |
|  |  |  |  |  | Players 1 to 3 on the score board get  1.5 point |  |  |
|  |  |  |  |  | Players 4 to 6 on the score board get 1 point |  |  |
|  |  |  |  |  | Players 7 and 8 on the score board get 0.5 point |  |  |
|  |  |  |  |  | All other players get 0 point |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | Max<br>Mark |
| --- | --- | --- | --- | --- | --- | --- | ---: |
| F4 | Sustainability - Day 3 | 3 |  |  |  |  |  |
|  |  |  | M | Challenge17 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge17 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge17 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge17 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
| F5 | Sustainability - Day 4 | 4 |  |  |  |  |  |
|  |  |  | M | Challenge18 | Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge18 | Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge18 | Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 0.50 |
|  |  |  | M | Challenge18 | Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 1.00 |
