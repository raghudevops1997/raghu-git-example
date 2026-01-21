pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'echo Build step completed'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
                sh 'echo Tests passed'
            }
        }
    }
}
