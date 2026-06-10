pipeline {
    agent any

    environment {
        DOCKERHUB_USER    = 'backbokri'
        CRED_ID           = 'dockerhub-credentials'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build IdentityProvider') {
            steps {
                bat "podman build -t %DOCKERHUB_USER%/identityprovider:latest -t %DOCKERHUB_USER%/identityprovider:%BUILD_NUMBER% .\\IdentityProvider"
            }
        }

        stage('Build GestionClubs') {
            steps {
                bat "podman build -t %DOCKERHUB_USER%/gestionclubs:latest -t %DOCKERHUB_USER%/gestionclubs:%BUILD_NUMBER% -f .\\GestionClubs\\GestionClubs\\Dockerfile .\\GestionClubs"
            }
        }

        stage('Build Chatbot') {
            steps {
                bat "podman build -t %DOCKERHUB_USER%/chatbot:latest -t %DOCKERHUB_USER%/chatbot:%BUILD_NUMBER% .\\ChatbotService\\Chatbot"
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: "${CRED_ID}",
                    usernameVariable: 'DH_USER',
                    passwordVariable: 'DH_PASS'
                )]) {
                    bat 'podman login docker.io -u %DH_USER% -p %DH_PASS%'

                    bat "podman push %DOCKERHUB_USER%/identityprovider:latest"
                    bat "podman push %DOCKERHUB_USER%/identityprovider:%BUILD_NUMBER%"

                    bat "podman push %DOCKERHUB_USER%/gestionclubs:latest"
                    bat "podman push %DOCKERHUB_USER%/gestionclubs:%BUILD_NUMBER%"

                    bat "podman push %DOCKERHUB_USER%/chatbot:latest"
                    bat "podman push %DOCKERHUB_USER%/chatbot:%BUILD_NUMBER%"
                }
            }
        }

    }

    post {
        always {
            bat "podman rmi %DOCKERHUB_USER%/identityprovider:%BUILD_NUMBER% || exit 0"
            bat "podman rmi %DOCKERHUB_USER%/gestionclubs:%BUILD_NUMBER% || exit 0"
            bat "podman rmi %DOCKERHUB_USER%/chatbot:%BUILD_NUMBER% || exit 0"
        }
        success {
            echo "Pipeline termine avec succes. Images publiees sur Docker Hub."
        }
        failure {
            echo "Pipeline echoue. Verifier les logs ci-dessus."
        }
    }
}
