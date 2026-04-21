pipeline {
    agent any

    environment {
        GIT_LFS_SKIP_SMUDGE = '1'
        IMAGE_NAME = 'mek98/my_ml_model:latest'
    }

    options {
        skipDefaultCheckout(true)
    }

    stages {
        stage('Clone Repository') {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[url: 'https://github.com/Mek98/MLOps.git']]
                ])
            }
        }

        stage('Build Docker Image') {
            steps {
                bat 'docker build -t my_ml_model .'
            }
        }

        stage('Test Model') {
            steps {
                bat 'docker run --rm my_ml_model pytest tests/'
            }
        }

        stage('Push Image to Registry') {
            steps {
                script {
                    docker.withRegistry('', 'mek98') {
                        bat 'docker tag my_ml_model %IMAGE_NAME%'
                        bat 'docker push %IMAGE_NAME%'
                    }
                }
            }
        }

        stage('Deploy to Production') {
            steps {
                bat 'docker rm -f my_ml_model_container || exit 0'
                bat 'docker run -d --name my_ml_model_container -p 5000:5000 %IMAGE_NAME%'
            }
        }
    }
}