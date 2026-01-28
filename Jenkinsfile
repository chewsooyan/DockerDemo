pipeline {
    agent any

    stages {
        stage('Verify') {
            steps {
                bat 'dir'
            }
        }

        stage('Build Docker Image') {
            steps {
                // REPLACE 'YOUR_DOCKER_USERNAME' with your actual Docker Hub username below!
                bat 'docker build -t chewsooyan/github-demo .'
            }
        }

        stage('Push Docker Image') {
            steps {
                // Ensure you have added credentials with ID 'docker-hub-credentials' in Jenkins
                withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', passwordVariable: 'DOCKER_PASSWORD', usernameVariable: 'DOCKER_USERNAME')]) {
                    bat 'docker login -u %DOCKER_USERNAME% -p %DOCKER_PASSWORD%'
                    
                    // REPLACE 'YOUR_DOCKER_USERNAME' here too!
                    bat 'docker push chewsooyan/github-demo'
                }
            }
        }
    }
}
