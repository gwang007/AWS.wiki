You publish a message from an Amazon EC2 instance that's hosted in Amazon Virtual Private Cloud (Amazon VPC). The message stays within the AWS network without traveling the public internet. By publishing messages privately from a VPC, you can improve the security of the traffic between your applications and Amazon SNS. This security is important when you publish personally identifiable information (PII) about your customers, or when your application is subject to market regulations. For example, publishing privately is helpful if you have a healthcare system that must comply with the Health Insurance Portability and Accountability Act (HIPAA), or a financial system that must comply with the Payment Card Industry Data Security Standard (PCI DSS).

# Creating IAM user
1. Create an IAM user and attach policy so the user have access to SNS and VPC related services.
1. Get the access keys for the IAM user.

# Creating the Endpoint
Follow https://docs.aws.amazon.com/en_pv/sns/latest/dg/sns-vpc-endpoint.html.  You need to choose sns endpoint service.

Creating a SNS Topic and subscription, for example, push the message to your mobile phone.