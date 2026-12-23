
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code downloaded!'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker Image...'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application...'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Preparing Docker deployment...'
            }
        }
    }
}
