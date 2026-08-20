pipeline {
  agent any 
  
  stages {
    stage ('checkout'){
      step {
         git branch: 'main', url: 'https://github.com/poojajadhav72301/CI-CD.git'
      }
    }
    stage ('test'){
      step {
        sh 'test -f index.html'
      }
    }
    stage (deploy){
      step {
        sh 'sudo cp index.html /var/www/html'
      }
    }
  }
}
