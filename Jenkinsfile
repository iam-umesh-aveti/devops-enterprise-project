pipeline {

    agent {
        kubernetes {
            inheritFrom 'build-agent-pod'
        }
    }

    environment {

        AWS_DEFAULT_REGION = "us-east-1"

        AWS_ACCESS_KEY_ID = credentials('aws-access-key-id')
        AWS_SECRET_ACCESS_KEY = credentials('aws-secret-access-key')

        FRONTEND_IMAGE = "593521253968.dkr.ecr.us-east-1.amazonaws.com/frontend-app:latest"

        BACKEND_IMAGE = "593521253968.dkr.ecr.us-east-1.amazonaws.com/backend-app:latest"
    }

    stages {

        stage('checkout code') {
            steps {
                git branch: 'main',
                url: 'https://github.com/Aveti-Umesh/enterprise-devops-platform.git'
            }
        }

        stage('Build Frontend Image') {
            steps {
                container('kaniko') {

                    sh '''
                    /kaniko/executor \
                    --dockerfile=frontend/Dockerfile \
                    --context=$(pwd)/frontend \
                    --destination=$FRONTEND_IMAGE \
                    --cleanup
                    '''
                }
            }
        }

        stage('Build Backend Image') {
            steps {
                container('kaniko') {

                    sh '''
                    /kaniko/executor \
                    --dockerfile=backend/Dockerfile \
                    --context=$(pwd)/backend \
                    --destination=$BACKEND_IMAGE \
                    --cleanup
                    '''
                }
            }
        }

        stage('Deploy to EKS') {
            steps {
                container('helm') {

                    sh '''
                    helm upgrade --install enterprise-app ./enterprise-app \
                    --namespace jenkins \
                    --create-namespace
                    '''
                }
            }
        }
    }
}
