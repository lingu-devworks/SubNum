pipeline {
    agent any

    stages {

        stage('Compile') {
            steps {
                echo 'Compiling Java Program...'
                bat 'javac SubNum.java'
            }
        }

        stage('Run') {
            steps {
                echo 'Running Java Program...'
                bat 'java SubNum'
            }
        }
    }

    post {
        success {
            echo 'Build Successful!'
        }

        failure {
            echo 'Build Failed!'
        }
    }
}