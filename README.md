# oddball-code-challenge-repo-1758309022060-bergman-devops-engineer

# Coding Challenge

## Problem Description
Josh, for the DevOps Engineer position at Oddball, we are looking for you to demonstrate your skills at a senior level. This challenge involves creating a CI/CD pipeline using GitHub Actions to deploy an application to AWS. You'll also need to manage infrastructure using Terraform.

## Requirements
1. Create a CI/CD pipeline using GitHub Actions that:
   - Builds a Docker image from a provided Dockerfile.
   - Pushes the image to an Amazon ECR repository.
   - Deploys the Docker container to an AWS ECS service.
2. Use Terraform to provision the necessary AWS resources for the application, including:
   - An ECS cluster
   - An ECR repository
   - Required IAM roles and policies
3. Ensure that the pipeline includes appropriate error handling and logging.

## Technical Specifications  
- The application should be a simple Node.js app that responds with "Hello, World!".
- You should use Docker for containerization.
- The Terraform configuration should be versioned in the same repository as the code.
- The CI/CD pipeline must include steps for testing the application before deployment.
- The code must be executable within 90 minutes.

## Starter Files

### File 1: `Dockerfile`
```dockerfile
# Use the official Node.js image
FROM node:14

# Set the working directory
WORKDIR /usr/src/app

# Copy package.json and package-lock.json
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy the rest of the application code
COPY . .

# Expose the port
EXPOSE 8080

# Start the application
CMD ["node", "app.js"]
```

### File 2: `app.js`
```javascript
const express = require('express');
const app = express();
const PORT = process.env.PORT || 8080;

app.get('/', (req, res) => {
    res.send('Hello, World!');
});

app.listen(PORT, () => {
    console.log(`Server is running on port ${PORT}`);
});
```

### File 3: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_ecr_repository" "my_app" {
  name = "my-app-repo"
}

resource "aws_ecs_cluster" "my_app_cluster" {
  name = "my-app-cluster"
}

resource "aws_iam_role" "ecs_task_execution_role" {
  name = "ecsTaskExecutionRole"
  
  assume_role_policy = <<EOF
  {
    "Version": "2012-10-17",
    "Statement": [
      {
        "Effect": "Allow",
        "Principal": {
          "Service": "ecs-tasks.amazonaws.com"
        },
        "Action": "sts:AssumeRole"
      }
    ]
  }
  EOF
}

resource "aws_iam_policy_attachment" "ecs_task_execution" {
  name       = "ecs-task-execution-attach"
  roles      = [aws_iam_role.ecs_task_execution_role.name]
  policy_arn = "arn:aws:iam::aws:policy/service-role/AmazonECSTaskExecutionRolePolicy"
}
```

## Sample Data
No sample data is required for this challenge.

## Evaluation Criteria
- Correct implementation of the CI/CD pipeline.
- Proper use of Docker and Terraform.
- Code quality and best practices.
- Successful deployment to AWS.

## Submission Instructions
Please submit your completed GitHub repository link, including the Dockerfile, app.js, main.tf, and any additional files you create. Ensure that your repository is public and that all instructions are clearly documented in a README file.