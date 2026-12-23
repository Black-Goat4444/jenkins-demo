
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Source code downloaded!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker Image...'
                sh 'docker build -t jenkins-demo:${BUILD_NUMBER} .'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing Docker Image...'
                sh 'docker image inspect jenkins-demo:${BUILD_NUMBER}'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying Docker Container...'
                sh '''
                    docker rm -f jenkins-demo || true
                    docker run -d --name jenkins-demo -p 8081:80 jenkins-demo:${BUILD_NUMBER}
                    docker exec jenkins-demo wget -qO- http://127.0.0.1
                '''
            }
        }
    }
}
