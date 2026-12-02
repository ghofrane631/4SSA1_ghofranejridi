pipeline {
    agent any
    tools {
        maven 'M3'
        jdk 'JDK17'
    }
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/ghofrane631/4SSA1_ghofranejridi.git'
            }
        }
        stage('Clean') {
            steps {
                dir('backend') {
                    sh 'mvn clean'
                }
            }
        }
        stage('Compile') {
            steps {
                dir('backend') {
                    sh 'mvn compile'
                }
            }
        }
        stage('Unit Tests') {
            steps {
                dir('backend') {
                    sh 'mvn test'
                }
            }
        }
        stage('Package JAR') {
            steps {
                dir('backend') {
                    sh 'mvn package -DskipTests'
                }
            }
        }
    }
}
