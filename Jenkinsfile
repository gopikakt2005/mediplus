pipeline {
    agent any

    environment {
        AWS_REGION = 'us-east-1'
        ECR_REPO = '265183279684.dkr.ecr.us-east-1.amazonaws.com/mediplus'
        IMAGE_TAG = 'v1'
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/gopikakt2005/mediplus.git'
            }
        }

        stage('SAST Scan') {
            steps {
                sh '''
                    python3 -m venv /tmp/mediplus-sast-venv

                    /tmp/mediplus-sast-venv/bin/pip install semgrep

                    /tmp/mediplus-sast-venv/bin/semgrep scan \
                    --config auto \
                    --json \
                    --output sast-report.json . || true
                '''
            }
        }

        stage('Dependency Scan') {
            steps {
                sh '''
                    python3 -m venv /tmp/mediplus-audit-venv

                    /tmp/mediplus-audit-venv/bin/pip install pip-audit

                    /tmp/mediplus-audit-venv/bin/pip-audit \
                    -r requirements.txt \
                    -f json \
                    -o dependency-report.json || true
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t mediplus:${IMAGE_TAG} .

                    docker tag mediplus:${IMAGE_TAG} \
                    ${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }

        stage('ECR Login') {
            steps {
                sh '''
                    aws ecr get-login-password \
                    --region ${AWS_REGION} |
                    docker login \
                    --username AWS \
                    --password-stdin \
                    265183279684.dkr.ecr.us-east-1.amazonaws.com
                '''
            }
        }

        stage('Push to ECR') {
            steps {
                sh '''
                    docker push ${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'Mediplus DevSecOps Pipeline SUCCESS!'
            echo 'Docker image pushed to AWS ECR.'
        }

        failure {
            echo 'Mediplus Pipeline FAILED. Check Console Output.'
        }

        always {
            echo 'Mediplus Pipeline Execution Completed.'
        }
    }
}
