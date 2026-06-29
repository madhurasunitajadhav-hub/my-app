pipeline {

    agent any

    

    environment {

        DOCKER_HUB_USER = 'madhura2999'

        IMAGE_NAME = 'web-app'

        IMAGE_TAG = "${BUILD_NUMBER}"

        GITHUB_REPO = 'https://github.com/madhurasunitajadhav-hub/my-app.git'

    }

    

    stages {

        stage('Fetch Code') {

            steps {

                git branch: 'main', url: "${GITHUB_REPO}"

            }

        }

        

        stage('Build Docker Image') {

            steps {

                script {

                    sh "docker build -t ${DOCKER_HUB_USER}/${IMAGE_NAME}:${IMAGE_TAG} ."

                }

            }

        }

        

        stage('Push to Docker Hub') {

            steps {

                script {

                    withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'USER', passwordVariable: 'PASS')]) {

                        sh "echo \$PASS | docker login -u \$USER --password-stdin"

                        sh "docker push ${DOCKER_HUB_USER}/${IMAGE_NAME}:${IMAGE_TAG}"

                    }

                }

            }

        }

        

        stage('Update K8s Deployment') {

            steps {

                script {

                    // Update the running deployment image directly without tracking files

                    sh "kubectl set image deployment/web-app-deployment web-app=${DOCKER_HUB_USER}/${IMAGE_NAME}:${IMAGE_TAG}"

                }

            }

        }

    }

}
