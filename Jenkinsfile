pipeline {
  agent any
  stages {
    stage('Hello') {
      steps {
        sh 'echo Hello from Jenkins'
      }
    }
    stage('Check Files') {
      steps {
        sh 'ls -la && test -f app.py && test -f Dockerfile'
      }
    }
  }
}
