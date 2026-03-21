pipeline{agent any; environment{IMAGE='demo-api'}
 stages{
  stage('Test'){steps{sh 'pip install -r app/requirements.txt && python -m pytest tests -q'}}
  stage('Build'){steps{sh 'docker build -t $IMAGE:${BUILD_NUMBER} .'}}
  stage('Deploy'){steps{sh 'docker run -d --rm -p 8080:8080 $IMAGE:${BUILD_NUMBER}'}}
 }
 post{always{cleanWs()}}}
