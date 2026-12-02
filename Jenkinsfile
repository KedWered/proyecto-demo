pipeline {
  agent any
  stages {
    stage('Clonar') {
      steps { git branch: 'main', url: 'https://github.com/KedWered/proyecto-demo.git' }
    }
    stage('Construir') {
      steps { sh 'docker build -t mi-app .' }
    }
    stage('Desplegar') {
      steps {
        sh 'docker rm -f mi-app || true'
        sh 'docker run -d --name mi-app -p 8081:80 mi-app'
      }
    }
  }
}