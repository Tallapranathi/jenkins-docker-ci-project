pipeline {

    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting source code from GitHub'
                checkout scm
            }
        }

        stage('Validate') {
            steps {
                echo 'Checking application files'
                sh 'test -f index.html'
                sh 'test -f Dockerfile'
            }
        }

        stage('Docker Build') {
            steps {
                echo 'Building Docker image'
                sh 'docker build -t my-ci-app:v1 .'
            }
        }

        stage('Run Container') {
            steps {
                echo 'Starting application container'
                sh '''
                    docker rm -f my-ci-app || true
                    docker run -d \
                    --name my-ci-app \
                    -p 8081:80 \
                    my-ci-app:v1
                '''
            }
        }

        stage('Test Application') {
            steps {
                sh 'curl --fail http://localhost:8081'
            }
        }
    }
}
