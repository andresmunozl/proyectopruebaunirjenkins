pipeline {
    agent {
        label 'docker'
    }
    stages {
        stage('Source') {
            steps {
                git 'https://github.com/andresmunozl/proyectopruebaunirjenkins.git'
            }
        }
        stage('Build') {
            steps {
                echo 'Building stage!'
                sh 'make build'
            }
        }
        stage('Unit tests') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh 'make test-unit'
                }
                archiveArtifacts artifacts: 'results/*.xml', allowEmptyArchive: true
            }
        }
        stage('API tests') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh 'make test-api'
                }
                junit testResults: 'results/api_result.xml', allowEmptyResults: true
                archiveArtifacts artifacts: 'results/api_result.xml', allowEmptyArchive: true
            }
        }
        stage('E2E tests') {
            steps {
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh 'make test-e2e'
                }
                junit testResults: 'results/cypress_result.xml', allowEmptyResults: true
                archiveArtifacts artifacts: 'results/cypress_result.xml', allowEmptyArchive: true
            }
        }
    }
    post {
        always {
            node {
                junit testResults: 'results/unit_result.xml', allowEmptyResults: true
                cleanWs()
            }
        }
        failure {
            echo 'El pipeline ha terminado en FAILURE: revisa la etapa marcada en rojo.'
        }
    }
}
