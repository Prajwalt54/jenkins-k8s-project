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
