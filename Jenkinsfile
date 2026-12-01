pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Ahmed-Khalil-Abderrahim/devops-backend.git'
            }
        }

        stage('Unzip and Compile') {
            steps {
                sh '''
                    unzip -o backend.zip -d extracted_backend
                    if [ -f extracted_backend/pom.xml ]; then
                        mvn -f extracted_backend/pom.xml compile
                    elif [ -f extracted_backend/backend/pom.xml ]; then
                        mvn -f extracted_backend/backend/pom.xml compile
                    else
                        echo "pom.xml introuvable dans extracted_backend"
                        exit 1
                    fi
                '''
            }
        }

        stage('tests unitaires') {
            steps {
                sh '''
                    if [ -f extracted_backend/pom.xml ]; then
                        mvn -f extracted_backend/pom.xml test
                    else
                        mvn -f extracted_backend/backend/pom.xml test
                    fi
                '''
            }
        }

        stage('test statiques') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            if [ -f extracted_backend/pom.xml ]; then
                                POM_PATH="extracted_backend/pom.xml"
                            else
                                POM_PATH="extracted_backend/backend/pom.xml"
                            fi

                            mvn -f "$POM_PATH" sonar:sonar \
                              -Dsonar.projectKey=devops-backend \
                              -Dsonar.host.url=$SONAR_HOST_URL \
                              -Dsonar.token=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }
    }
}
