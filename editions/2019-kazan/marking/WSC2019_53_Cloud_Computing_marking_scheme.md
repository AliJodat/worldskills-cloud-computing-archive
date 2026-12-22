# 53 Cloud Computing

## WorldSkills Standards Specification

| Section | WSSS Marks | WSSS Marks | Aspect Marks | Variation |
| --- | --- | --- | --- | --- |
| 1 | Work organization and management | 10.00 | 10.00 | 0.00 |
| 2 | Communication and interpersonal skills | 10.00 | 10.00 | 0.00 |
| 3 | Problem solving, innovation, and creativity | 20.00 | 20.00 | 0.00 |
| 4 | Security | 20.00 | 20.00 | 0.00 |
| 5 | Reliability, scalability, and elasticity | 20.00 | 20.00 | 0.00 |
| 6 | Performance and optimization | 10.00 | 10.00 | 0.00 |
| 7 | Operational considerations | 10.00 | 10.00 | 0.00 |
|  |  | Total Variation |  | 0.00 |

## Criteria

| ID | Name | Mark |
| --- | --- | --- |
| A | Cost Optimization | 10.00 |
| B | Operation Excellence | 20.00 |
| C | Security | 25.00 |
| D | Reliability | 25.00 |
| E | Performance Efficiency | 20.00 |
| F |  |  |
| G |  |  |
| H |  |  |
| I |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion A | Total<br>Mark | 10.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| A1 | Cost Optimization | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if   .4 <= [CostRatio]  <= 2.2 |  | 3 |  | 0.50 |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if   .4 <= [CostRatio]  <= 1.7 |  | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if  .4 <= [CostRatio] <= 1.4 |  | 3 |  | 1.50 |  |  |  |
|  |  |  | M | Use of application caching solution. |  | Has an application HTTP caching solution been configured? | Yes/No | 2 |  | 2.00 |  |  |  |
| A2 | Cost Optimization | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if   .4 <= [CostRatio] <= 2.2 |  | 3 |  | 0.50 |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if   .4 <= [CostRatio]  <= 1.7 |  | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Ratio of overall load to infrastructure deployment size |  | Ratio of recommended deployment size to actual. Full marks if  .4 <= [CostRatio] <= 1.4 |  | 3 |  | 1.50 |  |  |  |
|  |  |  | M | Use of application caching solution. |  | Has an application HTTP caching solution been configured? | Yes/No | 2 |  | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion B | Total<br>Mark | 20.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| B1 | Operational Excellence | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Primary database deployed and operational |  | Is the primary application serving results? | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | M | Secondary database deployed and operational |  | Is the stub application serving results? | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | M | Local shared file storage operational |  | Is there a shared file storage solution in place? | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | M | Automation of exception/refund responses. |  | Once students are hands off of their architectures, can a single refund be processed |  | 1 |  | 1.00 |  |  |  |
|  |  |  | M | Web apps served by auto-scaling infrastructure |  | Full marks: all web apps successfully routed to endpoints served by auto scaling, demand driven infra. Half marks if 1+ app does. Zero marks if no endpoints do. |  | 7 |  | 2.00 |  |  |  |
|  |  |  | J | Limited operational impact to system/network outage. |  |  |  | 1 |  | 1.00 |  |  |  |
|  |  |  |  |  | 0 | Neither all instance scaling or high-level services are deployed in a multi-AZ configuration |  |  |  |  |  |  |  |
|  |  |  |  |  | 1 | Either all higher level services or instance scaling is spread across multi-AZ and subnets |  |  |  |  |  |  |  |
|  |  |  |  |  | 2 | Acceptable and meets industry standard - ELB, EC2 |  |  |  |  |  |  |  |
|  |  |  |  |  | 3 | All services span multiple availability zones and subnets, HTTP Caching multi AZ |  |  |  |  |  |  |  |
|  |  |  | J | Automation of application deployment process |  |  |  | 1 |  | 1.00 |  |  |  |
|  |  |  |  |  | 0 | No automation in place |  |  |  |  |  |  |  |
|  |  |  |  |  | 1 | There is minimal process automation in place with ASG but manual scaling. |  |  |  |  |  |  |  |
|  |  |  |  |  | 2 | Majority of processes are automated, ASG with automated scaling metrics configured |  |  |  |  |  |  |  |
|  |  |  |  |  | 3 | Full solutions deployments are automated with memcached solution and automated refunds. |  |  |  |  |  |  |  |
| B2 | Operational Excellence | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Root Application Successes |  | Is the Root application serving results? | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | M | Lookup Application Successes |  | Is the Lookup application serving results? | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | M | URL routing configured according to documentation |  | Web traffic is configured to route traffic from documented URLs to multiple different endpoints | Yes/No | 1 |  | 1.00 |  |  |  |
|  |  |  | M | Automation of exception/refund responses. |  | Once students are hands off of their architectures, can a single refund be processed |  | 1 |  | 1.00 |  |  |  |
|  |  |  | M | Web apps served by auto-scaling infrastructure |  | Full marks: all web apps successfully routed to endpoints served by auto scaling, demand driven infra. Half marks if 1+ app does. Zero marks if no endpoints do. |  | 7 |  | 2.00 |  |  |  |
|  |  |  | M | Feline Takeover Module Complete |  |  | Yes/No | 1 |  | 0.50 |  |  |  |
|  |  |  | J | Limited operational impact to system/network outage. |  |  |  | 1 |  | 1.00 |  |  |  |
|  |  |  |  |  | 0 | Neither all instance scaling or high-level services are deployed in a multi-AZ configuration |  |  |  |  |  |  |  |
|  |  |  |  |  | 1 | Either all higher level services or instance scaling is spread across multi-AZ and subnets |  |  |  |  |  |  |  |
|  |  |  |  |  | 2 | Acceptable and meets industry standard - ELB, EC2 |  |  |  |  |  |  |  |
|  |  |  |  |  | 3 | All services span multiple availability zones and subnets, HTTP Caching multi AZ |  |  |  |  |  |  |  |
|  |  |  | J | Automation of application deployment process |  |  |  | 1 |  | 1.00 |  |  |  |
|  |  |  |  |  | 0 | No automation in place |  |  |  |  |  |  |  |
|  |  |  |  |  | 1 | There is minimal process automation in place with ASG but manual scaling. |  |  |  |  |  |  |  |
|  |  |  |  |  | 2 | Majority of processes are automated, ASG with automated scaling metrics configured |  |  |  |  |  |  |  |
|  |  |  |  |  | 3 | Full solutions deployments are automated with memcached solution and automated refunds. |  |  |  |  |  |  |  |
| B3 | Operational Excellence | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Automated Incident Response |  | Automated Incident Response Challenge Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 7 |  | 0.50 |  |  |  |
|  |  |  | M | Automated Incident Response |  | Automated Incident Response Challenge Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 7 |  | 0.50 |  |  |  |
|  |  |  | M | Automated Incident Response |  | Automated Incident Response Challenge Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 7 |  | 1.00 |  |  |  |
|  |  |  | M | Automated Incident Response |  | Automated Incident Response Challenge Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 7 |  | 1.00 |  |  |  |
| B4 | Operational Excellence | 4 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Identify and Mitigate Configuration Drift |  | Identify and Mitigte Configuration Drift Challenge Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 7 |  | 0.50 |  |  |  |
|  |  |  | M | Identify and Mitigate Configuration Drift |  | Identify and Mitigte Configuration Drift Challenge Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 7 |  | 0.50 |  |  |  |
|  |  |  | M | Identify and Mitigate Configuration Drift |  | Identify and Mitigte Configuration Drift Challenge Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 7 |  | 1.00 |  |  |  |
|  |  |  | M | Identify and Mitigate Configuration Drift |  | Identify and Mitigte Configuration Drift Challenge Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 7 |  | 1.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion C | Total<br>Mark | 25.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C1 | Security | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Public access to database or database cache? |  | Blocks unrestricted network access to cache database or production database? | Yes/No | 4 |  | 2.00 |  |  |  |
|  |  |  | J | Assign resources least-privilege security policies and permissions |  |  |  | 4 |  | 2.00 |  |  |  |
|  |  |  |  |  | 3 | All services (S3 and instances) are utilizing defined and recommended security policies = 1 mark |  |  |  |  |  |  |  |
|  |  |  |  |  | 2 | Only Instances are utilizing defined security policies |  |  |  |  |  |  |  |
|  |  |  |  |  | 1 | Only S3 are utilizing defined security policies |  |  |  |  |  |  |  |
|  |  |  |  |  | 0 | No definied security policies |  |  |  |  |  |  |  |
| C2 | Security | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Does the application block suspected web attacks? |  | If greater than 50% of web attacks are blocked? | Yes/No | 4 |  | 2.00 |  |  |  |
|  |  |  | M | Reject traffic from known malicious sources |  | % of packets from bad IPs/subnets blocked >10% Full marks | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Reject traffic from known malicious sources |  | % of packets from bad IPs/subnets blocked  >30% Full marks | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Reject traffic from known malicious sources |  | % of packets from bad IPs/subnets blocked  >60% Full marks | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Completed S3 Access Module |  | S3 Access Module Completed | Yes/No | 4 |  | 2.00 |  |  |  |
|  |  |  |  |  |  | No Marks: All clues used |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 0,67 Marks: 2 Clues used |  |  |  |  |  |  |  |
|  |  |  |  |  |  | 1,33 Marks 1 Clue used |  |  |  |  |  |  |  |
|  |  |  |  |  |  | Full Marks: No Clues |  |  |  |  |  |  |  |
| C3 | Security | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Perfect World |  | Perfect World Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Perfect World |  | Perfect World Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Perfect World |  | Perfect World Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Perfect World |  | Perfect World Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Too Many Secrets |  | Too many Secretes Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Too Many Secrets |  | Too many Secretes Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Too Many Secrets |  | Too many Secretes Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Too Many Secrets |  | Too many Secretes Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
| C4 | Security | 4 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Find the Rogue Script |  | Find the Rogue Script Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Find the Rogue Script |  | Find the Rogue Script Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 4 |  | 0.50 |  |  |  |
|  |  |  | M | Find the Rogue Script |  | Find the Rogue Script Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Find the Rogue Script |  | Find the Rogue Script Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 4 |  | 1.00 |  |  |  |
|  |  |  | M | Strengthen API Defense |  | Strengthen API Defense Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Strengthen API Defense |  | Strengthen API Defense Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Strengthen API Defense |  | Strengthen API Defense Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Strengthen API Defense |  | Strengthen API Defense Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 3 |  | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion D | Total<br>Mark | 25.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| D1 | Reliability | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Application able to serve public traffic across multiple local networks |  | Is there use of multiple subnets in application deployment (EC2 only)? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Application continues to serve requests against high load. |  | Is the application still servering requests after load has been set to 200 for 10 minutes? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Application maintains an operational state during local network failure |  | In the event of a subnet failure, does the security model allow for the continued serving of traffic? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Network traffic isolation in place |  | Are deployed internal-only services not available externally? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Transaction timeout response rate per day |  | Total network request timeouts<br>< 10% receives full marks; < 20% receives half marks; < 40% receives quarter marks | <.1 | 5 |  | 2.00 |  |  |  |
| D2 | Reliability | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Both applications able to serve public traffic across multiple local networks |  | Is there use of multiple subnets in application deployment (EC2 only)? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Application continues to serve requests against high load. |  | Is the application still servering requests after load has been set to 200 for 10 minutes? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Application maintains an operational state during local network failure |  | In the event of a subnet failure, does the security model allow for the continued serving of traffic? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Network traffic isolation in place |  | Are deployed internal-only services not available externally? | Yes/No | 5 |  | 2.00 |  |  |  |
|  |  |  | M | Transaction timeout response rate per day |  | Total network request timeouts<br>< 10% receives full marks; < 20% receives half marks; < 40% receives quarter marks | <.1 | 5 |  | 2.00 |  |  |  |
| D3 | Reliability | 3 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | High Availability |  | High Availability Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 6 |  | 1.00 |  |  |  |
|  |  |  | M | High Availability |  | High Availability Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 6 |  | 1.00 |  |  |  |
|  |  |  | M | High Availability |  | High Availability Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 6 |  | 1.00 |  |  |  |
|  |  |  | M | High Availability |  | High Availability Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 6 |  | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion E | Total<br>Mark | 20.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | Performancre Efficiency | 1 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Application response time in milliseconds lowest |  | Lowest response rate in milliseconds recorded < 500ms Full marks | < 500ms | 6 |  | 1.25 |  |  |  |
|  |  |  | M | Application response time in milliseconds lowest |  | Lowest response rate in milliseconds recorded  < 100ms Full marks | < 100ms | 6 |  | 1.25 |  |  |  |
|  |  |  | M | Identified infrastructure scales to meet demand. |  | Application scales once competitors are hands off | Yes/No | 2 |  | 2.00 |  |  |  |
|  |  |  | M | Daily overall response time average |  | If less than 2 seconds full marks |  | 3 |  | 2.00 |  |  |  |
|  |  |  | M | Percentage of messages accepted for process. |  | Total percentage per day of messages accepted for processing by infrastructure. | >.8 | 2 |  | 1.00 |  |  |  |
|  |  |  |  |  |  | Full marks for >80%. 50% marks for >70%. 70% or less = no marks |  |  |  |  |  |  |  |
| E2 | Performancre Efficiency | 2 |  |  |  |  |  |  |  |  |  |  |  |
|  |  |  | M | Application response time in milliseconds lowest |  | Lowest response rate in milliseconds recorded < 500ms Full marks | < 500ms | 6 |  | 1.25 |  |  |  |
|  |  |  | M | Application response time in milliseconds lowest |  | Lowest response rate in milliseconds recorded  < 100ms Full marks | < 100ms | 6 |  | 1.25 |  |  |  |
|  |  |  | M | Identified infrastructure scales to meet demand. |  | Application scales once competitors are hands off | Yes/No | 2 |  | 2.00 |  |  |  |
|  |  |  | M | Daily overall response time average |  | If less than 2 seconds full marks |  | 3 |  | 2.00 |  |  |  |
|  |  |  | M | Percentage of messages accepted for process. |  | Total percentage per day of messages accepted for processing by infrastructure. | >.8 | 2 |  | 1.00 |  |  |  |
|  |  |  |  |  |  | Full marks for >80%. 50% marks for >70%. 70% or less = no marks |  |  |  |  |  |  |  |
|  |  |  | M | Monoliths to Containers Migration complete |  | Monoliths to Containers Migration Module Completed Less than all Clues used mean full marks, All Clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Monoliths to Containers Migration complete |  | Monoliths to Containers Migration Module Completed <= 2 Clues used mean full marks, more than 2 clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Monoliths to Containers Migration complete |  | Monoliths to Containers Migration Module Completed <=1 Clues used mean full marks, more than 1 clues used mean zero mark | Yes/No | 3 |  | 1.00 |  |  |  |
|  |  |  | M | Monoliths to Containers Migration complete |  | Monoliths to Containers Migration Module Completed 0 Clues used mean full marks, more than 0 clues used mean zero mark | Yes/No | 3 |  | 2.00 |  |  |  |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion F | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion G | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion H | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

| Sub<br>Criterion<br>ID | Sub Criterion<br>Name or Description | Day of Marking | Aspect<br>Type<br>M = Meas<br>J = Judg | Aspect - Description | Judg Score | Extra Aspect Description (Meas or Judg)<br>OR<br>Judgement Score Description (Judg only) | Requirement<br>(Measurement Only) | WSSS Section | Calculation Row <br>(Export only) | Max<br>Mark | Criterion I | Total<br>Mark | 0.00 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |  |  |  |  |  | Competition | Total<br>Mark | 100.00 |
