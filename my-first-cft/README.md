This is my first CFT. It contains an EC2 instance and a SG for it that exposes port 22 (SSH)
Also, it uses the "!GetAtt" feature

Used resources:
1. https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-instance.html
3. https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ec2-securitygroup.html

## Prerequisites
* Configured AWS CLI with IAM permissions
* An existing EC2 KeyPair in your target region
* An active Subnet ID


![1](./09_IaC_with_AWS_CFT-1787150507542.webp)
![2](./09_IaC_with_AWS_CFT-1787150516218.webp)
