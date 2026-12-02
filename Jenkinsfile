pipeline {
  agent any
  environment {
    PATH = "C:\\Users\\kevin\\AppData\\Local\\Programs\\DockerDesktop\\resources\\bin;${env.PATH}"
  }
  stages {
    stage('Clonar') {
      steps { git branch: 'main', url: 'https://github.com/KedWered/proyecto-demo.git' }
    }
    stage('Construir') {
      steps { bat 'docker build -t mi-app .' }
    }
    stage('Desplegar') {
      steps {
        bat 'docker rm -f mi-app || exit /b 0'
        bat 'docker run -d --name mi-app -p 8081:80 mi-app'
      }
    }
  }
}