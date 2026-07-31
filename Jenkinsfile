pipeline {
    agent any

    environment {
        REGISTRY_USER = 'eswarpala1988'
        IMAGE_NAME    = 'k8s-demo-app'
        IMAGE_TAG     = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                script {
                    sh "docker build -t ${REGISTRY_USER}/${IMAGE_NAME}:${IMAGE_TAG} ."
                    sh "docker tag ${REGISTRY_USER}/${IMAGE_NAME}:${IMAGE_TAG} ${REGISTRY_USER}/${IMAGE_NAME}:latest"
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                script {
                    withCredentials([usernamePassword(credentialsId: 'dockerhub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {
                        sh "echo \$PASS | docker login -u \$USER --password-stdin"
                        sh "docker push ${REGISTRY_USER}/${IMAGE_NAME}:${IMAGE_TAG}"
                        sh "docker push ${REGISTRY_USER}/${IMAGE_NAME}:latest"
                    }
                }
            }
        }

      stage('Deploy to Kubernetes') {
            steps {
                script {
                    sh "sed -i 's|IMAGE_TAG|${IMAGE_TAG}|g' k8s/deployment.yaml"
                    sh "kubectl apply -f k8s/ --validate=false"
                }
            }
        }
    }
}
