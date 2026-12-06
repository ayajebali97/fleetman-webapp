pipeline {
    agent any
    environment {
        IMAGE = 'ayajebali97/fleetman-webapp'
    }
    stages {
        stage('Preparation') {
            steps {
                checkout scm
                sh "git rev-parse --short HEAD > .git/commit-id"
                script {
                    commit_id = readFile('.git/commit-id').trim()
                }
            }
        }
        stage('Code Quality') {
            steps {
                withSonarQubeEnv('sonarqube') {
                    sh '''
                        /opt/sonar-scanner/bin/sonar-scanner \
                          -Dsonar.projectKey=fleetman-webapp \
                          -Dsonar.projectName=fleetman-webapp \
                          -Dsonar.sources=src \
                          -Dsonar.exclusions=**/node_modules/**,**/*.spec.ts,**/assets/** \
                          -Dsonar.sourceEncoding=UTF-8
                    '''
                }
            }
        }
        stage('Image Build') {
            steps {
                echo 'Building....'
                withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
                    sh 'echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin'
                    sh "docker build -t ${env.IMAGE}:${commit_id} ./"
                    sh "docker push ${env.IMAGE}:${commit_id}"
                }
                echo 'build complete'
            }
        }
        stage('Deploy') {
            steps {
                echo 'Deploying to Kubernetes'
                sh "sed -i -r 's|richardchesterwood/k8s-fleetman-webapp-angular:release2|${env.IMAGE}:${commit_id}|' ./manifests/workloads.yaml"
                sh 'kubectl get all'
                sh 'kubectl apply -f ./manifests/'
                sh 'kubectl get all'
                echo 'deployment complete'
            }
        }
    }
}
