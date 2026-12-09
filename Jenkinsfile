
pipeline {
    agent any

    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
        DOCKER_REPO = 'dradityacr/calculator-jenkins'
        DOCKER_EXE = 'C:/Users/Student-A/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe'
    }

    stages {

        stage('SCM Synchronization') {
            steps {
                echo 'Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo 'Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo 'Compiling and testing project...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo 'Publishing Unit Test trends...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('Docker Image Build') {
            steps {
                echo 'Building Docker Image...'
                bat '"%DOCKER_EXE%" build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
            }
        }

        stage('Docker Image Tag') {
            steps {
                echo 'Tagging Docker Image...'
                bat '"%DOCKER_EXE%" tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
            }
        }

        stage('Docker Hub Credential Verification') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off
                        echo Checking Jenkins credentials...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | & '%DOCKER_EXE%' login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 (
                            echo Jenkins Docker authentication failed!
                            exit /b 1
                        )

                        echo Jenkins Docker authentication successful!

                        "%DOCKER_EXE%" logout

                        exit /b 0
                    '''
                }
            }
        }

        stage('Push to Docker Hub') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'dockerhub-credentials',
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    bat '''
                        @echo off

                        echo Logging in to Docker Hub...

                        powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | & '%DOCKER_EXE%' login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                        if errorlevel 1 exit /b 1

                        echo Pushing build-number image...

                        "%DOCKER_EXE%" push %DOCKER_REPO%:%BUILD_NUMBER%

                        if errorlevel 1 (
                            echo Build-number image push failed!
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Pushing latest image...

                        "%DOCKER_EXE%" push %DOCKER_REPO%:latest

                        if errorlevel 1 (
                            echo Latest image push failed!
                            "%DOCKER_EXE%" logout
                            exit /b 1
                        )

                        echo Both images pushed successfully!

                        "%DOCKER_EXE%" logout

                        exit /b 0
                    '''
                }
            }
        }
    }

    post {
        success {
            echo 'Build and Docker image publishing completed successfully!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }
}
