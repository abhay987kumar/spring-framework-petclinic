
pipeline {
    agent any

    environment {
        PATH = "/opt/maven/bin:${env.PATH}"
        TOMCAT_WEBAPPS = "/home/abhay/apache-tomcat-11.0.29/webapps"
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Downloading source code from GitHub'
                checkout scm
            }
        }

        stage('Compile') {
            steps {
                echo 'Compiling Java source code'
                sh 'mvn -B clean compile'
            }
        }

        stage('Package') {
            steps {
                echo 'Creating WAR file'
                sh 'mvn -B package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                echo 'Deploying PetClinic to Tomcat 11'

                sh '''
                    WAR_FILE=$(find target -maxdepth 1 -type f -name "*.war" -print -quit)

                    if [ -z "$WAR_FILE" ]; then
                        echo "ERROR: WAR file not found!"
                        exit 1
                    fi

                    echo "Deploying: $WAR_FILE"

                    install -m 0644 "$WAR_FILE" \
                    "$TOMCAT_WEBAPPS/petclinic.war"
                '''
            }
        }
    }

    post {
        success {
            echo 'CI/CD Pipeline completed successfully!'
            echo 'PetClinic URL: http://192.168.1.132:8090/petclinic/'
        }

        failure {
            echo 'Pipeline failed. Check the Console Output.'
        }
    }
}
