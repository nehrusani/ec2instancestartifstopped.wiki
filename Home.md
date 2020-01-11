Welcome to the ec2instancestartifstopped wiki!

If you have EC2 isnstnace and as we know ec2 instance are monitored by cloudwatch. And cloudwatch provides following action that is "Reboot  and Stopped". We all know reboot means OS layer part which it takes reboot. But if hardware failure takes place then we can define to stop instnace and then instance to start requirement comes in the picture.

Second: If cloudwatch is configured and we want to recieve notification then we can create SNS (AWS service) to send message. But glitch is it sends only instance id not instnace Name.

So this program AWS service called lambda latest 3.7 python can be slected and and you can put following code and some pre-requisite you have to meet.


A. # AWS using SNS service create one topic and it will give you ARN number and define it in :

https://github.com/nehrusani/ec2instancestartifstopped/blob/master/AWSLambda2startEC2instance :

B. ## AWS Lambda service and define python 3.7 .

C. ### And create tag in ec2 instance and associate each instance with that tag as mentioned below:.

Tagname: LambdaStartInstnace :

Tagvalue: Enabled .

As this tag would be used by my above mentioned lambda code to check only those instance having following instance state. So that if you .

create any test instnace and you want to play with it will not touch those instnace.