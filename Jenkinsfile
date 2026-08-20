pipeline {
  agent any 
  
  stages {
    stage ('checkout'){
        steps {
            git branch: 'main', url: 'https://github.com/poojajadhav72301/CI-CD.git'
      }
    }
    stage ('test'){
        steps {
            sh 'test -f index.html'
      }
    }
    stage (deploy){
        steps {
            sh 'sudo cp index.html /var/www/html'
      }
    }
  }
}
