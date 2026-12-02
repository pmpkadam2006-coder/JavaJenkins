pipeline{
    agent any
    stages{
        stage('Checkout'){
            steps{
                checkout scm
            }

        }
        stage('Build'){
            steps{
                echo 'Compiling Java apllication'
                bat 'javac App.java Apptest.java'
            }
        }
        stage('Test'){
            steps{
                 echo 'Executing Automated tests'
                 bat 'java -cp . AppTest'
            }
        }
        stage('Run Application'){
            steps{
                echo 'Running java Application'
                bat 'java -cp . App'
            }
        }
    }
    post{
        success{
            echo 'CI Pipeline completed successfully'
        }
        failure{
            echo 'CI Pipeline failed'
        }
    }
}
