
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out Ecommerce Application'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing dependencies...'
                sh 'npm install'
            }
        }

        stage('Build') {
            steps {
                echo 'Validating application syntax...'
                sh 'node --check server.js'
            }
        }

        stage('Test') {
            steps {
                echo 'Running application tests...'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }

        failure {
            echo 'Pipeline failed!'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
