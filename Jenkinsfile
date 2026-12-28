pipeline {
    agent any
    stages {
        stage("checkout") {
            steps {
                checkout([
                    $class: 'GitSCM',
                    branches: [[name: '*/main']],
                    userRemoteConfigs: [[
                        url: 'https://github.com/pabhishek1994-pixel/sample-jenkins-repo.git',
                        credentailsID: 'git-token'
                    ]]
                ])
            }
        }
        stage("list the files") {
            steps {
                sh '''
                  ls
                '''
            }
        }
    }
}