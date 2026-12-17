pipeline{
    agent any

    stages{
        stage('Download Code'){
            steps{
                echo "Downloading Source Code"
//
//                 git branch : 'main',
//                     url: https://github.com/Thokalaharish8872/Jenkins
            }
        }

        stage('Compile Code'){
            steps{
                echo "Compiling Code"

                dir('src'){
                    sh 'javac Main.java'
                    sh 'java Main'
                }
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