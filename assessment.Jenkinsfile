pipeline {
    agent { label 'linux-lab' }

    environment {
        OWNER = "${OWNER}"              // must be defined somewhere (folder/job parameter/global env)
        SONAR_HOST_URL = "${SONAR_HOST_URL}"   // must be defined globally or in Jenkins config
    }

    stages {

        stage('Checkout') {
            steps {
                git branch: 'master', url: 'https://github.com/sujitgh/devops-lab.git'
            }
        }

        stage('Run Tests & Coverage') {
            steps {
                sh '''
                    python3 -m venv .venv
                    .venv/bin/pip install -r requirements.txt coverage
                    .venv/bin/coverage run --source=. -m unittest discover
                    .venv/bin/coverage xml
                '''
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                    sh '''
                        echo "SONAR_HOST_URL=$SONAR_HOST_URL"

                        sonar-scanner \
                          -Dsonar.projectKey=sre-lab-${OWNER} \
                          -Dsonar.projectName=sre-lab-${OWNER} \
                          -Dsonar.sources=. \
                          -Dsonar.tests=. \
                          -Dsonar.python.coverage.reportPaths=coverage.xml \
                          -Dsonar.host.url=$SONAR_HOST_URL \
                          -Dsonar.token=$SONAR_TOKEN
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                script {
                    def qg = waitForQualityGate abortPipeline: false
                    env.GATE_STATUS = qg.status
                    echo "Quality Gate status: ${qg.status}"

                    withCredentials([string(credentialsId: 'sonar-token', variable: 'SONAR_TOKEN')]) {
                        sh '''
                            echo "Fetching coverage metric from SonarQube..."
                            curl -s -u $SONAR_TOKEN: \
                              "$SONAR_HOST_URL/api/measures/component?component=sre-lab-${OWNER}&metricKeys=coverage"
                            echo ""
                        '''
                    }

                    if (qg.status != 'OK') {
                        currentBuild.result = 'UNSTABLE'
                        echo "Quality Gate FAILED. This build will NOT be promoted to release."
                    } else {
                        echo "Quality Gate PASSED. This build can be promoted to release."
                    }
                }
            }
        }
    }

    post {
        always {
            echo "Pipeline completed."
        }
    }
}
