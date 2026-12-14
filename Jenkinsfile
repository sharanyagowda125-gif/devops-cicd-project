pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out project'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
            }
        }

        stage('Test') {
            steps {
                echo 'Testing application'
                bat 'python --version'
            }
        }
    }
}