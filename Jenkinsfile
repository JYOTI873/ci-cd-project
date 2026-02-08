pipeline {
    agent any

    environment {
        IMAGE_NAME = "jyoti873/flask-ci-cd"
        TAG = "${BUILD_NUMBER}"
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/JYOTI873/ci-cd-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t $IMAGE_NAME:$TAG .'
            }
        }

        stage('Push Docker Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub',
                    usernameVariable: 'USER',
                    passwordVariable: 'PASS'
                )]) {
                    sh '''
                      docker login -u $USER -p $PASS
                      docker push $IMAGE_NAME:$TAG
                      docker tag $IMAGE_NAME:$TAG $IMAGE_NAME:latest
                      docker push $IMAGE_NAME:latest
                    '''
                }
            }
        }
    }
}
