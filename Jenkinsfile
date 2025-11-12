pipeline {
    agent any

    tools {
        maven 'Maven'     // Name of Maven tool (configured in Jenkins)
        jdk 'Java11'      // Name of JDK tool (configured in Jenkins)
    }

    stages {
        stage('Checkout Code') {
            steps {
                echo 'Pulling code from Git repository...'
                git branch: 'main', url: 'https://github.com/Vaishnavisousuddi/01-maven-ci-pipeline.git'
            }
        }

        stage('Build') {
            steps {
                echo 'Building with Maven...'
                sh 'mvn clean package'
            }
        }

        stage('Run Tests') {
            steps {
                echo 'Running unit tests...'
                sh 'mvn test'
            }
        }

        stage('Archive Artifact') {
            steps {
                echo 'Archiving build artifact...'
                archiveArtifacts artifacts: 'target/*.jar', fingerprint: true
            }
        }
    }

    post {
        success {
            echo '✅ Build successful!'
        }
        failure {
            echo '❌ Build failed. Check logs.'
        }
    }
}
