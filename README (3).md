<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Build a Security Monitoring System

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-security-monitoring)

**Author:** Tayllore Johnson  
**Email:** taydj5@gmail.com

---

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_reghtjy)

---

## Introducing Today's Project!

In this project, we will demonstrate how to set up a monitoring system in AWS using CloudTrail, CloudWatch and SNS. We are doing this project to learn how secuirty and monititoring services in AWS work, plus have a working system that actually send us emails too.  

### Tools and concepts

### Project reflection

---

## Create a Secret

Secrets Manager is AWS's security service for storing secrets i.e database credentials, account ID's, or anything that would cause damage or trouble if it were to be leaked. 

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_o5p6q7r8)

---

## Set Up CloudTrail

CloudTrail events include types like management , data, insights and network activity events. These events in this project we set up are made to track management events because accessing a secret falls into that category. 

### Read vs Write Activity

Read API activity involves accesssing, reading opening a resouce Write API activity involves creating deleteing updating a resouce.For this project, we need both to learn about these activities. Accessing a secret is considered a write activity because of its importance. 

---

## Verifying CloudTrail

To analyze my CloudTrail events i visited the event history page in cloud trail. I discovered that there was a "GetSecretValue". This tell us that CloudTrail can see and track when I opened the SecretsManager Key. 

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_s8t9u0v1)

---

## CloudWatch Metrics

CloudWatch Logs is a montioring service that consolidates logs from others servies to help us analyze and create alarms. It's important for monitoring because you can create insights based on events that happened in your account. 

CloudTrail's Event History is useful for quickly getting access to events that happened in the last 90 days while CloudWatch Logs are better for analyzing logs from different sources.

A CloudWatch metric is a specific way that we can count or track events that are in a log group. When setting up a metric, the metric value represents how we count an event when it passes our filter. In our case we want to increment our metric value by one whenever our secret is accessed. Default value is used when the event that we're tracking does not occur.

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_a9b0c1d2)

---

## CloudWatch Alarm

A CloudWatch alarm is a feature and alert system in CloudWatch that's designed to indicate when certain conditions have been met in the events in our log group. I set my CloudWatch alarm threshold to be how many times the "GetSecretsValue" value happens in a 5 minute period. So the alarm will trigger when the average number of times is above one. 

I created an SNS topic along the way. An SNS topic is similar to a newsletter that emails subscribers when SNS has a new update to share. My SNS topic is set up to send an email when our secret gets accessed. 

AWS requires email confirmation because subscribers needs to be aware of what information they are having access too and if it is wanted. 

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_fsdghstt)

---

## Troubleshooting Notification Errors

To test my monitoring system, we opened and tested our secrets again. The results were not successful . I didnt get any emails or notifications about my secret getting accessed. 

When troubleshooting the notification issues, I checked to see if the Metrics were incorrect. After inserting the test alarm code, I determined that my metrics were not the issue. I also checked CloudTrail by accessing my secret then verifying in CloudTrail that in event source my action was shown. 

I initially didn't receive an email before because my alarm was set to "AVERAGE" instead of "SUM". 

---

## Success!

To validate, I checked my alarm dashboard in CloudWatch. I received an email once the alarm was triggered. 

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_ageraergearge)

---

## Comparing CloudWatch with CloudTrail Notifications

In a project extension we enabled SNS notification delivery in CloudTrail , because this lets us evaluate CloudTrail vs CloudWatch for notifying about events involving our secret value.

After enabling CloudTrail SNS notifications, my inbox recieved an overwhelming amount of emails that did not contain valuable information that was related to my secrets. 

![Image](http://learn.nextwork.org/satisfied_vermilion_vibrant_porcupine/uploads/aws-security-monitoring_d7e8f9g0)

---

---
