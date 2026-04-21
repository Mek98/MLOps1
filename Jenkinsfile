pipeline {
    agent any

    stages {
        stage('Clone Repository') {
            steps {
                git 'https://github.com/Mek98/MLOps.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t my_ml_model .'
            }
        }

        stage('Test Model') {
            steps {
                sh 'docker run --rm my_ml_model pytest tests/'
            }
        }

        stage('Push Image to Registry') {
            steps {
                withDockerRegistry([credentialsId: 'mek98', url: '']) {
                    sh 'docker tag my_ml_model mek98/my_ml_model:latest'
                    sh 'docker push mek98/my_ml_model:latest'
                }
            }
        }

        stage('Deploy to Production') {
            steps {
                sh 'docker run -d -p 5000:5000 mek98/my_ml_model:latest'
            }
        }
    }
}