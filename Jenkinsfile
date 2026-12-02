pipeline{
  agent any
  stages{
   stage('checkout'){
     steps{
       echo 'source code checkout'
     }
   }
   stage('Build'){
     steps{
        echo 'App building'
     }
   }
   stage('Test'){
      steps{
        echo 'Running tests'
      }
    }  
  }
  stage('Deploy'){
     steps{
        echo 'Deploy'
     }
  }
}
