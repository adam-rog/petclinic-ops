pipeline {
    agent any
    tools {
        maven 'Maven3'
        jdk 'JDK25'
    }
    environment {
        JAVA_HOME  = tool 'JDK25'
        MAVEN_HOME = tool 'Maven3'
    }
    stages {
        stage('Checkout') {
            steps {
                git url: 'https://github.com/spring-projects/spring-petclinic.git', branch: 'main'
            }
        }
        stage('Build') {
            steps {
                bat '.\\mvnw.cmd clean package'
            }
        }
        stage('Test') {
            steps {
                bat '.\\mvnw.cmd test'
            }
            post {
                always {
                    junit 'target/surefire-reports/*.xml'
                }
            }
        }
    }
}
