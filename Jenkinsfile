pipeline {
    agent any
    stages {
        stage('Clonage') {
            steps {
                git branch: 'main', credentialsId: 'github-token', url: 'https://github.com/midox-sys/mon_projet.git'
            }
        }
        stage('Setup') {
            steps {
                sh '''
                python3 -m venv venv
                venv/bin/pip install --default-timeout=100 --retries 10 --upgrade pip
                venv/bin/pip install --default-timeout=100 --retries 10 -r requirements.txt
                '''
            }
        }
        stage('Tests unitaires') {
            steps {
                sh 'venv/bin/python -m pytest tests/'
            }
        }
        stage('SAST - Bandit') {
            steps {
                sh 'venv/bin/bandit -r src/ -ll'
            }
        }
        stage('Secrets Scan - Gitleaks') {
            steps {
                sh 'gitleaks detect -s . -v'
            }
        }
        stage('Docker Build + Scan') {
            steps {
                sh '''
                docker build -t mon_app:latest .
                trivy image --timeout 30m mon_app:latest
                '''
            }
        }
        stage('DAST - OWASP ZAP') {
            steps {
                sh '''
                python3 src/app.py &
                sleep 5
                zap-baseline.py -t http://localhost:5000
                '''
            }
        }
        stage('Clean') {
            steps {
                sh 'rm -rf venv'
            }
        }
    }
    post {
        success {
            echo "Pipeline DevSecOps réussi"
        }
        failure {
            echo "Pipeline échoué - faille détectée"
        }
    }
}
