pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    // Jenkins tourne dans la VM Ubuntu (Vagrant) : MySQL est sur localhost:3306
    // (conteneur Docker mysql-devops dans la VM), comme dans application.properties.

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main',
                    credentialsId: 'github-creds',
                    url: 'https://github.com/ghofrane631/4SSA1_ghofranejridi.git'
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

    post {
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
    }
}
