
pipeline {
    agent any

    environment {
        DB_PASSWORD = credentials('employee-db-password')
        SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3307/employee_db'
        SPRING_DATASOURCE_USERNAME = 'root'
        DOCKER_IMAGE = 'shreeratna15/employee-management-app'
    }

    stages {
        stage('Build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }

        stage('Docker Build') {
            steps {
                sh 'docker build -t $DOCKER_IMAGE:v3 .'
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-credentials',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push $DOCKER_IMAGE:v3
                        docker logout
                    '''
                }
            }
        }
    }
}

