pipeline {

   agent any

   environment {
       AWS_REGION = 'ap-south-1'
       ECR_REPO = 'demo-app-setup'
       ECR_REGISTRY = '314993518745.dkr.ecr.ap-south-1.amazonaws.com/ecr/demo-app-setup'
       IMAGE_TAG = "${BUILD_NUMBER}"
   }

   stages {

       stage('Checkout') {
           steps {
               checkout scm
           }
       }

       stage('Build Docker Image') {
           steps {
               sh '''
               docker build -t $ECR_REPO:$IMAGE_TAG .
               '''
           }
       }

       stage('Login to ECR') {
           steps {
               sh '''
               aws ecr get-login-password --region $AWS_REGION | \
               docker login --username AWS --password-stdin $ECR_REGISTRY
               '''
           }
       }

       stage('Push Image') {
           steps {
               sh '''
               docker tag $ECR_REPO:$IMAGE_TAG $ECR_REGISTRY/$ECR_REPO:$IMAGE_TAG

               docker push $ECR_REGISTRY/$ECR_REPO:$IMAGE_TAG
               '''
           }
       }
   }
}
