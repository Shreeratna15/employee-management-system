pipeline {
    agent any

    environment {
        DB_PASSWORD = credentials('employee-db-password')
        SPRING_DATASOURCE_URL = 'jdbc:mysql://127.0.0.1:3307/employee_db'
        SPRING_DATASOURCE_USERNAME = 'root'
    }

    stages {
        stage('Build') {
            steps {
                sh 'chmod +x mvnw'
                sh './mvnw clean package'
            }
        }
    }
}
