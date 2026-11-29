
pipeline {
    agent any

    environment {
        CI = 'true'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out React source code'
                checkout scm
            }
        }

        stage('Install Dependencies') {
            steps {
                echo 'Installing npm dependencies'
                sh 'node -v'
                sh 'npm -v'
                sh 'npm ci'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running React application tests'
                sh 'npm test -- --watchAll=false'
            }
        }

        stage('Production Build') {
            steps {
                echo 'Creating production build'
                sh 'npm run build'
            }
        }

        stage('Verify Build') {
            steps {
                echo 'Verifying production files'
                sh 'ls -lh build/'
            }
        }
        
        stage('Archive Production Build') {
            steps {
                echo 'Archiving React production build'
                archiveArtifacts artifacts: 'build/**',
                                 fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'React CI Pipeline completed successfully!'
        }

        failure {
            echo 'React CI Pipeline failed. Check the console output.'
        }

        always {
            echo 'Jenkins Pipeline execution completed.'
        }
    }
}
