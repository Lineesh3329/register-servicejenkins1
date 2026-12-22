// Webhook tetsing - Day 5

pipeline {
    agent any

    environment {
        APP_NAME = 'register-service'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                echo "Source code downloaded successfully"
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME}"
            }
        }

        stage('Test') {
            steps {
                echo "Executing unit tests"
            }
        }

        stage('Build Summary') {
            steps {
                echo "Application: ${APP_NAME}"
                echo "Build completed"
            }
        }
    }

    post {
        success {
            echo 'SUCCESS: Pipeline completed'
        }
        failure {
            echo 'FAILURE: Pipeline failed'
        }
        always {
            echo 'Pipeline execution finished'
        }
    }
}
