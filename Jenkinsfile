pipeline {
    agent any

    triggers {
        pollSCM('H/2 * * * *')
    }

    stages {
        stage('Збирання образу') {
            steps {
                sh 'docker build -t web-ci:latest .'
            }
        }

        stage('Деплой через Jenkins') {
            steps {
                sh 'docker rm -f web-live-jenkins || true'
                sh 'docker run -d --name web-live-jenkins --restart unless-stopped -p 8700:80 web-ci:latest'
            }
        }
    }

    post {
        always {
            script {
                currentBuild.description = "OWNER: ${env.OWNER}"
            }
        }
    }
}
