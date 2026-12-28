pipeline {
    agent any
    stages {
        stage("checkout") {
            steps {
                checkout ([
                    $Class: 'GitSCM',
                    branches: [['*/main']],
                    userRemoteConfigs: [[
                        url: 'https://github.com/pabhishek1994-pixel/terraform_prj.git',
                        credentialsID: 'git-token'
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