pipeline {
    agent any
    
    tools {
        nodejs 'nodejs' // Make sure Node.js is configured in Jenkins
    }
    
    stages {
        stage('Clone') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/JangoBernardofficial/my-node-app.git'
            }
        }
        
        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }
        
        stage('Test') {
            steps {
                sh 'npm test'
            }
            post {
                always {
                    junit 'junit.xml'
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t node-web-app .'
            }
        }
    }
    
    post {
        always {
            echo 'Pipeline completed'
        }
        success {
            echo 'Pipeline succeeded! 🎉'
        }
        failure {
            echo 'Pipeline failed! ❌'
        }
    }
}
