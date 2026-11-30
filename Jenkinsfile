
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
                stage('Deploy to React EC2') {
            steps {
                echo 'Deploying React application to EC2'

                sshagent(credentials: ['react-ec2-ssh']) {
                    sh '''
                        ssh -o StrictHostKeyChecking=accept-new ubuntu@16.178.85.63 \
                        "mkdir -p /home/ubuntu/react-deploy && rm -rf /home/ubuntu/react-deploy/*"

                        scp -r build/. ubuntu@16.178.85.63:/home/ubuntu/react-deploy/

                        ssh ubuntu@16.178.85.63 '
                            sudo find /var/www/html/ecomapp -mindepth 1 -maxdepth 1 -exec rm -rf {} + &&
                            sudo cp -a /home/ubuntu/react-deploy/. /var/www/html/ecomapp/ &&
                            sudo chown -R www-data:www-data /var/www/html/ecomapp &&
                            sudo nginx -t &&
                            sudo systemctl reload nginx
                        '
                    '''
                }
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
