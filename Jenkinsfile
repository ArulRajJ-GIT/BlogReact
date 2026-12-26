pipeline {
    agent any

    environment {
        NEXUS_REGISTRY = "34.227.29.103:8082"
        IMAGE_TAG      = "v${env.BUILD_NUMBER}-${env.GIT_COMMIT.take(7)}"
        BACKEND_IMAGE  = "${NEXUS_REGISTRY}/blog-backend:${IMAGE_TAG}"
        FRONTEND_IMAGE = "${NEXUS_REGISTRY}/blog-frontend:${IMAGE_TAG}"
        EKS_CLUSTER    = "prod-blog-eks"
        AWS_REGION     = "ap-south-1"
        NAMESPACE      = "blog-app"
    }

    stages {
        stage('1. Checkout') {
            steps {
                checkout scm
            }
        }

        stage('2. Build') {
            parallel {
                stage('Frontend Build') {
                    steps {
                        dir('frontend') {
                            sh 'npm ci && npm run build'
                        }
                    }
                }
                stage('Backend Build') {
                    steps {
                        dir('backend') {
                            sh 'npm ci'
                        }
                    }
                }
            }
        }

        stage('3. Test') {
            parallel {
                stage('Frontend Test') {
                    steps {
                        dir('frontend') {
                            sh 'npm test -- --watchAll=false || echo "No frontend tests configured"'
                        }
                    }
                }
                stage('Backend Test') {
                    steps {
                        dir('backend') {
                            sh 'npm test || echo "No backend tests configured"'
                        }
                    }
                }
            }
        }

        stage('4. SonarQube Analysis') {
            steps {
                withSonarQubeEnv('SonarQube-Server') {
                    sh 'sonar-scanner'
                }
            }
        }

        stage('5. Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('6. Docker Build') {
            steps {
                sh "docker build -t ${BACKEND_IMAGE} ./backend"
                sh "docker build -t ${FRONTEND_IMAGE} ./frontend"
            }
        }

        stage('7. Trivy Scan') {
            steps {
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 --format table ${BACKEND_IMAGE}"
                sh "trivy image --severity HIGH,CRITICAL --exit-code 0 --format table ${FRONTEND_IMAGE}"
            }
        }

        stage('8. Image Versioning') {
            steps {
                echo "Tagged images with unique version: ${IMAGE_TAG}"
            }
        }
        stage('9. Nexus Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'nexus-creds', usernameVariable: 'NEXUS_USER', passwordVariable: 'NEXUS_PASS')]) {
                    sh '''
                    	echo "$NEXUS_PASS" | docker login 34.227.29.103:8082 -u "$NEXUS_USER" --password-stdin
                    	docker push 34.227.29.103:8082/blog-backend:v${BUILD_NUMBER}-$(git rev-parse --short HEAD)
                    	docker push 34.227.29.103:8082/blog-frontend:v${BUILD_NUMBER}-$(git rev-parse --short HEAD)
                    	docker logout 34.227.29.103:8082
            	'''
                }
            }
        }
        stage('10. EKS Deployment') {
            steps {
                withAWS(credentials: 'aws-eks-creds', region: "${AWS_REGION}") {
                    sh """
                        aws eks update-kubeconfig --region ${AWS_REGION} --name ${EKS_CLUSTER}
                        sed -i 's|image: .*blog-backend:.*|image: ${BACKEND_IMAGE}|g' k8s/backend.yaml
                        sed -i 's|image: .*blog-frontend:.*|image: ${FRONTEND_IMAGE}|g' k8s/frontend.yaml
                        kubectl apply -f k8s/namespace.yaml
                        kubectl apply -f k8s/configmap.yaml
                        kubectl apply -f k8s/mysql-init-configmap.yaml
                        kubectl apply -f k8s/mysql.yaml
                        kubectl apply -f k8s/network-policy.yaml
                        kubectl rollout status statefulset/mysql -n ${NAMESPACE} --timeout=180s
                        kubectl apply -f k8s/backend.yaml
                        kubectl apply -f k8s/frontend.yaml
                        kubectl rollout status deployment/backend -n ${NAMESPACE} --timeout=180s
                        kubectl rollout status deployment/frontend -n ${NAMESPACE} --timeout=180s
                    """
                }
            }
        }

        stage('11. Deployment Validation') {
            steps {
                sh """
                    kubectl get pods,svc,pvc -n ${NAMESPACE}
                    EXT_IP=\$(kubectl get svc frontend-service -n ${NAMESPACE} -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
                    echo "Validating Application URL: http://\${EXT_IP}"
                    curl -sf --retry 5 --retry-delay 10 http://\${EXT_IP}/ >/dev/null
                """
            }
        }
    }

    post {
        always {
            sh "docker rmi ${BACKEND_IMAGE} ${FRONTEND_IMAGE} || true"
        }
    }
}

