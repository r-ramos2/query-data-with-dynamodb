<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Query Data with DynamoDB

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-databases-query)

**Author:** R  


---

## Query Data with DynamoDB

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-query_733d9399)

---

## Introducing Today's Project!

### What is Amazon DynamoDB?

Amazon DynamoDB is a fast, serverless NoSQL database service that stores and retrieves data at any scale with low latency. It’s great for applications needing fast, flexible data access.

### How I used Amazon DynamoDB in this project

I used Amazon DynamoDB to create and query multiple tables, manage related data, and run transactions across tables using AWS CLI.

### One thing I didn't expect in this project was...

I didn’t expect how crucial data modeling would be, especially how partition and sort keys impact what queries are possible.

### This project took me...

This project took me about 1.5 hours to complete.

---

## Querying DynamoDB Tables

A partition key is the primary filter DynamoDB uses to retrieve data. It groups items in a table based on shared values and is essential for locating items quickly.

A sort key is an optional secondary key used to refine results after filtering by the partition key. It helps organize and retrieve specific items within the same partition.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-query_d105b0b0)

---

## Limits of Using DynamoDB

I ran into an error when I queried for all comments posted by User Abdulrahman. This was because DynamoDB requires the use of a partition key in query operations, and I tried filtering without one.

Insights we could extract from our Comment table include post-specific and time-based comments. Insights we can't easily extract from the Comment table include all comments by a user, since PostedBy isn’t part of the key structure.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-query_cb3e260c)

---

## Running Queries with CLI

A query I ran in CloudShell was get-item for item ID 202 from the ContentCatalog table. This query will return only the Title, ContentType, and Services attributes with read capacity info.

Query options I could add to my query are: --consistent-read for the latest data, --projection-expression to limit returned attributes, --return-consumed-capacity to see resource usage.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-query_733d9399)

---

## Transactions

A transaction is a set of operations that all succeed or all fail together, ensuring consistency across tables when related data needs updating.

I ran a transaction using the aws dynamodb transact-write-items command. This transaction did two things: added a comment to the Comment table and increased the comment count in the Forum table.

![Image](http://learn.nextwork.org/serene_teal_majestic_duck/uploads/aws-databases-query_2f65f83e)

---

---
