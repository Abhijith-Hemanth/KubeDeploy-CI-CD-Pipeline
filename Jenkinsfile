pipeline {

    agent any

    environment {

        IMAGE_NAME = "abhijithhemanth/kubedeploy-cicd"
        IMAGE_TAG = "latest"

    }


    stages {


        stage('Checkout Code') {

            steps {

                git branch: 'main',
                    url: 'https://github.com/Abhijith-Hemanth/KubeDeploy-CI-CD-Pipeline.git'

            }

        }



        stage('Build Docker Image') {

            steps {

                sh '''

                echo "Building Docker Image..."

                docker build -t $IMAGE_NAME:$IMAGE_TAG .

                '''

            }

        }



        stage('Login to Docker Hub') {

            steps {

                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-creds',
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {


                    sh '''

                    echo "Logging into Docker Hub..."

                    echo $DOCKER_PASS | docker login \
                    -u $DOCKER_USER \
                    --password-stdin

                    '''

                }

            }

        }



        stage('Push Docker Image') {

            steps {

                sh '''

                echo "Pushing Image to Docker Hub..."

                docker push $IMAGE_NAME:$IMAGE_TAG

                '''

            }

        }




        stage('Deploy to Kubernetes') {

            steps {

                sh '''

                echo "Deploying Application to Kubernetes..."

                kubectl apply -f deployment.yaml

                kubectl apply -f service.yaml


                echo "Waiting for Deployment..."

                kubectl rollout status deployment/kubedeploy-deployment

                '''

            }

        }




        stage('Verify Kubernetes Deployment') {

            steps {

                sh '''

                echo "Checking Pods..."

                kubectl get pods


                echo "Checking Services..."

                kubectl get svc


                '''

            }

        }


    }



    post {


        success {

            echo "✅ CI/CD Pipeline Completed Successfully"

            echo "Application deployed on Kubernetes"

        }


        failure {

            echo "❌ Pipeline Failed"

        }


    }

}
