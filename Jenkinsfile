pipeline {
    agent any
    tools {
        maven 'mvn'
        jdk 'java-11'
    }
    stages {
        stage('Checkout the code') {
            steps {
                git branch: 'main', url: 'https://github.com/NourelDin10/Jenkins-CICD.git'
            }
        }
        stage('Build and install') {
            steps {
                sh 'mvn clean install'
            }
        }
        stage('Test app') {
            steps {
                sh 'mvn test'
            }
        }
        stage('Archive Artifact') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar'
            }
        }
        stage('Docker Build and push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'Docker-hub', passwordVariable: 'DOCKERHUB_PASSWORD', usernameVariable: 'DOCKERHUB_USERNAME')]) {
                    sh 'docker build -t noureldinessa/java-cicd-jenkins:v1.0 .'
                    sh 'docker login -u $DOCKERHUB_USERNAME -p $DOCKERHUB_PASSWORD'
                    sh 'docker push noureldinessa/java-cicd-jenkins:v1.0'
                }
            }
        }
    }
}
