
pipeline {
    agent any

    tools {
        maven 'MAVEN-3.9.16'
    }

    parameters {
        choice(
            name: 'TEST_GROUP',
            choices: ['All', 'Sanity', 'Regression', 'Datadriven', 'Master'],
            description: 'Select TestNG Group to Execute'
        )
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out source code from GitHub'
                checkout scm
            }
        }

        stage('Verify Environment') {
            steps {
                bat 'java -version'
                bat 'mvn -version'
            }
        }

        stage('Build and Test') {
            steps {
                echo "Selected Test Group: ${params.TEST_GROUP}"

                bat 'mvn clean test -P%TEST_GROUP%'
            }
        }
    }

    post {

        always {
			
			    // Publish TestNG Results
			     echo 'Publishing TestNG Results'
        step([
            $class: 'Publisher',
            reportFilenamePattern: 'target/surefire-reports/testng-results.xml'
        ])
        
        // Archive Reports and Screenshots
            echo 'Collecting Test Reports and Screenshots'

            archiveArtifacts(
                artifacts: '''
                    reports/**,
                    screenshots/**,
                    test-output/testng-results.xml,
                    target/surefire-reports/**
                ''',
                allowEmptyArchive: true,
                fingerprint: true
            )
        }

        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
            echo 'Pipeline failed. Please check Console Output.'
        }

        cleanup {
            echo 'Pipeline execution completed.'
        }
    }
}
