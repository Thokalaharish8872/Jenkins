pipeline{
    agent any

    stages{
        stage('Download Code'){
            steps{
                echo "Downloading Source Code"
            }
        }

        stage('Verify Code'){
            steps{
                echo "Verifying Code"
            }
        }
    }

    post{
        success{
            echo "Success"
        }

        failure{
            echo "Failure"
        }
    }
}