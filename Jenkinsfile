pipeline {
    agent any

    triggers {
        // Това е еквивалент на "on: push: branches: [ develop ]"
    }

    environment {
        DOTNET_VERSION = '6.0.x'
    }

    stages {
        stage('Setup .NET') {
            steps {
                bat 'wget https://dot.net/v1/dotnet-install.sh'
                bat 'chmod +x dotnet-install.sh'
                bat './dotnet-install.sh --version 6.0.100'
                // Добави .NET в PATH, ако е нужно
                bat 'export PATH=$HOME/.dotnet:$PATH'
            }
        }

        stage('Restore dependencies') {
            steps {
                bat '$HOME/.dotnet/dotnet restore'
            }
        }

        stage('Build The Application') {
            steps {
                bat '$HOME/.dotnet/dotnet build --no-restore'
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat 'dot net test --verbosity normal'
            }
        }
    }
}
