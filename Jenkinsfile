pipeline {
    agent any
    parameters {
        choice (
            name: 'BRANCH',
            choices: ['main','dev'],
            description: 'select the particular branch'
        )
    }
    stages {
        stage ('checkout') {
            steps {
                checkout: ([
                    $class: 'GitSCM',
                    branches: [[name: "*/${params.BRANCH}"]],
                    userRemoteConfigs: [[
                        url: 'https://github.com/pabhishek1994-pixel/maven-my-app.git',
                        credentials: 'git-token'
                    ]]
                ])
            }
        }
        stage ('listing the files in the repo') {
            steps {
                sh '''
                  ls
                '''
            }
        }
    }
}