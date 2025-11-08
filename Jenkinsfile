pipeline {
    agent any

    environment {
        AWS_DEFAULT_REGION = 'eu-north-1'
    }

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/Rosealphonsbenny/jenkins-lambda-demo.git'
            }
        }

        stage('Install Dependencies') {
            steps {
                bat 'npm install'
            }
        }

        stage('Package Code') {
            steps {
                bat 'powershell Compress-Archive -Path index.js,package.json -DestinationPath function.zip -Force'
            }
        }

        stage('Deploy to AWS Lambda') {
            steps {
                withCredentials([[$class: 'AmazonWebServicesCredentialsBinding',
                    credentialsId: 'aws-credentials']]) {
                        bat '''
                        aws lambda update-function-code ^
                        --function-name jenkins-lambda-demo ^
                        --zip-file fileb://function.zip ^
                        --region eu-north-1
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
