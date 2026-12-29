Option (Instance / Mode),Hourly Rate (us-east-1),Daily Cost (6 hrs),Monthly Est. (30 days),Notes
AWS Batch / EC2 Spot (m6i.2xlarge x86),~$0.13 – $0.18/hr,$0.78 – $1.08,~$23 – $32,Lowest cost for fault-tolerant PFE slices; prices fluctuate by AZ.
AWS Fargate Spot (Linux x86),~$0.1486/hr,$0.89,~$27,Calculated at $0.01291/vCPU-hr + $0.001417/GB-hr. Zero VM management.
EC2 On-Demand (m6i.2xlarge x86),$0.384/hr,$2.30,~$69,Predictable baseline; no interruption risk.
AWS Fargate On-Demand (Linux x86),$0.466/hr,$2.80,~$84,Calculated at $0.04048/vCPU-hr + $0.004445/GB-hr.
AWS Fargate On-Demand (Linux ARM/Graviton),$0.373/hr,$2.24,~$67,Calculated at $0.03238/vCPU-hr + $0.00356/GB-hr (~20% cheaper than x86).

----

Python (most mature): Published via ORE-SWIG and PyPI wheels (open-source-risk-engine), letting you drive OREApp, portfolios, market objects, and analytics from Python.   
kapl.org redirected
Other SWIG targets: ORE-SWIG’s wrapper layer is built to target Java (e.g., ORERunner.jar), C#, Ruby, and Perl alongside Python.   
