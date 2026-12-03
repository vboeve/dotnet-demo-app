pipeline {
    agent any

    stages {
        stage('Build staging') {
            steps {
                sh 'bash ./build.sh'
            }
        }

        stage('Test staging') {
            steps {
                sh 'curl --fail --silent http://172.16.0.10:8081/ | grep -q "Todo"'
            }
        }
    }
}
