pipeline {
    agent any

    tools {
        maven 'M2_HOME'
        jdk 'JAVA_HOME'
    }

    environment {
        // Jenkins est installé dans la VM : MySQL (conteneur mysql-devops) est sur localhost
        SPRING_DATASOURCE_URL = 'jdbc:mysql://localhost:3306/test_db?createDatabaseIfNotExist=true'
        BACKEND_IMAGE  = 'ghofranejridi-4ssa1-gestionprojets'
        FRONTEND_IMAGE = 'ghofranejridi-4ssa1-gestionprojets-frontend'
        TAG = "${BUILD_NUMBER}"
    }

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
        // ================= Atelier 5 : SonarQube =================
        stage('SonarQube') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh 'mvn -B -ntp org.sonarsource.scanner.maven:sonar-maven-plugin:sonar'
                    }
                }
            }
        }
        stage('Quality Gate') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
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

        // ================= Atelier 4 : Docker =================
        stage('Docker Build') {
            steps {
                sh 'docker compose build'
                sh 'docker tag ${BACKEND_IMAGE}:latest  ${BACKEND_IMAGE}:${TAG}'
                sh 'docker tag ${FRONTEND_IMAGE}:latest ${FRONTEND_IMAGE}:${TAG}'
            }
        }
        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds',
                                                  usernameVariable: 'DOCKER_USER',
                                                  passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        for IMG in $BACKEND_IMAGE $FRONTEND_IMAGE; do
                            docker tag $IMG:$TAG    $DOCKER_USER/$IMG:$TAG
                            docker tag $IMG:latest  $DOCKER_USER/$IMG:latest
                            docker push $DOCKER_USER/$IMG:$TAG
                            docker push $DOCKER_USER/$IMG:latest
                        done
                        docker logout
                    '''
                }
            }
        }
        stage('Deploy (Docker Compose)') {
            steps {
                sh 'docker compose down || true'
                sh 'docker compose up -d'
                sh 'docker compose ps'
            }
        }

        // ================= Monitoring =================
        stage('Monitoring (Prometheus + Grafana)') {
            steps {
                sh 'docker start prometheus grafana'
                sh 'curl -sf --retry 20 --retry-delay 5 --retry-all-errors http://localhost:9090/-/ready'
                sh 'curl -sf --retry 20 --retry-delay 5 --retry-all-errors http://localhost:3000/api/health'
            }
        }

        // ================= Atelier 7 : Kubernetes =================
        stage('Minikube (Kubernetes)') {
            steps {
                timeout(time: 15, unit: 'MINUTES') {
                    sh '''
                        # SonarQube est mis en pause pour liberer la memoire de la VM
                        docker stop sonarqube
                        docker start minikube
                        sleep 10
                        docker exec minikube systemctl start kubelet
                        k() { docker exec minikube sh -c "/var/lib/minikube/binaries/*/kubectl --kubeconfig=/var/lib/minikube/kubeconfig $*"; }
                        until k get --raw=/readyz; do sleep 5; done
                        k wait --for=condition=Ready node/minikube --timeout=300s
                        k get nodes
                        k delete pod jenkins-pod --ignore-not-found
                        k run jenkins-pod --image=nginx --restart=Never
                        k wait --for=condition=Ready pod/jenkins-pod --timeout=300s
                        k get pods -A
                    '''
                }
            }
        }
    }

    post {
        always {
            sh 'docker stop minikube || true'
            sh 'docker start sonarqube || true'
        }
        success {
            archiveArtifacts artifacts: 'backend/target/*.jar', fingerprint: true
        }
    }
}
