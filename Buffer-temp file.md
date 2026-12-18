LONG TERM INVESTMENT:

Path 01: Java + Spring boot + Oracle, Postgre

Path 02: Python + Django + Oracle, Postgre

---

1. HTML, CSS (Only 5 CSS questions) - Grid layout, flexbox, positioning, responsive, nested selectors
2. AWS - Only 5 scenario-based questions - 3 tier architecture, serverless architecture, Cognito authentication
   1. How will you design and implement 3 tier architecture in AWS?
   2. How will you design and implement a serverless application in AWS?
   3. How will you handle storage and processing of large files in AWS?
   4. How will you design and implement AuthN & AuthZ using AWS?
   5. How will you monitor and troubleshoot applications in AWS?

---

Infrastructure As A Code - Use YAML file - Dockerfile, Kubernetes, Cloud formation, Elastic beanstalk

Access locally running project in vs code through internet via port forwarding. Copy port of project in ports tab.

VM - Hostname - eg: **`bdc-r9-di-207`** - along with IP, used to identify and address within network or cloud management console

We can run multiple commands at once in terminal with ; separated. Eg: hardstop.sh; run.sh; startIdentity.sh; startFGServer.sh will run all 4 at once

Use tab for autocomplete of command

---

How to make github copilot in VS Code access Bitbucket PR and JIRA?

How to add MCPs in VS Code so that it can access PRs and stories? - Need URL, Username/email, Personal Access Token

How to connect various plugins to llms?

Explore all the AI options in VS Code?

Github copilot vs M365 Copilot vs Copilot

---

- Maximum number of your instances can be equal to the number of open shards of the Kinesis stream
- Any real time changes to dynamodb - DynamoDB streams
- The execution context is a temporary runtime environment that initializes any external dependencies of your Lambda function code, such as database connections or HTTP endpoints.

---

Gray areas/revise:
Dynamo DB Capacity calculations

1. Write:

- Standard write:
  WCU = item_size_in_KB rounded up to nearest 1 KB
- Transactional write:
  WCU = (item_size_in_KB rounded up to nearest 1 KB) × 2

2. Read:
   Blocks = (item_size_in_KB rounded up to nearest 4 KB) ÷ 4

- Strongly consistent reads:
  RCU = Blocks
- Eventually consistent reads:
  RCU = Blocks ÷ 2
- Transactional reads:
  RCU = Blocks x 2

---

Lambda function concurrency calculations

1. Event based invocations - S3, API Gateway:
   Concurrent executions = (invocations per second) x (average execution duration in seconds)
2. Stream based invocations - Kinesis data stream, DynamoDB stream:
   Concurrent executions = Number of shards
3. Poll based invocations:
   Concurrent executions = Number of active batches being processed = (Messages received per second × Processing time) / Batch size

- Deployment techniques

---

Project study:

1. Project use case
2. Technologies, libraries, versions
3. Repository structure
4. Entry point
5. Components, modules
6. Data flow
7. Code snippets, functions, library classes and APIs
8. Improvements, Challenges, tradeoffs, tech decisions
