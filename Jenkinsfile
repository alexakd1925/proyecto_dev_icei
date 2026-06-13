pipeline {
    agent any

    environment {
        DOCKER_IMAGE = "alexacademy33/servidor-nginx-web1:1.0"
        DOCKER_CREDS = credentials('docker-hub-credentials')
    }

    stages {
        stage('1. Checkout del Codigo') {
            steps {
                checkout scm
            }
        }

        stage('2 Pruebas y Construccion (Build)') {
            steps {
                script {
                    echo "Construyendo la imagen en Docker..."
                    sh "docker build -t ${DOCKER_IMAGE}:${BUILD_NUMBER} ."
                    sh "docker tag ${DOCKER_IMAGE}:${BUILD_NUMBER} ${DOCKER_IMAGE}:last"
                }
            }
        }

        stage('3 Subir a Docker Hub (Push)') {
            steps {
                script {
                    echo "Iniciando sesion en Docker Hub..."
                    sh "echo ${DOCKER_CREDS_PSW} | docker login -u ${DOCKER_CREDS_USR} --password-stdin"

                    echo "Subiendo imagenes..."
                    sh "docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}"
                    SH "docker push ${DOCKER_IMAGE}:latest" 
                }
            }
        }

        stage('4 Despliegue en AWS (Deploy)'){
            steps {
                script {
                    echo "Desplegando la nueva version en el servidor..."
                    sh "docker compose pull"
                    sh "docker compose up -d"
                    sh "docker system prune -af"
                }
            }
        }
    }
    post {
    always {
        sh "docker logout"
    }
    success {
        echo "!Despliegue exitoso! La aplicacion esta corriendo en AWS"
    }
    failure {
        echo "El pipeline fallo, Revisa los logs"
    }
  }
}
