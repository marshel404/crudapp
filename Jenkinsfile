pipeline {
  agent {
      docker {
          image 'marshel26/my-jenkins-agent:latest'
          args '-v /var/run/docker.sock:/var/run/docker.sock --group-add 137'
          label 'docker-agent'
      }
  }

  environment {
    APP_NAME = 'app'
    CANARY_APP_NAME = 'app-canary'
    DOCKER_HUB_USER = 'marshel26'
    GIT_REPO = 'https://github.com/marshel404/crudapp.git'
    BACKEND_IMAGE_NAME = 'crudback'
    DATABASE_IMAGE_NAME = 'mysql'
    MANAGER_IP = '192.168.0.1'
  }

  stages {
    stage('Build') {
      steps {
        sh '''
          docker build -f php.Dockerfile -t $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:$BUILD_NUMBER .
          docker build -f mysql.Dockerfile -t $DOCKER_HUB_USER/$DATABASE_IMAGE_NAME:$BUILD_NUMBER .
        '''
      }
    }

    stage('Test') {
      steps {
        sh '''
          docker run --rm $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:$BUILD_NUMBER php -l /var/www/html/index.php
        '''
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'docker-hub-credentials', usernameVariable: 'DH_USER', passwordVariable: 'DH_PASS')]) {
          sh '''
            echo "$DH_PASS" | docker login -u "$DH_USER" --password-stdin
            docker tag $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:$BUILD_NUMBER $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:latest
            docker tag $DOCKER_HUB_USER/$DATABASE_IMAGE_NAME:$BUILD_NUMBER $DOCKER_HUB_USER/$DATABASE_IMAGE_NAME:latest
            docker push $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:$BUILD_NUMBER
            docker push $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:latest
            docker push $DOCKER_HUB_USER/$DATABASE_IMAGE_NAME:$BUILD_NUMBER
            docker push $DOCKER_HUB_USER/$DATABASE_IMAGE_NAME:latest
          '''
        }
      }
    }

    stage('Deploy Canary') {
      steps {
        sh '''
          docker stack rm $CANARY_APP_NAME || true
          sleep 10
          docker stack deploy --with-registry-auth -c docker-compose_canary.yaml $CANARY_APP_NAME
        '''
      }
    }

    stage('Canary Test') {
      steps {
        sh '''
          echo "Ожидание запуска canary..."
          i=1
          while [ $i -le 20 ]; do
            if curl -f -s --max-time 10 http://$MANAGER_IP:8081/ -o /tmp/ready.html && ! grep -Eiq "fatal|error|exception|failed|warning|ошибка" /tmp/ready.html; then
              echo "Canary отвечает"
              break
            fi
            i=$((i+1))
            sleep 10
          done

          OK=0
          n=1
          while [ $n -le 10 ]; do
            echo "Тест $n/10..."
            if curl -f -s --max-time 15 http://$MANAGER_IP:8081/ -o /tmp/canary_$n.html && ! grep -Eiq "fatal|error|exception|failed|warning|ошибка" /tmp/canary_$n.html; then
              OK=$((OK+1))
              echo "Тест $n пройден"
            else
              echo "Тест $n провален"
            fi
            n=$((n+1))
            sleep 3
          done
          echo "Результаты: $OK из 10 успешных"
          [ $OK -ge 8 ]
        '''
      }
    }

    stage('Gradual Traffic Shift') {
      steps {
        sh '''
          if ! docker service inspect ${APP_NAME}_web-server > /dev/null 2>&1; then
            echo "Основной стек не найден, первое развёртывание"
            docker stack deploy --with-registry-auth -c docker-compose.yaml $APP_NAME
          else
            echo "=== Постепенное переключение: rolling update по одной реплике ==="
            docker service update --with-registry-auth \
              --image $DOCKER_HUB_USER/$BACKEND_IMAGE_NAME:$BUILD_NUMBER \
              --update-parallelism 1 --update-delay 15s \
              ${APP_NAME}_web-server
          fi
        '''
      }
    }

    stage('Final Check') {
      steps {
        sh '''
          sleep 10
          curl -f -s --max-time 15 http://$MANAGER_IP:8080/ > /dev/null
          echo "Основное приложение на порту 8080 работает"
        '''
      }
    }
  }

  post {
    always {
      sh 'docker stack rm $CANARY_APP_NAME || true'
    }
    success {
      echo 'Пайплайн завершён успешно, новая версия на порту 8080'
    }
    failure {
      echo 'Ошибка: основное окружение (порт 8080) не изменялось, canary удалён'
    }
  }
}
