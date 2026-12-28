pipeline {
    agent any
    stages {
        parameters {
            choice (
                name: 'BRANCH',
                choices: ['main','dev','qa','prod'],
                description: 'select the branch of it'
            )
        }
        stage("checkout") {
            steps {
               checkout([
                  $class: 'GitSCM',
                  branches: [[name: "*/${params.BRANCH}"]],
                  userRemoteConfigs: [[
                    url: 'https://github.com/pabhishek1994-pixel/terraform_prj.git',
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