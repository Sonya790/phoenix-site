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
                sh 'test -s nonexistent.html'
                sh 'test -s art.html'
                sh 'test -s Dockerfile'
                sh 'grep -qi "<html" index.html'
                sh 'echo "All file tests passed"'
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

        stage('Smoke Test') {
            steps {
                sh 'curl -f --retry 5 --retry-connrefused http://localhost:8081/ -o /dev/null'
                sh 'curl -f http://localhost:8081/art.html -o /dev/null'
                sh 'echo "Website is available"'
            }
        }
    }
}

