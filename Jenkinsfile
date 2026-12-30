pipeline {
    agent any 
    parameters {
        choice (
            name: 'BRANCH',
            choices: ['main','dev','qa','test'],
            description: 'Select the branch'
        )
    }
    stages {
        stage('checkout') {
            steps{
                checkout([
                    $class: 'GitSCM',
                    branches: [[name:"*/${params.BRANCH}"]],
                    userRemoteConfigs: [[
                        url: 'https://github.com/pabhishek1994-pixel/sample-jenkins-repo.git',
                        credentialsId: 'git-token'
                    ]]
                ])
            }
        }
        stage('list_the_files') {
            steps{
                sh '''
                  ls
                '''
            }
        }
    }
    post {
        success {
            echo 'stages got sucecessfulle completed'
        }
        failure {
            echo 'failed ur stages'
        }
    }
}