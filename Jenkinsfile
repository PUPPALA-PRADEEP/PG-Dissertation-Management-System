// ==============================================================
// Jenkinsfile — PG Dissertation Management System
// Declarative CI/CD Pipeline
// Stages: Checkout → Build → Test → Push → Deploy
// ==============================================================

pipeline {
    agent any

    // ------ Environment Variables ----------------------------
    environment {
        // DockerHub credentials configured in Jenkins > Credentials
        DOCKERHUB_CREDENTIALS = credentials('dockerhub-credentials')

        // Docker image names (update with your DockerHub username)
        IMAGE_CLIENT = "yourdockerhubusername/pg-dissertation-client"
        IMAGE_SERVER = "yourdockerhubusername/pg-dissertation-server"

        // BUILD_NUMBER is a built-in Jenkins variable (auto-increments)
        IMAGE_TAG = "${BUILD_NUMBER}"

        // GitHub repo (used in notifications/logs)
        APP_NAME = "PG Dissertation Management System"
    }

    // ------ Build Triggers -----------------------------------
    triggers {
        // Poll GitHub every 5 minutes for new commits
        // Replace with GitHub Webhook for production
        pollSCM('H/5 * * * *')
    }

    stages {

        // -------------------------------------------------------
        // STAGE 1: Checkout
        // Jenkins pulls the latest code from GitHub
        // -------------------------------------------------------
        stage('Checkout') {
            steps {
                echo "=================================================="
                echo " Pulling source code from GitHub"
                echo " App: ${APP_NAME}"
                echo "=================================================="
                checkout scm
                sh 'echo "Current branch: $(git rev-parse --abbrev-ref HEAD)"'
                sh 'echo "Latest commit: $(git log -1 --oneline)"'
            }
        }

        // -------------------------------------------------------
        // STAGE 2: Build Docker Images
        // Builds client and server images in parallel
        // -------------------------------------------------------
        stage('Build Docker Images') {
            parallel {

                stage('Build Client Image') {
                    steps {
                        echo 'Building React frontend Docker image...'
                        dir('client') {
                            sh """
                                docker build \
                                  --build-arg VITE_API_URL=/api \
                                  -t ${IMAGE_CLIENT}:${IMAGE_TAG} \
                                  -t ${IMAGE_CLIENT}:latest \
                                  .
                            """
                        }
                        echo "Client image built: ${IMAGE_CLIENT}:${IMAGE_TAG}"
                    }
                }

                stage('Build Server Image') {
                    steps {
                        echo 'Building Node.js backend Docker image...'
                        dir('server') {
                            sh """
                                docker build \
                                  -t ${IMAGE_SERVER}:${IMAGE_TAG} \
                                  -t ${IMAGE_SERVER}:latest \
                                  .
                            """
                        }
                        echo "Server image built: ${IMAGE_SERVER}:${IMAGE_TAG}"
                    }
                }

            }
        }

        // -------------------------------------------------------
        // STAGE 3: Test
        // Basic smoke tests — verifies images start correctly
        // -------------------------------------------------------
        stage('Test') {
            steps {
                echo 'Running smoke tests on Docker images...'

                // Test server image starts without crashing
                sh """
                    docker run --rm \
                      -e MONGO_URI=mongodb://localhost:27017/test \
                      -e JWT_SECRET=test_secret_for_ci \
                      -e PORT=5000 \
                      ${IMAGE_SERVER}:latest \
                      node -e "
                        const express = require('express');
                        const app = express();
                        app.get('/ping', (req, res) => res.send('pong'));
                        console.log('Server image OK — Node.js and Express loaded successfully');
                        process.exit(0);
                      "
                """

                // Test client image — check Nginx binary exists
                sh """
                    docker run --rm \
                      ${IMAGE_CLIENT}:latest \
                      nginx -v
                """

                echo 'All smoke tests passed!'
            }
        }

        // -------------------------------------------------------
        // STAGE 4: Push to Docker Hub
        // Pushes both images to the Docker Hub registry
        // -------------------------------------------------------
        stage('Push to Docker Hub') {
            steps {
                echo 'Logging in to Docker Hub...'
                sh 'echo $DOCKERHUB_CREDENTIALS_PSW | docker login -u $DOCKERHUB_CREDENTIALS_USR --password-stdin'

                echo 'Pushing client image...'
                sh "docker push ${IMAGE_CLIENT}:${IMAGE_TAG}"
                sh "docker push ${IMAGE_CLIENT}:latest"

                echo 'Pushing server image...'
                sh "docker push ${IMAGE_SERVER}:${IMAGE_TAG}"
                sh "docker push ${IMAGE_SERVER}:latest"

                echo 'Images pushed to Docker Hub successfully!'
            }
        }

        // -------------------------------------------------------
        // STAGE 5: Deploy
        // Stops old containers and starts updated ones
        // -------------------------------------------------------
        stage('Deploy') {
            steps {
                echo '=================================================='
                echo ' Deploying Application with Docker Compose'
                echo '=================================================='

                // Stop and remove old running containers (ignore error if none running)
                sh 'docker-compose down --remove-orphans || true'

                // Pull latest images (tagged with latest) and start in detached mode
                sh 'docker-compose pull || true'
                sh 'docker-compose up -d'

                // Wait a few seconds then verify containers are running
                sh 'sleep 10'
                sh 'docker-compose ps'

                echo 'Deployment complete!'
                echo "App running at: http://$(hostname -I | awk '{print $1}')"
            }
        }

    }

    // ------ Post-Build Actions ---------------------------------
    post {

        success {
            echo '=================================================='
            echo ' PIPELINE SUCCESS'
            echo " Build #${BUILD_NUMBER} of ${APP_NAME} deployed!"
            echo '=================================================='
        }

        failure {
            echo '=================================================='
            echo ' PIPELINE FAILED'
            echo ' Check the stage logs above for details.'
            echo '=================================================='
        }

        always {
            // Clean up dangling/unnamed Docker images to save disk space
            echo 'Cleaning up dangling Docker images...'
            sh 'docker image prune -f || true'

            // Logout from Docker Hub
            sh 'docker logout || true'
        }

    }
}
