pipeline {
  agent none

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

    stage('go') {
      agent { label 'go' }
      steps {
        withChecks('go') {
          sh './scripts/tests/gofmt'
          sh './scripts/tests/shell_parse'
          sh './scripts/tests/no_local_replace'
          sh './scripts/tests/go_test'
        }
      }
    }
  }
}
