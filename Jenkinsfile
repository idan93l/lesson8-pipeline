pipeline {
    agent any

    stages {
        stage('Create empty file') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'touch empty.txt'
                    } else {
                        bat 'type nul > empty.txt'
                    }
                }
            }
        }

        stage('Echo') {
            steps {
                echo 'Hello from Pipeline!'
            }
        }

        stage('List workspace') {
            steps {
                script {
                    if (isUnix()) {
                        sh 'ls -la'
                    } else {
                        bat 'dir'
                    }
                }
            }
        }
    }
}
