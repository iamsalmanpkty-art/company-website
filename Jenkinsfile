// Jenkinsfile - Project 02: Automated CI/CD with Separate Build & Deployment Servers
pipeline {
    agent none

    options {
        skipDefaultCheckout(true)
    }

    environment {
        DOCKERHUB_USERNAME      = 'salmanu87'
        DOCKERHUB_REPOSITORY    = 'company-website'
        DOCKERHUB_CREDENTIAL_ID = 'dockerhub-credentials'
        GITHUB_REPOSITORY_URL   = 'https://github.com/iamsalmanpkty-art/company-website.git'
        IMAGE_NAME              = "${DOCKERHUB_USERNAME}/${DOCKERHUB_REPOSITORY}"
        CONTAINER_NAME          = 'company-website'
    }

    stages {
        // ===== PART 1: BUILD SERVER =====
        stage('Build Server Tasks') {
            agent { label 'build-server' }
            stages {
                stage('Checkout') {
                    steps {
                        git branch: 'main', url: "${GITHUB_REPOSITORY_URL}"
                    }
                }
                stage('Docker Image Build') {
                    steps {
                        sh 'docker build -t $IMAGE_NAME:$BUILD_NUMBER -t $IMAGE_NAME:latest .'
                    }
                }
                stage('Docker Hub Login') {
                    steps {
                        withCredentials([usernamePassword(
                            credentialsId: env.DOCKERHUB_CREDENTIAL_ID,
                            usernameVariable: 'DH_USER',
                            passwordVariable: 'DH_PASS'
                        )]) {
                            sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                        }
                    }
                }
                stage('Docker Image Push') {
                    steps {
                        sh 'docker push $IMAGE_NAME:$BUILD_NUMBER'
                        sh 'docker push $IMAGE_NAME:latest'
                    }
                    post {
                        always {
                            sh 'docker logout'
                        }
                    }
                }
            }
        }

        // ===== PART 2: DEPLOYMENT SERVER =====
        stage('Deployment Server Tasks') {
            agent { label 'deploy-server' }
            stages {
                stage('Check Deployment Server') {
                    steps {
                        sh 'hostname && docker --version'
                    }
                }
                stage('Pull Latest Image') {
                    steps {
                        sh 'docker pull $IMAGE_NAME:latest'
                    }
                }
                stage('Stop Old Container') {
                    steps {
                        sh 'docker stop $CONTAINER_NAME || true'
                        sh 'docker rm $CONTAINER_NAME || true'
                    }
                }
                stage('Run New Container') {
                    steps {
                        sh 'docker run -d --name $CONTAINER_NAME --restart unless-stopped -p 9090:80 $IMAGE_NAME:latest'
                    }
                }
                stage('Verify Deployment') {
                    steps {
                        sh 'sleep 3 && docker ps --filter name=$CONTAINER_NAME'
                        sh 'curl -fsS -o /dev/null http://localhost:9090 && echo "Website is running"'
                    }
                }
            }
            post {
                success {
                    echo 'Done. Open http://<DEPLOYMENT-PUBLIC-IP>:9090 in your browser.'
                }
                failure {
                    echo 'Failed. Read the Console Output to find the stage that failed.'
                }
            }
        }
    }
}
