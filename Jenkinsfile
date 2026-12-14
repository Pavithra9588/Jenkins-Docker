pipeline {
    agent any

    stages {

        stage('Build Image') {
            steps {
                bat 'docker build -t localhost:5001/abh-app:1 .'
            }
        }

        stage('Run App') {
            steps {
                bat 'docker run --rm localhost:5001/abh-app:1'
            }
        }

        stage('Push Image') {
            steps {
                bat 'docker push localhost:5001/abh-app:1'
            }
        }
    }
}
