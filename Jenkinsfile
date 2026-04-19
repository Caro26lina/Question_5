pipeline{
    agent any
    environment{
        IMAGE_NAME = "app"
        DOCKER_HUB_USER = "caro26lina"
    }
    stages{
        // stage1: clone the code from git 
        stage('Clone'){
            steps{
                git branch: 'main',
                url: 'https://github.com/Caro26lina/Q5.git'
            }
        }
        //  stage2: Build the image 
        stage('Build Image'){
            steps{
                sh 'docker build -t $DOCKER_HUB_USER/$IMAGE_NAME:latest .'
            }
        }
        //  stage3: Push to docker hub
        stage('Push to Docker Hub'){
            steps{
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]){
                    sh '''
                        echo $DOCKER_PASS | docker login -u $DOCKER_USER --password-stdin
                        docker push $DOCKER_HUB_USER/$IMAGE_NAME:latest 
                     '''
                }

            }
        }
        stage('Deploy'){
            steps{
                sh 'docker run -p 5000:5000 $DOCKER_HUB_USER/$IMAGE_NAME:latest'
            }
        }
    }
}