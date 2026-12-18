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

                kubectl apply -f deployment.yml

                kubectl apply -f service.yml


                echo "Waiting for Deployment Rollout..."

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


                echo "Checking All Resources..."

                kubectl get all

                '''

            }

        }





        stage('Start Port Forward') {

            steps {

                sh '''

                echo "Starting Kubernetes Port Forward..."


                # Stop previous port-forward if running

                pkill -f "kubectl port-forward" || true



                nohup kubectl port-forward \
                service/kubedeploy-service \
                30080:80 \
                --address=0.0.0.0 \
                > /tmp/port-forward.log 2>&1 </dev/null &



                sleep 10



                echo "Checking Port Forward Status..."

                cat /tmp/port-forward.log



                echo "Application URL:"

                echo "http://EC2_PUBLIC_IP:30080"

                '''

            }

        }


    }



    post {


        success {

            echo "✅ CI/CD Pipeline Completed Successfully"

            echo "Docker Image Built and Pushed"

            echo "Application Deployed on Kubernetes"

            echo "Kubernetes Port Forward Started"

        }



        failure {

            echo "❌ CI/CD Pipeline Failed"

        }


    }

}
