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

        stage('Deploy production') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'dmz010-deploy',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    ),
                    usernamePassword(
                        credentialsId: 'dmz020-db1',
                        usernameVariable: 'DB_USER',
                        passwordVariable: 'DB_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x

                        ssh_dmz010() {
                            ssh -o StrictHostKeyChecking=accept-new \
                                -i "$SSH_KEY" \
                                "$SSH_USER@192.0.2.10" "$@"
                        }

                        tar --exclude=.git -czf - . |
                            ssh_dmz010 'mkdir -p ~/dotnet-demo-app && tar -xzf - -C ~/dotnet-demo-app'

                        printf 'DB_USER=%s\\nDB_PASSWORD=%s\\n' "$DB_USER" "$DB_PASSWORD" |
                            ssh_dmz010 'umask 077; cat > ~/dotnet-demo-app/.env'

                        ssh_dmz010 'cd ~/dotnet-demo-app && docker compose --env-file .env -f docker-compose.prod.yml up -d --build'
                    '''
                }
            }
        }

        stage('Test production') {
            steps {
                withCredentials([
                    sshUserPrivateKey(
                        credentialsId: 'dmz010-deploy',
                        keyFileVariable: 'SSH_KEY',
                        usernameVariable: 'SSH_USER'
                    )
                ]) {
                    sh '''
                        set +x
                        ssh -o StrictHostKeyChecking=accept-new \
                            -i "$SSH_KEY" \
                            "$SSH_USER@192.0.2.10" \
                            'curl --fail --silent http://127.0.0.1:8081/ | grep -q "Todo"'
                    '''
                }
            }
        }
    }
}
