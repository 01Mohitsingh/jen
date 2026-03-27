pipeline {
    agent any

    stages {

        stage('Clone Code') {
            steps {
                git 'https://github.com/01Mohitsingh/jen.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t jenkins-app .'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d -p 3000:3000 --name myapp jenkins-app'
            }
        }
    }
}
