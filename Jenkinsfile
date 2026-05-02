pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh 'echo "Building..."'
            }
            post {
                always {
                    sh 'echo "Build stage completed."'
                }
            }
        }
    }
}
