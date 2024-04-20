In today's fast-paced cloud environment, efficiently managing Elastic Container Service (ECS) resources is crucial for optimizing costs and achieving operational excellence.

In this article, we will explore a custom AWS (Amazon Web Services) solution that leverages Lambda functions, EventBridge rules, and S3 storage to automate the start and stop schedules of ECS services.

To implement this solution, it would be best to create an infrastructure as code (IaC). This approach makes it possible to apply the solution to multiple environments easily. However, I will not cover the IaC implementation in this post to make it easier to explain the solution itself.


***


### Problem:

In non-production environments such as QA, UAT, and DEV, ECS services may not need to run continuously. Nevertheless, manually starting and stopping these services can be time-consuming and error-prone, leading to wasted resources and increased operational overhead.

### Solution:

To automate the time-based running of AWS ECS (Fargate) Services, we can use AWS Lambda functions, EventBridge rules, and S3 storage.

We can create two Lambda functions.

-   The first function will stop ECS services and store their current state in an S3 bucket.
-   The second function will start ECS services based on the stored state.
-   EventBridge rules will trigger these Lambda functions at specified intervals using cron expressions to enforce the desired runtime schedules.

![](https://media.licdn.com/dms/image/D4D12AQFkGDvVhFQbJA/article-inline_image-shrink_1500_2232/0/1713348012283?e=1718841600&v=beta&t=TwgmvvUlHa8KaLboQIL_9-0ikwfr3Qq6kBRmf2QJACw)

Time-Based ECS Schedule Diagram

***

### Benefits:

-   **Cost Optimization:** By stopping ECS services when not in use, organizations can reduce unnecessary resource consumption, leading to cost savings.
-   **Operational Efficiency:** Automation eliminates the need for manual intervention in managing schedules, reducing human error and freeing up valuable time for DevOps teams.
-   **Scalability:** The solution can be easily scaled to manage ECS services across multiple environments and clusters, providing flexibility as the organization grows.

### Implementation:

-   **Stopping ECS Services Lambda Function:** This Lambda function is designed to run on a scheduled basis and is triggered by an EventBridge rule. Its purpose is to retrieve a list of currently running ECS services, along with their associated clusters. For each service, the function sets the desired task count to 0, effectively stopping the service. Furthermore, the function stores a record of all stopped services in an S3 bucket for future reference.
-   **Starting ECS Services Lambda Function:** This Lambda function is responsible for starting ECS services based on a separate EventBridge rule. Its task is to retrieve the list of stopped services from the S3 bucket, and for each service in the list, adjust the desired task count to the desired value. This effectively restarts the service, ensuring that it is up and running.

By implementing such solutions, organizations can align themselves with AWS's best practices and foster a culture of automation and optimization.

I hope the strategies and insights shared here will help you optimize your management of ECS services.

If you have any questions or additional insights to share, please feel free to contact me.


