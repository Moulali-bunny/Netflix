pipeline {
    agent any

    tools {
        maven 'Maven-3.9'
        jdk   'JDK-17'
    }

    environment {
        APP_NAME    = 'jenkins-java-project'
        APP_VERSION = '1.0.0'
    }

    stages {

        stage('Checkout') {
            steps {
                echo "Checking out source code..."
                checkout scm
            }
        }

        stage('Build') {
            steps {
                echo "Building ${APP_NAME} v${APP_VERSION}..."
                sh 'mvn clean package -DskipTests'
            }
        }

        stage('Test') {
            steps {
                echo "Running unit tests...."
                sh 'mvn test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }

        stage('Code Coverage') {
            steps {
                echo "Generating code coverage report..."
                sh 'mvn jacoco:report'
            }
        }

        stage('Archive Artifacts') {
            steps {
                echo "Archiving WAR file..."
                archiveArtifacts artifacts: 'target/*.war', fingerprint: true
            }
        }

        stage('Deploy') {
            when {
                branch 'master'
            }
            steps {
                echo "Deploying ${APP_NAME} to server..."
                // Replace with your deploy command, e.g.:
                // sh 'scp target/*.war user@server:/deploy/path/'
                echo "Deploy step: configure your target server here."
            }
        }
    }

    post {
        success {
            echo "Pipeline completed successfully!"
        }
        failure {
            echo "Pipeline FAILED....... Check logs above."
        }
        always {
            cleanWs()
        }
    }
}
