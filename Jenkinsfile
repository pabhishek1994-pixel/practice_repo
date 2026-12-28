pipeline {
    agent any
    stages {
        stage("list the files") {
            steps {
                sh '''
                  ls
                  cat Jenkinsfile
                '''
            }
        }
    }
}