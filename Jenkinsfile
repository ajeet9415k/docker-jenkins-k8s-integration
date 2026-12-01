pipeline {
    agent any

    tools {
        maven 'maven'
        jdk 'java 21'
    }

    environment {
        HOME = '/var/jenkins_home'
        XDG_CONFIG_HOME = '/var/jenkins_home/.config'
    }

    stages {
        stage('Git Checkout') {
            steps {
                checkout scmGit(
                    branches: [[name: '*/dev']],
                    extensions: [],
                    userRemoteConfigs: [[url: 'https://github.com/ajeet-lab/docker-jenkins-k8s-integration.git']]
                )
            }
        }

        stage('Maven Build') {
            steps {
                sh '''
                    mvn clean install \
                      -Duser.home=/var/jenkins_home \
                      -Dmaven.repo.local=/var/jenkins_home/.m2/repository
                '''
            }
        }

        stage('Build and Push Image') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        mvn com.google.cloud.tools:jib-maven-plugin:3.4.4:build \
                          -Duser.home=/var/jenkins_home \
                          -Djib.disableUpdateChecks=true \
                          -Dimage=docker.io/ajeet9415/docker-jenkins-k8s-integration:01 \
                          -Djib.to.auth.username=$DOCKER_USER \
                          -Djib.to.auth.password=$DOCKER_PASS \
                          -Dmaven.repo.local=/var/jenkins_home/.m2/repository
                    '''
                }
            }
        }

        stage('Deploy to OpenShift') {
            steps {
                sh '''
                    export PATH="/var/jenkins_home/bin:$PATH"
                    oc project test
                    oc apply -f deployment.yml -n test
                    oc rollout restart deployment/docker-jenkins-k8s-integration -n test
                    oc rollout status deployment/docker-jenkins-k8s-integration -n test --timeout=180s
                '''
            }
        }
    }
}
