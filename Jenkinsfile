pipeline {
    agent any

    environment {
        AWS_ACCOUNT_ID = "314993518745"
        AWS_REGION     = "ap-south-1"
        ECR_REPO       = "demo-app-setup"
        IMAGE_TAG      = "v1"
        ECR_REGISTRY   = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_URI      = "${ECR_REGISTRY}/${ECR_REPO}:${IMAGE_TAG}"
    }

    stages {
        stage('Checkout Code') {
            steps {
                checkout scm
            }
        }

        stage('Verify Tools') {
            steps {
                sh '''
                    git --version
                    docker --version
                    aws --version
                '''
            }
        }

        stage('Login to AWS ECR') {
            steps {
                sh '''
                    aws ecr get-login-password --region $AWS_REGION | \
                    docker login --username AWS --password-stdin $ECR_REGISTRY
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t $ECR_REPO:$IMAGE_TAG .
                '''
            }
        }

        stage('Tag Docker Image') {
            steps {
                sh '''
                    docker tag $ECR_REPO:$IMAGE_TAG $IMAGE_URI
                '''
            }
        }

        stage('Push Image to ECR') {
            steps {
                sh '''
                    docker push $IMAGE_URI
                '''
            }
        }
    }

    post {
        success {
            echo "Docker image pushed successfully to AWS ECR: ${IMAGE_URI}"
        }

        failure {
            echo "Pipeline failed. Check Jenkins console logs."
        }
    }
}
