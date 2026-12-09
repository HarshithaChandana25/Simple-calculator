pipeline {
    agent any
    
    
    // Use tools Name configured in Jenkins
    tools {
        jdk 'JDK 25'
        maven 'Maven-3.10'
    }

    environment {
    DOCKER_REPO = 'dradityacr/calculator-jenkins'
}


    stages {
        stage('SCM Synchronization') {
            steps {
                echo '📥 Pulling latest code changes from Git repository...'
                checkout scm
            }
        }

        stage('Static Verification') {
            steps {
                echo '🔍 Checking Maven project layout rules...'
                bat 'mvn validate'
            }
        }

        stage('Compilation & Automated Testing') {
            steps {
                echo '⚙️ Compiling class layers and verifying test logic stability...'
                bat 'mvn clean package'
            }
            post {
                always {
                    echo '📊 Publishing Unit Test trends to Jenkins Dashboard...'
                    junit '**/target/surefire-reports/*.xml'
                }
            }
        }
  

   

stage('Docker Image Build') {
    steps {
        echo 'Building Docker Image...'
        bat '"C:/Users/Student-A/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" build -t %DOCKER_REPO%:%BUILD_NUMBER% .'
    }
}

 

stage('Docker Image Tag') {
    steps {
        echo 'Tagging Docker Image...'
        bat '"C:/Users/Student-A/AppData/Local/Programs/DockerDesktop/resources/bin/docker.exe" tag %DOCKER_REPO%:%BUILD_NUMBER% %DOCKER_REPO%:latest'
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

                echo Docker Username: %DOCKER_USERNAME%

                echo Testing Docker Hub authentication using PowerShell...

                powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                if errorlevel 1 (
                    echo Jenkins Docker authentication failed!
                    exit /b 1
                )

                echo Jenkins Docker authentication successful!

                docker logout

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

                powershell.exe -NoLogo -NoProfile -NonInteractive -ExecutionPolicy Bypass -Command "$env:DOCKER_PASSWORD | docker login --username $env:DOCKER_USERNAME --password-stdin; exit $LASTEXITCODE"

                if errorlevel 1 exit /b 1

                echo.
                echo Pushing build-number image...

                docker push %DOCKER_REPO%:%BUILD_NUMBER%

                if errorlevel 1 (
                    echo Build-number image push failed!
                    docker logout
                    exit /b 1
                )

                echo.
                echo Pushing latest image...

                docker push %DOCKER_REPO%:latest

                if errorlevel 1 (
                    echo Latest image push failed!
                    docker logout
                    exit /b 1
                )

                echo.
                echo Both images pushed successfully!

                docker logout

                exit /b 0
            '''
        }
    }
}

    }

    post {
        success {
            echo 'Build and SonarQube analysis completed!'
        }
        failure {
            echo 'Pipeline failed. Check Console Output.'
        }
    }

}
