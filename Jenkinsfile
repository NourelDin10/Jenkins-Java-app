//call-shared-library
@Library('sys-adm') _

pipeline {
    agent any
    tools {
        maven 'mvn'
        jdk 'java-11'
    }
    stages {
        stage('Checkout the code') {
            steps {
                git branch: 'main', url: 'https://github.com/Hassan-Eid-Hassan/cicd-lab2.git'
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
        stage('login to docker hub') {
            steps {
                script {
                    def dockerclass = new edu.iti.docker()
                    withCredentials([usernamePassword(credentialsId: 'Docker-hub', passwordVariable: 'DOCKERHUB_PASSWORD', usernameVariable: 'DOCKERHUB_USERNAME')]) {
                        dockerclass.login("${DOCKERHUB_USERNAME}", "${DOCKERHUB_PASSWORD}")
                    }
                }
            }
        }
        
        
        stage('Docker Build and push') {
            steps {
                script {
                    def dockerclass = new edu.iti.docker()
                    dockerclass.build("noureldinessa/java-cicd-jenkins","v${BUILD_NUMBER}")
                    dockerclass.push("noureldinessa/java-cicd-jenkins","v${BUILD_NUMBER}")
                }
            }
        }

    }
}
