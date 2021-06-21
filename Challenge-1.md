Welcome to the KPMG-Tech-Challenge wiki! Challenge 1 

Challenge #1

A 3 tier environment is a common setup. Use a tool of your choosing/familiarity create these resources.

Using AWS cloud ecosystem as a Tool we can create a 3 Tier environment setup. 
We are going to use AWS resources like S3 Bucket, Cloud Front, Amazon API Gateway, AWS Lambda & Amazon RDS to build 3 tier system comprising of Presentation, Application & DB Tier.

Solution: Server less - 3 Tier Web - App 

          **Presentation Tier**                                               **Application Tier**                                 ** Database Tier**

            Amazon S3 Bucket
            (Static Content)
                   ^                    
                   |
                   |
                   |             Dynamic Content
User------->Amazon Cloud Front------------------->Amazon API Gateway--------->AWS Lambda(Server less Architecture)-----------------> Amazon RDS