pipeline {
    agent {
        kubernetes {
            yaml '''
apiVersion: v1
kind: Pod
spec:
  containers:
  - name: shell
    image: node:18
    command:
    - sleep
    args:
    - infinity
'''
            defaultContainer 'shell'
        }
    }
    triggers {
      cron 'H/15 * * * 1-5'
    }
    stages {
        stage('NPM Install') {
            steps {
                sh 'npm ci'
            }
        }
    }
}
