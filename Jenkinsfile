pipeline {
  agent any

  environment {
    // Private IP of the EC2 instance (stable across stop/start), reachable from the Maven container
    SONAR_URL = "http://172.31.13.41:9000"
    GIT_REPO  = "Mabrouka-Messaoudi/spring-boot-app"
  }

  stages {
    stage('Checkout') {
      steps {
        sh 'echo passed'
        sh 'ls -ltr'
      }
    }

    stage('Build and Analyze') {
      agent {
        docker {
          image 'maven:3.9.9-eclipse-temurin-21'
          args '-e HOME=/tmp -v /var/lib/jenkins/.m2:/tmp/.m2'
          reuseNode true
        }
      }
      stages {
        stage('Build and Test') {
          steps {
            sh 'mvn clean package'
          }
        }
        stage('Static Code Analysis') {
          steps {
            withCredentials([string(credentialsId: 'sonarqube', variable: 'SONAR_AUTH_TOKEN')]) {
              sh 'mvn sonar:sonar -Dsonar.token=$SONAR_AUTH_TOKEN -Dsonar.host.url=$SONAR_URL'
            }
          }
        }
      }
    }

    stage('Build and Push Docker Image') {
      environment {
        REGISTRY_CREDENTIALS = credentials('docker-cred')
      }
      steps {
        sh '''
          IMAGE="$REGISTRY_CREDENTIALS_USR/spring-boot-app:$BUILD_NUMBER"
          docker build -t "$IMAGE" .
          echo "$REGISTRY_CREDENTIALS_PSW" | docker login -u "$REGISTRY_CREDENTIALS_USR" --password-stdin
          docker push "$IMAGE"
          docker logout
          echo "$IMAGE" > image.txt
        '''
      }
    }

    stage('Update Deployment File') {
      steps {
        withCredentials([string(credentialsId: 'github', variable: 'GITHUB_TOKEN')]) {
          sh '''
            IMAGE=$(cat image.txt)
            git config user.email "jenkins@ci.local"
            git config user.name "Jenkins CI"
            sed -i "s|image: .*|image: ${IMAGE}|" k8s/deployment.yml
            git add k8s/deployment.yml
            git commit -m "Update deployment image to ${IMAGE}"
            git push https://${GITHUB_TOKEN}@github.com/${GIT_REPO}.git HEAD:main
          '''
        }
      }
    }
  }
}
