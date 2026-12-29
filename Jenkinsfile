
pipeline {
    agent any

    environment {
        BACKEND = 'goodreads-backend'
        FRONTEND = 'goodreads-frontend'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Nitesh30052/Goodreads_Repository.git'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t $BACKEND:$BUILD_NUMBER ./Goodreads_backend'
                sh 'docker build -t $FRONTEND:$BUILD_NUMBER ./goodreads-frontend'
            }
        }

        stage('Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh 'echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin'
                    sh 'docker push $BACKEND:$BUILD_NUMBER'
                    sh 'docker push $FRONTEND:$BUILD_NUMBER'
                }
            }
        }
    }
}
