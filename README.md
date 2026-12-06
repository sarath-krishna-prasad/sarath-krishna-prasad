# Hi, I am Sarath Krishna Prasad

I am a DevOps and cloud engineer based in India. I design and run platforms on AWS and Azure, mostly Kubernetes (EKS and AKS), Terraform, CI/CD, and the security and cost controls around them. I also work on the infrastructure underneath AI platforms on Amazon Bedrock, SageMaker, and Azure OpenAI.

The systems I run at work stay private, which is normal for this kind of job. What I put here are small tools and labs you can clone and run, each with a write-up of what I found. Some older repositories on this account are course exercises from when I was learning. The pinned ones are the ones to look at.

## Pinned

- **[aws-emulator-keda-pipeline](https://github.com/sarath-krishna-prasad/aws-emulator-keda-pipeline)**: an SQS, KEDA, Bedrock, and DynamoDB pipeline run against the AWS Emulator and local Kubernetes, with a clear map of where the emulator stops being AWS.
- **[ssosync-reuse-audit](https://github.com/sarath-krishna-prasad/ssosync-reuse-audit)**: a read-only check for IAM Identity Center users and groups that may have inherited access through a recycled e-mail address or group name.
- **[cloudwatch-logs-retention-planner](https://github.com/sarath-krishna-prasad/cloudwatch-logs-retention-planner)**: an offline what-if for account-level CloudWatch Logs retention policies, and the Terraform drift they can cause on EKS log groups.
- **[eks-ca-inventory](https://github.com/sarath-krishna-prasad/eks-ca-inventory)**: a scanner for stale copies of an EKS cluster CA in kubeconfigs, Argo CD secrets, Terraform state, and CI files, plus the TLS experiments behind it.
- **[eks-gp3a-cost-lab](https://github.com/sarath-krishna-prasad/eks-gp3a-cost-lab)**: a cost calculator, a TRIM lab, and a Kubernetes API check for the new EBS gp3a volume type and Multi-AZ volumes, seen from an EKS PVC.

More are on the way. I add a repo here only when it runs and the write-up is done.

## Writing

I write about AWS, EKS, and cloud security on [Medium](https://sarathkrishnaprasad.medium.com), including for Towards AWS.

- [ssosync: let a recycled email inherit someone else's AWS access](https://sarathkrishnaprasad.medium.com/ssosync-let-a-recycled-email-inherit-someone-elses-aws-access-783cde12bd18)
- [Your EKS cluster CA is about to change. Who else kept a copy?](https://towardsaws.com/your-eks-cluster-ca-is-about-to-change-who-else-kept-a-copy-db60de2c3acf)
- [I Built an SQS, KEDA, Bedrock and DynamoDB Pipeline on the AWS Emulator. Here Is Where It Stops Being AWS.](https://towardsaws.com/i-built-an-sqs-keda-bedrock-and-dynamodb-pipeline-on-the-aws-emulator-82d701e2f7bf)
- [EKS Auto Mode vs Karpenter: three October changes that actually move the needle](https://towardsaws.com/eks-auto-mode-vs-karpenter-three-october-changes-that-actually-move-the-needle-47b77df56114)

## How I work in public

- Labs use made-up sample data or run against local emulators.
- Tools that talk to AWS or a cluster are read-only unless the README says otherwise.
- I do not publish exploit code, customer data, or internal findings.
