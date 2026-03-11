pipeline {
    agent any

    stages {

        stage('Clone') {
            steps {
             git branch: 'main', url: 'https://github.com/aakash-rio/product-inventory-project.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t inventory-app .'
            }
        }

        stage('Deploy Kubernetes') {
            steps {
                sh 'kubectl apply -f deployment.yaml'
            }
        }
    }
}
