pipeline {
    agent any

    tools {
        maven 'Maven-3.9'   // Name from Jenkins Global Tool Config
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/viji-sarvesh/maven-webappexjenkins.git'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn clean package'
            }
        }

        stage('Deploy to Tomcat') {
            steps {
                // Copy war to Tomcat webapps
                sh '''
                sudo cp target/*.war /var/lib/tomcat9/webapps/
                sudo systemctl restart tomcat9
                '''
            }
        }
    }

    post {
        success {
            echo 'Web App Deployed Successfully on Tomcat!'
        }
        failure {
            echo 'Build or Deployment Failed!'
        }
    }
}
