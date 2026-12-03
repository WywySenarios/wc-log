pipeline {
  agent { label 'go' }

  options {
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '30'))
  }

  stages {
    stage('betterleaks') {
      agent { label 'betterleaks' }
      steps {
        withChecks('betterleaks') {
          sh 'betterleaks git . --redact --no-banner --verbose'
        }
      }
    }

    stage('test') {
      steps {
        withChecks('test') {
          sh './scripts/tests/gofmt'
          sh './scripts/tests/shell_parse'
          sh './scripts/tests/no_local_replace'
          sh './scripts/tests/go_test'
        }
      }
    }
  }

  post {
    always {
      cleanWs()
    }
  }
}
