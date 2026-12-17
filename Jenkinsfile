
pipeline {
    agent {
        label 'k8 agent 2'
    }

    parameters {
        choice(
            name: 'ACTION',
            choices: ['DEPLOY', 'ROLLBACK'],
            description: 'Choose deployment or rollback'
        )

        choice(
            name: 'ENVIRONMENT',
            choices: ['qa', 'dev'],
            description: 'Choose environment'
        )

        string(
            name: 'VERSION',
            defaultValue: '12',
            description: 'Docker image version to deploy'
        )

        string(
            name: 'ROLLBACK_REVISION',
            defaultValue: '2',
            description: 'Helm revision to roll back to'
        )
    }

    environment {
        DOCKER_IMAGE = 'diyanshi/qa-session'
        DOCKER_CREDENTIALS = 'dockerhub credentials'
        RELEASE_NAME = 'qa-session'
    }

    stages {
        stage('Git Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/divyap612/QA-CI-CD.git'
            }
        }

        stage('Build Docker Image') {
            when {
                expression { params.ACTION == 'DEPLOY' }
            }
            steps {
                sh '''
                    docker build -t ${DOCKER_IMAGE}:${VERSION} .
                '''
            }
        }

        stage('Push Docker Image') {
            when {
                expression { params.ACTION == 'DEPLOY' }
            }
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: "${DOCKER_CREDENTIALS}",
                        usernameVariable: 'DOCKER_USER',
                        passwordVariable: 'DOCKER_PASS'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login \
                            -u "$DOCKER_USER" --password-stdin
                        docker push ${DOCKER_IMAGE}:${VERSION}
                        docker logout
                    '''
                }
            }
        }

        stage('Helm Deploy') {
            when {
                expression { params.ACTION == 'DEPLOY' }
            }
            steps {
                sh '''
                    helm upgrade --install ${RELEASE_NAME} ./helm-chart \
                        -n ${ENVIRONMENT} \
                        --create-namespace \
                        -f helm-chart/values-${ENVIRONMENT}.yaml \
                        --set image.tag=${VERSION}
                '''
            }
        }

        stage('Helm Rollback') {
            when {
                expression { params.ACTION == 'ROLLBACK' }
            }
            steps {
                sh '''
                    helm rollback ${RELEASE_NAME} ${ROLLBACK_REVISION} \
                        -n ${ENVIRONMENT}
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh '''
                    kubectl rollout status deployment/${RELEASE_NAME} \
                        -n ${ENVIRONMENT}

                    kubectl get deployments -n ${ENVIRONMENT}
                    kubectl get pods -n ${ENVIRONMENT}
                    helm history ${RELEASE_NAME} -n ${ENVIRONMENT}
                '''
            }
        }
    }

    post {
        success {
            echo 'Helm operation completed successfully!'
        }
        failure {
            echo 'Helm operation failed!'
        }
    }
}
