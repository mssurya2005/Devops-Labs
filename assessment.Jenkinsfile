stage('SonarQube Analysis') {
steps {
withCredentials([
string(
credentialsId: 'sonar-token',
variable: 'SONAR_TOKEN'
)
]) {
withSonarQubeEnv('SonarQube') {
sh """
sonar-scanner \
-Dsonar.projectKey=sre-lab-${OWNER} \
-Dsonar.projectName=sre-lab-${OWNER} \
-Dsonar.sources=. \
-Dsonar.python.coverage.reportPaths=coverage.xml \
-Dsonar.token=${SONAR_TOKEN}
"""
}
}
}
}
