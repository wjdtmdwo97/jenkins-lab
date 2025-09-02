pipeline {
  agent any
  options { timestamps() }

  environment {
    APP_NAME = "myapp"
    APP_PORT = "8081"
  }

  triggers { pollSCM('* * * * *') } // Webhook 없으면 1분마다

  stages {
    stage('Checkout') {
      steps { checkout scm }
    }
    stage('Build Docker Image') {
      steps {
        sh '''
          GIT_SHA=$(git rev-parse --short HEAD)
          IMAGE=$APP_NAME:$GIT_SHA
          echo "[INFO] Building $IMAGE"
          docker build -t $IMAGE .
          echo $IMAGE > .image_tag
        '''
      }
    }
    stage('Run Container') {
      steps {
        sh '''
          IMAGE=$(cat .image_tag)
          docker rm -f $APP_NAME || true
          docker run -d --name $APP_NAME --restart unless-stopped \
            -p $APP_PORT:8080 $IMAGE
          docker ps --format "table {{.Names}}\t{{.Image}}\t{{.Ports}}"
        '''
      }
    }
  }

  post {
    success { echo '✅ Build & Deploy Success' }
    failure { echo '❌ Build Failed' }
  }
}
