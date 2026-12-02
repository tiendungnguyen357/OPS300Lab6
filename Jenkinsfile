pipeline {
    agent { label 'kubectl' }

    triggers {
        pollSCM('H/10 * * * *')
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 10, unit: 'MINUTES')
    }

    stages {
        stage('Update repository') {
            steps {
                sh 'git pull --ff-only origin main'
            }
        }

        stage('Apply manifests') {
            steps {
                sh '''
                    set -eu
                    /snap/bin/microk8s kubectl apply \
                      -f k8s/ --request-timeout=30s
                '''
            }
        }

        stage('Check deployment') {
            steps {
                sh '''
                    set -eu
                    /snap/bin/microk8s kubectl rollout status \
                      deployment/lab6-web --timeout=180s
                    /snap/bin/microk8s kubectl get pods \
                      -l app=lab6-web -o wide --request-timeout=30s
                    /snap/bin/microk8s kubectl get service \
                      lab6-web --request-timeout=30s
                '''
            }
        }
    }
}
