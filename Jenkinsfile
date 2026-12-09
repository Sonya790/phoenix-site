pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Test') {
            steps {
                sh 'test -s index.html'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t phoenix-site .'
            }
        }
    }
} 
