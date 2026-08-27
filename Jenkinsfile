pipeline {
    agent any

    environment {
        IMAGE_NAME = "backend-app"
        CONTAINER_NAME = "backend-container"

        BACKEND_HOST = "ubuntu@15.135.219.152"

        GITHUB_CREDENTIALS = "EC2 Backend"
        EC2_CREDENTIALS = "github-crededntials"
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: "${GITHUB_CREDENTIALS}",
                    url: 'git@github.com:kiaq-rajesh/https://github.com/kiaq-rajesh/backend.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build -t ${IMAGE_NAME}:latest .
                '''
            }
        }

        stage('Test Docker Image') {
            steps {
                sh '''
                    docker run -d \
                        --name ${CONTAINER_NAME}-test \
                        -p 5000:3000 \
                        ${IMAGE_NAME}:latest

                    sleep 5

                    curl -f http://localhost:5000

                    docker stop ${CONTAINER_NAME}-test
                    docker rm ${CONTAINER_NAME}-test
                '''
            }
        }

        stage('Deploy to Backend EC2') {
            steps {
                sshagent(credentials: ["${EC2_CREDENTIALS}"]) {
                    sh '''
                        docker save ${IMAGE_NAME}:latest | \
                        ssh -o StrictHostKeyChecking=no ${BACKEND_HOST} \
                        'docker load'

                        ssh -o StrictHostKeyChecking=no ${BACKEND_HOST} '
                            docker stop ${CONTAINER_NAME} || true
                            docker rm ${CONTAINER_NAME} || true

                            docker run -d \
                                --name ${CONTAINER_NAME} \
                                -p 5000:3000 \
                                ${IMAGE_NAME}:latest
                        '
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Backend deployed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }
    }
}
