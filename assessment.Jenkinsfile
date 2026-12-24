pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER', defaultValue: 'user10')
        string(name: 'APP_PORT', defaultValue: '9005')
    }

    environment {
        LAB_SONAR_URL = 'http://16.112.33.126:9000'
        ART_URL = "http://16.112.33.126:8081/artifactory"
        TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
        SHA_FILE = "${TARBALL}.sha256"
        DEV_PATH = "training-local/${params.OWNER}/dev"
        RELEASE_PATH = "training-local/${params.OWNER}/release"
    }

    stages {

        stage('Test') {
            steps {
                sh '''
                    python3 -m venv .venv
                    . .venv/bin/activate
                    pip install -r requirements.txt coverage pytest
                    coverage run --source=app -m unittest discover -p "test_*.py"
                    coverage xml -o coverage.xml
                    coverage report
                '''
            }
        }

        stage('Package') {
            steps {
                sh '''
                    tar -czf "$TARBALL" app.py requirements.txt Dockerfile
                    sha256sum "$TARBALL" > "$SHA_FILE"
                    cat "$SHA_FILE"
                '''
            }
        }

        stage('Publish to DEV') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'user10-jForg',
                        usernameVariable: 'JF_USER',
                        passwordVariable: 'JF_PASS'
                    )
                ]) {
                    sh '''
                        curl -u "$JF_USER:$JF_PASS" -T "$TARBALL" \
                            "$ART_URL/${DEV_PATH}/${TARBALL}"

                        curl -u "$JF_USER:$JF_PASS" -T "$SHA_FILE" \
                            "$ART_URL/${DEV_PATH}/${SHA_FILE}"

                        echo "Published to ${DEV_PATH}"
                    '''
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withCredentials([
                    string(credentialsId: 'user19sonar', variable: 'SONAR_TOKEN')
                ]) {
                    sh '''
                        set +x
                        sonar-scanner \
                          -Dsonar.host.url="$LAB_SONAR_URL" \
                          -Dsonar.projectKey="sre-lab-$OWNER" \
                          -Dsonar.sources=. \
                          -Dsonar.inclusions=app.py \
                          -Dsonar.python.coverage.reportPaths=coverage.xml
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                withCredentials([
                    string(credentialsId: 'user19sonar', variable: 'SONAR_TOKEN')
                ]) {
                    script {
                        def gate = sh(
                            returnStdout: true,
                            script: '''
                                set +x
                                python3 - <<'PY'
import os, json, time, base64, urllib.request
url = os.environ['LAB_SONAR_URL'].rstrip('/')
token = os.environ['SONAR_TOKEN']
auth = base64.b64encode((token + ':').encode()).decode()

def get(path):
    req = urllib.request.Request(url + path,
        headers={'Authorization': 'Basic ' + auth})
    return json.load(urllib.request.urlopen(req, timeout=30))

with open('.scannerwork/report-task.txt') as f:
    data = dict(line.strip().split('=', 1) for line in f if '=' in line)

for i in range(60):
    task = get('/api/ce/task?id=' + data['ceTaskId'])['task']
    if task['status'] == 'SUCCESS':
        break
    if task['status'] in ('FAILED', 'CANCELED'):
        raise RuntimeError(task['status'])
    time.sleep(5)
else:
    raise RuntimeError('SonarQube analysis timed out')

result = get('/api/qualitygates/project_status?analysisId=' + task['analysisId'])
print(result['projectStatus']['status'])
PY
                            '''
                        ).trim()

                        env.GATE_STATUS = gate
                        echo "Quality Gate Status: ${gate}"

                        if (gate != 'OK') {
                            unstable('Quality gate failed. Build will not be promoted.')
                        } else {
                            echo 'Quality gate passed.'
                        }
                    }
                }
            }
        }
        stage('Promote to Release') {
            when {
                expression { env.GATE_STATUS == 'OK' }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'user10-jForg',
                        usernameVariable: 'JF_USER',
                        passwordVariable: 'JF_PASS'
                    )
                ]) {
                    sh '''
                        curl -u "$JF_USER:$JF_PASS" -X COPY \
                            "$ART_URL/${DEV_PATH}/${TARBALL}" \
                            "$ART_URL/${RELEASE_PATH}/${TARBALL}"

                        curl -u "$JF_USER:$JF_PASS" -X COPY \
                            "$ART_URL/${DEV_PATH}/${SHA_FILE}" \
                            "$ART_URL/${RELEASE_PATH}/${SHA_FILE}"

                        echo "Promoted to ${RELEASE_PATH}"
                    '''
                }
            }
        }

        stage('Verify Promotion SHA256') {
            when {
                expression { env.GATE_STATUS == 'OK' }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'user10-jForg',
                        usernameVariable: 'JF_USER',
                        passwordVariable: 'JF_PASS'
                    )
                ]) {
                    script {
                        def original_sha = sh(
                            returnStdout: true,
                            script: '''
                                curl -u "$JF_USER:$JF_PASS" -s \
                                "$ART_URL/${DEV_PATH}/${SHA_FILE}" \
                                | cut -d " " -f1
                            '''
                        ).trim()

                        def release_sha = sh(
                            returnStdout: true,
                            script: '''
                                curl -u "$JF_USER:$JF_PASS" -s \
                                "$ART_URL/${RELEASE_PATH}/${TARBALL}" \
                                | sha256sum | cut -d " " -f1
                            '''
                        ).trim()

                        echo "Original SHA: ${original_sha}"
                        echo "Release SHA:  ${release_sha}"

                        if (original_sha != release_sha) {
                            error("SHA256 mismatch! Promotion corrupted the file.")
                        } else {
                            echo "SHA256 verified: release file matches original."
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: '*.tar.gz,*.sha256,coverage.xml',
                allowEmptyArchive: true
            )
        }
    }
}
