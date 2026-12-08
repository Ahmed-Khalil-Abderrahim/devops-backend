pipeline {
    agent any

    stages {
        stage('1. Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/Ahmed-Khalil-Abderrahim/devops-backend.git'
                sh '''
                    for z in *.zip; do
                        [ -e "$z" ] && unzip -qo "$z" -d extracted_project
                    done
                    ls -la
                '''
            }
        }
        stage('2. Compile') {
            steps {
                sh '''
                    POM_DIR=$(dirname $(find . -name "pom.xml" | head -n 1))
                    cd "$POM_DIR" && mvn -B clean compile
                '''
            }
        }
        stage('3. Test') {
            steps {
                sh '''
                    POM_DIR=$(dirname $(find . -name "pom.xml" | head -n 1))
                    cd "$POM_DIR" && mvn -B test \
                      -Dtest=!BackendApplicationTests \
                      -Dsurefire.failIfNoSpecifiedTests=false \
                      -Dspring.sql.init.mode=never \
                      -Dspring.jpa.hibernate.ddl-auto=none
                '''
            }
        }
        stage('4. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube') {
                    withCredentials([string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            POM_DIR=$(dirname $(find . -name "pom.xml" | head -n 1))
                            cd "$POM_DIR" && mvn -B org.sonarsource.scanner.maven:sonar-maven-plugin:sonar \
                              -Dsonar.projectKey=backend \
                              -Dsonar.host.url=http://10.0.2.15:9000 \
                              -Dsonar.token=$SONAR_TOKEN
                        '''
                    }
                }
            }
        }
        stage('5. Quality Gate') {
            steps {
                sh 'echo "Skipping waitForQualityGate - check SonarQube dashboard at http://10.0.2.15:9000/dashboard?id=backend"'
            }
        }
        stage('6. Package') {
            steps {
                sh '''
                    POM_DIR=$(dirname $(find . -name "pom.xml" | head -n 1))
                    cd "$POM_DIR" && mvn -B package -DskipTests
                '''
            }
        }
        }
    }
}
