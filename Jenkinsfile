
pipeline {
    agent {
        label 'k8s-agent'
    }

    environment {
        DOCKER_IMAGE = 'rdhanushgowda30/beginner-html-site-styled'
        DOCKER_CREDENTIALS = 'dockerhub-credentials'
    }

    options {
        disableConcurrentBuilds()
        timestamps()
    }

    stages {

        stage('Git Checkout') {
            steps {
                checkout scm
                sh 'echo "GitHub source code downloaded successfully"'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} .
                    docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:latest
                '''
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_TOKEN'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_TOKEN" | docker login \
                            -u "$DOCKER_USER" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Deploy to Kubernetes') {
            steps {
                sh '''
                    kubectl apply -f k8s/deployment.yaml
                    kubectl apply -f k8s/service.yaml

                    kubectl set image deployment/beginner-html-site \
                        website=${DOCKER_IMAGE}:${BUILD_NUMBER}

                    kubectl rollout status deployment/beginner-html-site \
                        --timeout=180s
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl get deployments
                    kubectl get pods -o wide
                    kubectl get services
                '''
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Website deployed to Kubernetes!'
        }
        failure {
            echo 'FAILED: Check the Jenkins console output.'
        }
    }
}
