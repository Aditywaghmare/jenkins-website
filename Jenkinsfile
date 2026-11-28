
pipeline {
    agent any

    stages {

        stage('Checkout') {
            steps {
                echo 'Getting code from GitHub'
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo 'Checking website files'
                sh 'ls -l'
                sh 'test -f index.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying website'

                sh 'cp index.html /var/www/mywebsite/index.html'
            }
        }

        stage('Verify') {
            steps {
                sh 'ls -l /var/www/mywebsite/'
                sh 'cat /var/www/mywebsite/index.html'
            }
        }
    }

    post {
        success {
            echo 'Website deployed successfully!'
        }

        failure {
            echo 'Deployment failed!'
        }
    }
}
