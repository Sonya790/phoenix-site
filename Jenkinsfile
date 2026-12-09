pipeline {
    agent any

    options {
        skipDefaultCheckout()
    }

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

        stage('Deploy') {
            steps {
                sh 'docker rm -f phoenix-web || true'
                sh 'docker run -d --name phoenix-web -p 8081:80 phoenix-site'
            }
        }
    }
}



