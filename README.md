# Wild Rides - Serverless Web Application on AWS

A full end-to-end, serverless ride-sharing web application ("Wild Rydes") built using 7 AWS cloud services. The application enables users to register and authenticate, view an interactive map interface, request unicorn ride dispatches to specified locations, store ride transactions in a NoSQL database, and deploy updates automatically via a continuous integration and continuous deployment (CI/CD) pipeline.

*Cloud Services:* AWS Amplify, Amazon Cognito, Amazon API Gateway, AWS Lambda (Node.js 20), Amazon DynamoDB, AWS IAM, Amazon CloudWatch.

*DevOps & Web Frontend:* GitHub (CI/CD Integration), HTML5/CSS3, JavaScript (REST API Integration), JSON Web Tokens (JWT).

---

## 1. System Architecture & AWS Services

The application leverages a completely serverless infrastructure, eliminating the need to provision, manage, or patch virtual servers. Every component scales automatically from zero to meet demand.

### Technical Workflow

![WildRydeArchitechture](./images/WildRydesArchitechture.png)

## 2. Application Features

* **User Registration & Authentication**: Secure user onboarding with password strength enforcement, automated email verification codes, and token-based session management.
* **Interactive Map Interface**: Dynamic frontend map interface allowing users to select pickup coordinates anywhere on the map.
* **Serverless Ride Dispatch Engine**: Real-time matching algorithm that selects available unicorns from the fleet (e.g., Gil, Roxa, Bucephalus) and calculates dispatch details.
* **Transactional NoSQL Storage**: Persistent storage of every ride request, recording the assigned unicorn, pickup location, user identity, and timestamp.
* **Automated CI/CD Pipeline**: Instant web publishing whenever changes are committed to the linked GitHub repository branch.

---

## 3. Step-by-Step Deployment Guide

