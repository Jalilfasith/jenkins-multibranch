pipeline {
    agent any

    stages {

        stage('Build') {
            steps {
                echo "Building ${env.BRANCH_NAME} branch"
            }
        }

        stage('Test') {
            steps {
                sh 'test -f README.md'
                echo "Testing ${env.BRANCH_NAME} branch"
            }
        }

        stage('Deploy') {
            when {
                branch 'main'
            }

            steps {
                echo "Deployment simulation successful"
            }
        }
    }
}
