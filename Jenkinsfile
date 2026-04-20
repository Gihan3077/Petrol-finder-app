pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                echo 'Building with Gradle...'
                sh './gradlew build'
            }
        }
        stage('Test') {
            steps {
                echo 'Running Tests...'
                // We will add Jest/Selenium commands here later
            }
        }
        stage('Deploy to Staging') {
            steps {
                echo 'Deploying to AWS...'
                // We will add AWS S3/EC2 commands here later
            }
        }
    }
}