This repo contains the code files used in this [YouTube video](https://youtu.be/K6v6t5z6AsU).

---

## 4. Configuration Reference

To connect the static frontend with the deployed backend AWS services, update the configuration file located at `js/config.js` in your GitHub repository:

```javascript
window._config = {
    cognito: {
        userPoolId: 'YOUR_USER_POOL_ID',
        userPoolClientId: 'YOUR_APP_CLIENT_ID',
        region: 'YOUR_AWS_REGION'
    },
    api: {
        invokeUrl: 'YOUR_API_GATEWAY_INVOKE_URL'
    }
};
```

Commit the updated `js/config.js` file to your GitHub repository. AWS Amplify will automatically detect the commit and deploy the changes live.

### The Lambda Function Code

Here is the code for the Lambda function, originally taken from the [AWS workshop](https://aws.amazon.com/getting-started/hands-on/build-serverless-web-app-lambda-apigateway-s3-dynamodb-cognito/module-3/ ), and updated for Node 20.x:

```node
import { randomBytes } from 'crypto';
import { DynamoDBClient } from '@aws-sdk/client-dynamodb';
import { DynamoDBDocumentClient, PutCommand } from '@aws-sdk/lib-dynamodb';

const client = new DynamoDBClient({});
const ddb = DynamoDBDocumentClient.from(client);

const fleet = [
    { Name: 'Angel', Color: 'White', Gender: 'Female' },
    { Name: 'Gil', Color: 'White', Gender: 'Male' },
    { Name: 'Rocinante', Color: 'Yellow', Gender: 'Female' },
];

export const handler = async (event, context) => {
    if (!event.requestContext.authorizer) {
        return errorResponse('Authorization not configured', context.awsRequestId);
    }

    const rideId = toUrlString(randomBytes(16));
    console.log('Received event (', rideId, '): ', event);

    const username = event.requestContext.authorizer.claims['cognito:username'];
    const requestBody = JSON.parse(event.body);
    const pickupLocation = requestBody.PickupLocation;

    const unicorn = findUnicorn(pickupLocation);

    try {
        await recordRide(rideId, username, unicorn);
        return {
            statusCode: 201,
            body: JSON.stringify({
                RideId: rideId,
                Unicorn: unicorn,
                Eta: '30 seconds',
                Rider: username,
            }),
            headers: {
                'Access-Control-Allow-Origin': '*',
            },
        };
    } catch (err) {
        console.error(err);
        return errorResponse(err.message, context.awsRequestId);
    }
};

function findUnicorn(pickupLocation) {
    console.log('Finding unicorn for ', pickupLocation.Latitude, ', ', pickupLocation.Longitude);
    return fleet[Math.floor(Math.random() * fleet.length)];
}

async function recordRide(rideId, username, unicorn) {
    const params = {
        TableName: 'Rides',
        Item: {
            RideId: rideId,
            User: username,
            Unicorn: unicorn,
            RequestTime: new Date().toISOString(),
        },
    };
    await ddb.send(new PutCommand(params));
}

function toUrlString(buffer) {
    return buffer.toString('base64')
        .replace(/\+/g, '-')
        .replace(/\//g, '_')
        .replace(/=/g, '');
}

function errorResponse(errorMessage, awsRequestId) {
    return {
        statusCode: 500,
        body: JSON.stringify({
            Error: errorMessage,
            Reference: awsRequestId,
        }),
        headers: {
            'Access-Control-Allow-Origin': '*',
        },
    };
}
```

### The Lambda Function Test Function
Here is the code used to test the Lambda function:

```json
{
    "path": "/ride",
    "httpMethod": "POST",
    "headers": {
        "Accept": "*/*",
        "Authorization": "eyJraWQiOiJLTzRVMWZs",
        "content-type": "application/json; charset=UTF-8"
    },
    "queryStringParameters": null,
    "pathParameters": null,
    "requestContext": {
        "authorizer": {
            "claims": {
                "cognito:username": "the_username"
            }
        }
    },
    "body": "{\"PickupLocation\":{\"Latitude\":47.6174755835663,\"Longitude\":-122.28837066650185}}"
}
```

---

## 6. End-to-End Verification & Testing

1. Open the public Amplify URL in your web browser.
2. Navigate to the registration page (`/register.html`).
3. Create a new user account with a valid email address and password.
4. Retrieve the verification code sent to your email and complete account confirmation (`/verify.html`).
5. Log into the application (`/signin.html`).
6. Navigate to the main ride interface (`/ride.html`).
7. Click anywhere on the map (e.g., Seattle, WA) to set a pickup location and click **Request Unicorn**.
8. Verify that the UI displays a dispatched unicorn arriving at the pickup marker.
9. Open the **Amazon DynamoDB Console** > **Explore table items** and verify that a new transaction record containing the `rideId`, `pickupLocation`, `unicorn`, and `user` attributes has been written to the `rides` table.

---

## 7. Resource Cleanup & Cost Management

To prevent unexpected charges outside the AWS Free Tier, follow these steps to clean up deployed resources:

1. **AWS Amplify**: Navigate to Amplify > App settings > General > Select **Delete app**.
2. **Amazon API Gateway**: Navigate to API Gateway > Select `wildrides` API > Select **Delete**.
3. **AWS Lambda**: Navigate to Lambda > Functions > Select `RequestUnicorn` > Actions > Select **Delete**.
4. **Amazon DynamoDB**: Navigate to DynamoDB > Tables > Select `rides` > Select **Delete table** (confirm deletion of CloudWatch alarms and backups).
5. **Amazon Cognito**: Navigate to Cognito > User Pools > Select `wildrides` > Select **Delete**.
6. **AWS IAM**: Navigate to IAM > Roles > Select `WildRidesLambda` > Delete inline policy and delete role.
7. **Amazon CloudWatch**: Navigate to CloudWatch > Log groups > Select `/aws/lambda/RequestUnicorn` > Select **Delete log group**.
8. **GitHub**: (Optional) Navigate to repository Settings > Danger Zone > Delete repository.
