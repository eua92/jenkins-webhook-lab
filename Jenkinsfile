
pipeline {
    agent any

    stages {
        stage('Environment') {
            steps {
                sh 'whoami'
                sh 'uname -s'
                sh 'java -version'
            }
        }

        stage('Build') {
            steps {
                echo 'Building the application...'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests...'
                sh 'docker run --rm hello-world'
            }
        }
    }

    post {
        success {
            echo 'GitHub integration test successful!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
