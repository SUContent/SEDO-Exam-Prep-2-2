pipeline {
    agent any

        stage('Restore dependencies') {
            steps {
                bat 'dot net restore '
            }
        }

        stage('Build The Application') {
            steps {
                bat  'dotnet build --no-restore'
            }
        }

        stage('Run Unit Tests') {
            steps {
                bat 'dot net test --verbosity normal'
            }
        }
    }
}
