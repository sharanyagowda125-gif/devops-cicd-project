
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'GitHub checkout successful'
            }
        }

        stage('Build') {
            steps {
                echo 'Building Docker image'
                bat 'docker build -t devops-cicd-project .'
            }
        }

        stage('Test') {
            steps {
                echo 'Checking Docker image'
                bat 'docker images devops-cicd-project'
            }
        }
    }
}
