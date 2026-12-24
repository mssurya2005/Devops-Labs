pipeline {
    agent { label 'linux-lab' }

    parameters {
        string(name: 'OWNER', defaultValue: 'user10', description: 'Your lab username (e.g., user10)')
        string(name: 'APP_PORT', defaultValue: '8089', description: 'Your assigned app port')
    }

    environment {
        // static placeholders; dynamic values set later
        TARBALL = ""
        SHA_FILE = ""
    }

    stages {

        stage('Init Variables') {
            steps {
                script {
                    env.TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
                    env.SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"
                    echo "Tarball: ${env.TARBALL}"
                    echo "SHA File: ${env.SHA_FILE}"
                }
            }
        }

        stage('Test') {
            steps {
                dir('lab-exam') {
                    sh '''
                        python3 -m venv .venv
                        . .venv/bin/activate
                        pip install -r requirements.txt coverage pytest || true
                        coverage run -m unittest discover -p "test_*.py"
                        coverage xml -o coverage.xml
                        coverage report
                    '''
                }
            }
        }

        stage('Package') {
            steps {
                dir('lab-exam') {
                    sh '''
                        tar -czf "${TARBALL}" app.py requirements.txt Dockerfile
                        sha256sum "${TARBALL}" > "${SHA_FILE}"
                        cat "${SHA_FILE}"
                    '''
                }
            }
        }
    }
}
