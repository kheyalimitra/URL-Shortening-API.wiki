# What is the ask? 
* Implement URL shortener 
# Why we need to shorten URL? 
Based on my research, I find the following:
* No more extra long URLs
* Starting from 2006 (ish) tweeter promoted this short version of URLs which can be pasted in messages ( max 140 char long) 
* Now, this is a good way to share links (tweeter, youtube)
* add brands based on domain, great social media impact
* Can also be used in QR code 

# What we have in the market? 
* bitly
* tinyurl 

are among the top few companies that provide short URLs and many more (analysis). 
Both app allows users to paste the url and generate around 28 char long url. Format is <domain>/<hash>. Hash can be 7-9 char long alphanumeric values. 
For Tinyurl, each time a new hash is generated, even if the url is same as before. 
Bitly has a registration and user setup which might be needed for domain purchase and data analysis. 

# What is the requirement in this project? 
Base on my research, I find this is a real problem and focus on solving the following:
1. For any given long/ original url, there should a unique hash value and that will lead to a short readable url. 
2. We need to store that in database for future query
3. Search can be done based on hash value
4. Each time a collision-free (atlest avoid as much as possible) hash will be generated for each request, original url will not be checked for existence. 
5. The original url needs to be validated first before saving it into DB. In this way, we can avoid XSS or SQL injection attacked. 
6. Since providing a custom domain is costly, _**I am going to use my EC2 instance's public IP for short url**_. This way, we can allow redirecting to original url
# Implementation details
## Generating Hash
After doing thorough research, finding a unique hash every time is impossible. There will be collisions. 
Hence the assumption and following implementation details
* I am going to take valid url string, add current timestamp (in ns). This will increase the chance of making the string unique. 
* I am going to use MD5 hash algorithm to generate 32 characters long hash from the above string. 
* From that, I will take a portion of it, say last 3 characters. We can vary between 3-7, as that is a moderate length. 
* For this case, I am using 3 characters. 
* After getting the 3 characters long hash value, I will run that against db to check the uniqueness, if it is already there in our db, call the generate hash function again. I will repeat this process max 30 times (just a number which seems good enough to stop the infinite loop as well as good trying attempts). After 30 trials, if the hash is still not unique, will raise an error.
* Since the hash is alphanumeric set, it can also generate some valid string (names) which is used in my project, say API endpoints. So I have added blacklisted words. A new Hash is also invalid if it belongs to blacklisted words. 

## Database Schema

I am using PostgreSQL db and I have only 1 table  _**`url_details` **_

Columns are :

**original_url** - string

 
**shortened_url** - string


**hash** - string 


**created_at** -  DEFAULT (now())::timestamp without time zone,


**id**-  primary key | auto increments


***
# Future work
In this project, I have implemented basic requirements which I have mentioned above and hosted the service in AWS EC2. 
However, as well all know, when it comes to betterment, sky is the limit. 
While implementing this, few things came across my mind which I thought of noting down and put it under future enhancement category. 
* This API is not allowing all CRUD operations, specially update and delete. If we want to change the functionality and add more feature, we might need to add update and delete functionality
* There is no authentication required as anyone can just hit the end point to generate the short url. However, in future, we might want to add user profile and domain to manage the data analysis. We need to add more tables and modify schema.
* AWS EC2 is just hosting it and running the server. It will be nice to use AWS Lambda and API gateway to make it serverless. 
* I have not checked test case coverage,that can definitely be improved.
* We can add CI/CD pipeline to this project. 
* It always a good idea to keep secrets and config info separate from code. In my day job, we use Vault and other ways to store and fetch those values. However, due to the limited time and implementation complexity, I have just added a config file where database credentials need to be filled up locally before we run the server. We can avoid this type of dependency. 
* Right now there is only 1 environment, production. And there is only 1 config associated with it. In future, we can add different environments (test, stage) and let each env handle the setup. Code needs to be modified. 
* swagger UI can also be enhanced, more examples can be added for reference.
* DB sharding techniques and caching can also be looked into. Given the fact that we can utilize aws now, solution can be easy to implement. Need to do some research.
* Scalability and consistency can also be revisited. again, I think aws has the answer for it.
* No crazy authentication are implemented to access the API. We might need to revisit that as well.
