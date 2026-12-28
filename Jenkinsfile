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
                checkout([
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

        stage ('Need to check the build number') {
            steps {
                sh '''
                  echo "the build number for this is ${BUILD_NUMBER}"
                  echo "the build url is ${BUILD_URL}"
                  echo "the build id is ${BUILD_ID}"
                '''
            }
        }
    }
}