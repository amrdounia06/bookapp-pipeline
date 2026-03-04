pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
        timeout(time: 20, unit: 'MINUTES')
        retry(2)
    }

    environment {
        REPO_URL       = 'https://github.com/malkiAbdelhamid/book-app.git'
        BRANCH         = 'master'
        IMAGE_NAME     = 'book-application'
        CONTAINER_NAME = 'book-app-container'
        EXTERNAL_PORT  = '4000'
    }

    stages {

        stage('Cleanup') {
            steps {
                // Supprime tout le workspace avant de commencer
                deleteDir()
                bat """
                    docker stop ${CONTAINER_NAME} 2>nul || echo "No container to stop"
                    docker rm ${CONTAINER_NAME} 2>nul || echo "No container to remove"
                """
            }
        }

        stage('Clone') {
            steps {
                git branch: "${BRANCH}", url: "${REPO_URL}"
            }
        }

        stage('Install') {
            steps {
                bat 'npm install'
            }
        }

        stage('Test') {
            steps {
                bat 'npm test'
            }
            post {
                success { echo '✅ Tests passed!' }
                failure { echo '❌ Tests failed!' }
            }
        }

        stage('Build Docker Image') {
            steps {
                bat "docker build -t ${IMAGE_NAME}:latest ."
            }
        }

        stage('Approval') {
            steps {
                input message: "Deploy ${IMAGE_NAME} to production?", ok: 'Approve'
            }
        }

        stage('Deploy') {
            steps {
                bat "docker run -d --name ${CONTAINER_NAME} -p ${EXTERNAL_PORT}:3000 ${IMAGE_NAME}:latest"
            }
        }

        stage('Verify Deployment') {
            steps {
                script {
                    def result = bat(
                        script: "docker inspect -f \"{{.State.Running}}\" ${CONTAINER_NAME}",
                        returnStdout: true
                    ).trim()
                    if (result.contains('true')) {
                        echo "✅ Container is running!"
                    } else {
                        error("❌ Container is NOT running!")
                    }
                }
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished'
            cleanWs()
        }
    }
}