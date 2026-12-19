pipeline{
    agent any
    
    stages{
        stage('Veryfy source code') {
            steps{
             echo 'Source code downloaded from Github'
		sh 'ls -la'
            }
        }
        stage('Build docker image'){
            steps{
                sh 'docker build -t jenkins-k8s-app:v1 .'
            }
        }
    }
}
pipeline {
    agent any

    stages {
        stage('Verify Source Code') {
            steps {
                echo 'Source code downloaded from GitHub'
                sh 'ls -la'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-k8s-app:v1 .'
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        docker login -u "$DOCKER_USER" --password-stdin <<< "$DOCKER_PASS"
                        docker tag jenkins-k8s-app:v1 "$DOCKER_USER/jenkins-k8s-app:v1"
                        docker push "$DOCKER_USER/jenkins-k8s-app:v1"
                    '''
                }
            }
        }
    }
}
