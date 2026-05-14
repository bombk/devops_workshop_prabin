pipeline {
  agent any
  stages {
    stage('Start'){
      steps {
        echo "Pipeline Started && Login successfully "
      }
    }
    stage('Docker Build') {
      steps {
        sh 'docker build -t bombk98/workshop:latest .'
      }
    }
    stage('Docker Push') {
      steps {
          sh "docker login -u bombk98 -p 'Bom@12345'"
          sh 'docker push bombk98/workshop:latest'
        }
      }
    stage('Clean docker image') {
      steps {
        sh 'docker rmi bombk98/workshop:latest'
      }
    }

    stage('Run docker container') {
      steps {
        sh 'docker run -d -p 80:80 bombk98/workshop:latest'
      }
    }
   
  }
}

