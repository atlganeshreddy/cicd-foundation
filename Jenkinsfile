pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 20, unit: 'MINUTES')
    }

    environment {
        IMAGE_NAME = 'cicd-foundation-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
                sh 'git rev-parse --short HEAD'
            }
        }

        stage('Test') {
            steps {
                sh '''
                    cd app
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install --quiet -r requirements.txt -r requirements-dev.txt
                    pytest
                '''
            }
        }

        stage('Build image') {
            steps {
                sh '''
                    TAG=$(git rev-parse --short HEAD)
                    docker build -t $IMAGE_NAME:$TAG app
                    docker image ls $IMAGE_NAME
                '''
            }
        }
    }

    post {
        success { echo 'Pipeline finished successfully.' }
        failure { echo 'Pipeline failed. Check the stage logs.' }
    }
}
