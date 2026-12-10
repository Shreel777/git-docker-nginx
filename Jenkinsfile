pipeline {
    agent any

    stages {

        stage('Build Docker Image') {
            steps {
                sh 'docker build -t git-docker-nginx:${BUILD_NUMBER} .'
            }
        }

        stage('Verify Docker Image') {
            steps {
                sh 'docker images | grep git-docker-nginx'
            }
        }

        stage('Push Image to Harbor') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'harbor-admin',
                    usernameVariable: 'HARBOR_USERNAME',
                    passwordVariable: 'HARBOR_PASSWORD'
                )]) {
                    sh '''
                        docker tag git-docker-nginx:${BUILD_NUMBER} 10.0.0.41:8081/devops/git-docker-nginx:${BUILD_NUMBER}

                        echo "$HARBOR_PASSWORD" | docker login 10.0.0.41:8081 -u "$HARBOR_USERNAME" --password-stdin

                        docker push 10.0.0.41:8081/devops/git-docker-nginx:${BUILD_NUMBER}

                        docker logout 10.0.0.41:8081
                    '''
                }
            }
        }
    }
}
