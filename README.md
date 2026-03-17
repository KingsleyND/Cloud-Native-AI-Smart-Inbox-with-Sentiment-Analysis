# Serverless AI Smart Inbox & Sentiment Router

## Problem

Customer support departments at large e-commerce firms are often overwhelmed by a "data deluge" - hundreds of daily messages ranging from high-priority billing crises to general praise.

When teams attempt to solve this with manual triaging or disconnected AI tools, several bottlenecks emerge:

- **Response Latency:** Manual classification creates a backlog, delaying critical "Negative" sentiment issues.
- **Lack of Integration:** Tools like ChatGPT lack "plumbing" to internal routing systems.
- **Operational Overhead:** Managing servers for message processing is costly and doesn't scale with seasonal traffic spikes.
- **Priority Blindness:** Without automated routing, "First-In, First-Out" (FIFO) queues treat urgent complaints and "Thank You" notes with the same urgency.

## Solution

An event-driven, intelligent Smart Inbox that automates the "Ingestion-to-Action" pipeline using AWS-native serverless architecture:

- **Amazon Comprehend** for real-time NLP and sentiment classification.
- **AWS Lambda** for stateless, event-driven orchestration.
- **Amazon SQS** for decoupled, priority-based message queuing.
- **Amazon S3 & CloudFront** for a high-availability, secure results dashboard.

The system transforms raw customer text into actionable, prioritized data streams without a single server to manage.

## Architecture Diagram and Sequence Flow
![Sentiment analysis img](assets/Sentiment.jpg)

### Request Lifecycle (Sequence Flow)

#### The Ingestion Tier (Event Trigger)

- **Unstructured Data Entry:** Customer messages (as .txt files) are uploaded to a specific incoming/ prefix in Amazon S3.
- **S3 Event Notification:** S3 generates a JSON event payload and triggers the Lambda function execution in near real-time ($T < 100ms$).

####  Intelligence Tier (AI Analysis)

- **Payload Extraction:** AWS Lambda retrieves the file content and performs input validation (UTF-8 encoding check and byte-size truncation).
- **NLP Analysis:** Lambda invokes Amazon Comprehend via the DetectSentiment API to determine if the message is POSITIVE, NEGATIVE, NEUTRAL, or MIXED.

####  Decoupling Tier (Priority Routing)

- **Logic-Based Branching:** Based on the sentiment score, Lambda routes the metadata to one of two Amazon SQS queues.
- **Priority Queuing:** NEGATIVE messages are sent to the HighPriorityQueue for immediate agent intervention; all others are sent to the NormalQueue.
- **Persistence:** Analyzed files are optionally moved to a processed/ folder in S3 to maintain a clean ingestion state.

####  Visualization Tier (Frontend & API)

- **Secure Delivery:** A static frontend is hosted on Amazon S3 and distributed globally via Amazon CloudFront using Origin Access Control (OAC).
- **API Access:** The frontend queries an Amazon API Gateway endpoint, which triggers a "Reader" Lambda to poll SQS and display live sentiment results.

## Key Features

- **Zero-Ops Scalability:** Entirely serverless; scales automatically from 1 to 10,000+ messages without manual intervention.
- **Sentiment-Driven SLAs:** Enable businesses to meet stricter Response Time SLAs for dissatisfied customers by isolating negative sentiment.
- **Event-Driven Design:** No polling required; compute only runs when a message is received, minimizing costs ($0 to $1 under Free Tier).
- **Security First:** Implements IAM Least-Privilege policies and secure HTTPS delivery via CloudFront.
- **Real-Time Analytics:** Provides a live dashboard of customer sentiment trends and queue depths.

## Tech Stack

| Category | Technology |
|---|---|
| Compute | AWS Lambda (Python) |
| AI/ML | Amazon Comprehend |
| Storage | Amazon S3 |
| Messaging | Amazon SQS |
| Networking | Amazon API Gateway, Amazon CloudFront |
| Security | AWS IAM, CloudFront OAC |
