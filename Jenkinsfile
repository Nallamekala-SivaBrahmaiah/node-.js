pipeline {
  agent any

  triggers {
    githubPush()
    pollSCM('H/2 * * * *')
  }

  environment {
    AWS_REGION       = 'ap-south-1'
    ECR_REGISTRY     = '656794595479.dkr.ecr.ap-south-1.amazonaws.com'
    K8S_NAMESPACE    = 'gisfy-app'
    KUBECONFIG       = '/var/lib/jenkins/.kube/config'
    APP_DIR          = '.'
    IMAGE_TAG        = "${BUILD_NUMBER}"
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Login to ECR') {
      steps {
        sh '''
          aws ecr get-login-password --region ${AWS_REGION} | \
            docker login --username AWS --password-stdin ${ECR_REGISTRY}
        '''
      }
    }

    stage('Build Docker Images') {
      steps {
        sh '''
          docker build -t ${ECR_REGISTRY}/gisfy-backend:${IMAGE_TAG} -t ${ECR_REGISTRY}/gisfy-backend:latest ${APP_DIR}/backend
          docker build -t ${ECR_REGISTRY}/gisfy-frontend:${IMAGE_TAG} -t ${ECR_REGISTRY}/gisfy-frontend:latest ${APP_DIR}/frontend
        '''
      }
    }

    stage('Push Images to ECR') {
      steps {
        sh '''
          docker push ${ECR_REGISTRY}/gisfy-backend:${IMAGE_TAG}
          docker push ${ECR_REGISTRY}/gisfy-backend:latest
          docker push ${ECR_REGISTRY}/gisfy-frontend:${IMAGE_TAG}
          docker push ${ECR_REGISTRY}/gisfy-frontend:latest
        '''
      }
    }

    stage('Deploy to Kubernetes (Rolling Update)') {
      steps {
        sh '''
          kubectl apply -f ${APP_DIR}/k8s/namespace.yaml
          kubectl apply -f ${APP_DIR}/k8s/postgres-secret.yaml
          kubectl apply -f ${APP_DIR}/k8s/postgres-pvc.yaml
          kubectl apply -f ${APP_DIR}/k8s/postgres.yaml
          envsubst < ${APP_DIR}/k8s/backend.yaml | kubectl apply -f -
          envsubst < ${APP_DIR}/k8s/frontend.yaml | kubectl apply -f -
          kubectl apply -f ${APP_DIR}/k8s/ingress.yaml

          kubectl set image deployment/backend backend=${ECR_REGISTRY}/gisfy-backend:${IMAGE_TAG} -n ${K8S_NAMESPACE}
          kubectl set image deployment/frontend frontend=${ECR_REGISTRY}/gisfy-frontend:${IMAGE_TAG} -n ${K8S_NAMESPACE}
        '''
      }
    }

    stage('Verify Rollout & Health Checks') {
      steps {
        sh '''
          kubectl rollout status deployment/postgres -n ${K8S_NAMESPACE} --timeout=120s
          kubectl rollout status deployment/backend -n ${K8S_NAMESPACE} --timeout=120s
          kubectl rollout status deployment/frontend -n ${K8S_NAMESPACE} --timeout=120s
          kubectl get pods,svc,pvc,ingress -n ${K8S_NAMESPACE}
        '''
      }
    }
  }

  post {
    success {
      echo "Deployed build #${BUILD_NUMBER} to Kubernetes (${K8S_NAMESPACE}) successfully!"
    }
    failure {
      echo "Deployment failed on build #${BUILD_NUMBER}. Check stage logs above."
    }
  }
}
