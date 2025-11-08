pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'eu-north-1'
        AWS_CREDENTIALS = credentials('aws-credentials')
        LAMBDA_FUNCTION = 'jenkins-lambda-demo'
        ZIP_FILE = 'function.zip'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/Rosealphonsbenny/jenkins-lambda-demo.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm install'
            }
        }

        stage('Package Code') {
            steps {
                sh 'zip -r ${ZIP_FILE} index.js package.json node_modules'
            }
        }

        stage('Deploy to AWS Lambda') {
            steps {
                withAWS(credentials: 'aws-credentials', region: "${AWS_DEFAULT_REGION}") {
                    sh '''
                        aws lambda update-function-code \
                            --function-name ${LAMBDA_FUNCTION} \
                            --zip-file fileb://${ZIP_FILE}
                    '''
                }
            }
        }
    }

    post {
        success {
            echo '✅ Deployment successful!'
        }
        failure {
            echo '❌ Deployment failed. Check console output.'
        }
    }
}
