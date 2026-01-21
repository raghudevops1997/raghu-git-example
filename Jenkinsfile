pipeline {
    agent any

    environment {
        APP_NAME = "demo-app"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Code checked out from GitHub'
            }
        }

        stage('Build') {
            steps {
                echo 'Building application'
                sh 'echo "This is build output" > build.txt'
            }
        }

        stage('Package') {
            steps {
                echo 'Packaging artifact'
                sh 'tar -czf ${APP_NAME}.tar.gz build.txt'
                archiveArtifacts artifacts: '*.tar.gz', fingerprint: true
            }
        }
    }
}

