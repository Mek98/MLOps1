pipeline {
 agent any
 stages {
 stage('Clone Repository') {
 steps {
 git 'https://github.com/your-repo.git'
 }
 }
 stage('Build Docker Image') {
 steps {
 sh 'docker build -t my_ml_model .'
 }
 }
 stage('Test Model') {
 steps {
 sh 'docker run my_ml_model pytest tests/'
 }
 }
 stage('Push Image to Registry') {
 steps {
 withDockerRegistry([credentialsId: 'docker-hubcredentials', url: '']) {
 sh 'docker tag my_ml_model
mydockerhub/my_ml_model:latest'
 sh 'docker push
mydockerhub/my_ml_model:latest'
 }
 }
 }
 stage('Deploy to Production') {
 steps {
 sh 'docker run -d -p 5000:5000
mydockerhub/my_ml_model:latest'
 }
 }
 }
}