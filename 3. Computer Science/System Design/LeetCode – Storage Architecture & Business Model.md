## 1. How LeetCode Manages Millions of Submissions

LeetCode receives submissions from millions of users. It needs to store source code, submission results, user information and execution details efficiently.

### A. Separate Metadata and Source Code

A submission contains two types of information:

|Metadata (Structured Data)|Source Code (Unstructured Data)|
|---|---|
|User ID|Actual submitted code|
|Submission ID|Programming language|
|Problem ID|Source code text|
|Timestamp|Code files|
|Submission status|Execution output (if retained)|

**Example:**

|Submission ID|User ID|Problem|Status|
|---|---|---|---|
|1001|501|Two Sum|Accepted|
|1002|501|Two Sum|Wrong Answer|
|1003|501|Two Sum|Accepted|

### B. Possible Storage Architecture

A typical scalable architecture could use:

- **Relational Database:** Stores structured metadata such as user ID, problem ID, submission status and timestamp.
    
- **Object Storage:** Stores source code and larger files.
    
- **Message Queue:** Handles incoming submissions and distributes execution tasks.
    
- **Execution Workers:** Compile and execute submitted code against test cases.
    
- **Cache (Redis):** Keeps frequently accessed information for faster retrieval.
    

Note: This is an illustrative architecture, not LeetCode's confirmed internal implementation.

### C. Architecture Flow

1. User submits code.
    
2. Backend submission service receives it.
    
3. Submission metadata is stored in a database.
    
4. Code is stored or associated with a storage reference.
    
5. A message is sent to the execution queue.
    
6. Execution workers compile and test the code.
    
7. The verdict (Accepted / Wrong Answer / TLE etc.) is saved.
    
8. User sees the result.
    

### D. Techniques for Managing Large Data

|Technique|Purpose|
|---|---|
|Horizontal Scaling|Add more servers to handle increasing traffic|
|Database Sharding|Distribute records across multiple database servers|
|Object Storage|Store large files efficiently|
|Caching|Reduce repeated database queries|
|Message Queues|Handle traffic spikes|
|Deduplication|Avoid storing identical content repeatedly where appropriate|
|Data Retention|Manage how long different types of data are kept|

### E. Storage Calculation

Assume:

- 1 million users
    
- 1,000 submissions per user
    
- Average source code size = 10 KB
    

Total submissions:

1,000,000 × 1,000 = 1 billion submissions

Total source code storage:

1 billion × 10 KB = 10 TB

This is before accounting for metadata, indexes, backups and logs.

**Key takeaway:** Large platforms manage enormous amounts of data through distributed databases, object storage, caching and horizontal scaling.

---

## 2. How Does LeetCode Make Money?

LeetCode follows a business model where it provides free coding practice to attract users and offers paid services to individuals and businesses.

### A. Premium Subscriptions (B2C)

B2C = Business to Consumer.

Individual users pay for additional features through LeetCode Premium.

Examples of Premium features:

- Company-specific interview questions.
    
- Frequency-based question sorting.
    
- Exclusive questions and solutions.
    
- Mock interviews.
    
- Priority judging.
    
- Additional coding tools and AI assistance.
    

**Revenue model:** Monthly or annual subscription fees.

Official website: [https://leetcode.com/subscribe/](https://leetcode.com/subscribe/)

### B. Enterprise Services (B2B)

B2B = Business to Business.

LeetCode also provides services to companies and universities.

Examples:

- Online coding assessments.
    
- Candidate technical screening.
    
- Sponsored coding contests.
    
- Training services.
    
- Bulk access for employees or students.
    

Companies pay for services that help them evaluate and train technical talent.

### C. How the Business Model Works

1. LeetCode provides free coding questions.
    
2. Users join the platform and practise regularly.
    
3. The platform builds a large developer community.
    
4. Some users purchase Premium for advanced interview preparation.
    
5. Companies and universities purchase business services.
    
6. Subscription and enterprise revenue supports platform operations and development.
    

### D. Revenue Streams Summary

|Revenue Stream|Customer|Revenue Model|
|---|---|---|
|Premium Subscription|Individual developers|Monthly / Annual fees|
|Coding Assessments|Companies|Business contracts|
|University Services|Educational institutions|Institutional contracts|
|Sponsored Contests|Companies|Sponsorship arrangements|

Note: These are publicly described business offerings, not a verified breakdown of LeetCode's revenue by percentage.

### E. Why Does LeetCode Offer So Much Free Content?

Free content helps LeetCode:

- Attract more users.
    
- Build a strong developer community.
    
- Increase brand recognition.
    
- Encourage users to return regularly.
    
- Convert a portion of free users into paying Premium subscribers.
    

This is commonly called a **Freemium Business Model**.

Freemium = Basic services are free; advanced services require payment.

---

## 3. Important System Design Concepts to Remember

|Concept|Meaning|
|---|---|
|Database|Stores structured information|
|Object Storage|Stores files and large objects|
|Database Sharding|Splits data across multiple databases|
|Horizontal Scaling|Adds more servers|
|Caching|Stores frequently accessed data for faster retrieval|
|Message Queue|Temporarily holds tasks for asynchronous processing|
|Deduplication|Identifies and avoids redundant data|
|Freemium Model|Basic service free, advanced service paid|
|B2B|Selling services to businesses|
|B2C|Selling services directly to consumers|

## 4. Interview Revision Questions

1. How would you design a coding submission platform?
    
2. Why should source code and submission metadata be stored separately?
    
3. What is database sharding?
    
4. What is the difference between horizontal and vertical scaling?
    
5. Why do we need message queues in a submission platform?
    
6. What is object storage?
    
7. What is a Freemium business model?
    
8. How does a company convert free users into paying customers?
    

**Final takeaway:** LeetCode is not just a coding practice website. It is also a developer platform with subscription-based and enterprise business offerings.