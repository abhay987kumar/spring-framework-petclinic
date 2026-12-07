pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '20'))
        disableConcurrentBuilds()
        timestamps()
    }

    environment {
        MAVEN_OPTS = '-Xmx1g -Djava.awt.headless=true'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build and Test') {
            steps {
                sh '''
                    set -eu
                    chmod +x mvnw
                    ./mvnw --batch-mode --no-transfer-progress clean verify -P css
                '''
            }
            post {
                always {
                    junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true
                }
            }
        }

        stage('Archive WAR') {
            steps {
                archiveArtifacts artifacts: 'target/petclinic.war', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'Petclinic build and tests completed successfully.'
        }
        failure {
            echo 'Petclinic pipeline failed. Check the stage logs and test reports.'
        }
        always {
            cleanWs()
        }
    }
}
