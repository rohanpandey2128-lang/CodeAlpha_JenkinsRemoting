
pipeline {
    agent {
        label 'windows-agent'
    }

    stages {
        stage('Agent Information') {
            steps {
                bat '''
                    echo ===== JENKINS REMOTING PROJECT =====
                    echo Agent Hostname:
                    hostname

                    echo Current User:
                    whoami

                    echo Java Version:
                    java -version

                    echo Build executed successfully!
                '''
            }
        }

        stage('Build Verification') {
            steps {
                echo 'Jenkins remote agent execution verified.'
            }
        }
    }

    post {
        success {
            echo 'Pipeline completed successfully!'
        }
        failure {
            echo 'Pipeline execution failed.'
        }
    }
}
