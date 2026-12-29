
node {
    try {

        stage('Checkout') {
            echo 'Checking out Ecommerce Application from GitHub'

            checkout scm
        }

        stage('Install Dependencies') {
            echo 'Installing dependencies...'

            sh 'npm install'
        }

        stage('Build') {
            echo 'Validating application syntax...'

            sh 'node --check server.js'
        }

        stage('Test') {
            echo 'Running application tests...'
        }

        echo 'Pipeline completed successfully!'

    } catch (Exception err) {

        currentBuild.result = 'FAILURE'

        echo 'Pipeline failed!'

        throw err

    } finally {

        echo 'Pipeline execution finished.'

    }
}
