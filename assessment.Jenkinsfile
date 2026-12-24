pipeline {
    agent any

    parameters {
        string(name: 'OWNER', defaultValue: 'user10', description: 'Your lab username (e.g., user10)')
        string(name: 'APP_PORT', defaultValue: '8089', description: 'Your assigned app port')
    }

    stages {

        stage('Init Variables') {
            steps {
                script {
                    TARBALL = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz"
                    SHA_FILE = "sre-lab-${params.OWNER}-${env.BUILD_NUMBER}.tar.gz.sha256"

                    echo "Tarball: ${TARBALL}"
                    echo "SHA File: ${SHA_FILE}"
                }
            }
        }

        stage('Test') {
            steps {
                dir('lab-exam') {
                    sh '''
                        python3 -m venv .venv
                        . .venv/bin/activate

                        # Install only needed packages
                        pip install coverage pytest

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
                        tar -czf "${TARBALL}" app.py Dockerfile
                        sha256sum "${TARBALL}" > "${SHA_FILE}"
                        cat "${SHA_FILE}"
                    '''
                }
            }
        }
    }
}
