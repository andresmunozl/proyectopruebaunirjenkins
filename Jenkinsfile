pipeline {
    agent {
        label 'docker'
    }
    stages {
        stage('Source') {
            steps {
                git url: 'https://github.com/andresmunozl/proyectopruebaunirjenkins.git', branch: 'main'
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
            node('docker') {
                junit testResults: 'results/unit_result.xml', allowEmptyResults: true
                cleanWs()
            }
        }
        failure {
            
            echo "ASUNTO DEL CORREO: El trabajo ha terminado con fallo - ejecución #${env.BUILD_NUMBER}"
            echo "CUERPO DEL CORREO: El trabajo ${env.JOB_NAME}, ejecución número ${env.BUILD_NUMBER}, ha terminado con FALLO."
        }
    }
}