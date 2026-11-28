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
                    if command -v semgrep >/dev/null 2>&1; then
                        semgrep scan --config auto --json --output sast-report.json . || true
                    else
                        echo "Semgrep is not installed"
                    fi
                '''
            }
        }

        stage('Dependency Scan') {
            steps {
                sh '''
                    python3 -m pip install --user pip-audit
                    python3 -m pip_audit -r requirements.txt -f json -o dependency-report.json || true
                '''
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build -t mediplus:${IMAGE_TAG} .
                    docker tag mediplus:${IMAGE_TAG} ${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }

        stage('ECR Login and Push') {
            steps {
                sh '''
                    aws ecr get-login-password --region ${AWS_REGION} |
                    docker login --username AWS --password-stdin ${ECR_REPO%/*}

                    docker push ${ECR_REPO}:${IMAGE_TAG}
                '''
            }
        }
    }

    post {
        success {
            echo 'Mediplus Pipeline Completed Successfully!'
        }
        failure {
            echo 'Mediplus Pipeline Failed. Check Console Output.'
        }
    }
}
