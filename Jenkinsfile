pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'python3 -m venv venv'
                sh './venv/bin/pip install --upgrade pip'
                // Installs requirements.txt ONLY if the file exists
                sh 'if [ -f requirements.txt ]; then ./venv/bin/pip install -r requirements.txt; fi'
            }
        }
        stage('Test') {
            steps {
                sh './venv/bin/python -m unittest discover'
            }
        }
    }
    post {
        success {
            echo 'Build Successful!'
        }
        failure {
            echo 'Build Failed!'
        }
    }
}
