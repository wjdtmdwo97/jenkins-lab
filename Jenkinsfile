pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                echo "GitHub에서 코드 가져오기"
                checkout scm
            }
        }

        stage('Build Docker Image') {
            steps {
                echo "도커 이미지 빌드"
                sh 'docker build -t myapp:latest .'
            }
        }

        stage('Run Container') {
            steps {
                echo "도커 컨테이너 실행"
                sh '''
                    docker rm -f myapp || true
                    docker run -d --name myapp -p 8081:8080 myapp:latest
                '''
            }
        }
    }
}

