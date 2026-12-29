pipeline {
    agent any
    parameters {
        choice (
            name: 'BRANCH',
            choices: ['main','dev'],
            description: 'Select the branch'
        )
    }
    stages{
        stage('checkout') {
            steps {
                checkout([
                    $class: 'GitCSM',
                    branches: [[name:"*/${params.BRANCH}"]],
                    userRemoteConfigs: [[
                        url: 'https://github.com/pabhishek1994-pixel/sample-jenkins-repo.git',
                        credentialsID: 'git-token'
                    ]]
                ])
            }
        }
    }
    post{
        success{
            echo "the pipeline is success"
        }
    }
}