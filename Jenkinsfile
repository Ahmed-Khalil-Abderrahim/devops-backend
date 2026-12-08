
pipeline {
    agent any

    stages {
        stage('1. Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Ahmed-Khalil-Abderrahim/devops-backend.git'
            }
        }
        stage('2. Compile') {
            steps {
                sh 'mvn -B clean compile'
            }
        }
        stage('3. Test') {
            steps {
                sh 'mvn -B test'
            }
        }
        stage('4. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                        sh 'mvn -B sonar:sonar -Dsonar.token=$SONAR_TOKEN'
                    }
                }
            }
        }
        stage('5. Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: false
                }
            }
        }
        stage('6. Package') {
            steps {
                sh 'mvn -B package -DskipTests'
            }
        }
    }
}
