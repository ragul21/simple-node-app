pipeline {
    agent any
    
    environment {
        // 🚨 REPLACE THESE 3 VARIABLES 🚨
        AWS_REGION = 'ap-south-2' // I noticed this region in your previous logs, change if needed!
        AWS_ACCOUNT_ID = '188620291760' // Put your 12-digit AWS Account ID here
        GITOPS_REPO = 'git@github.com:ragul21/node-app-gitops.git repo' // The SSH URL of your second repo
        
        // Do not change these
        ECR_REPO_NAME = 'simple-node-app'
        ECR_REGISTRY = "${AWS_ACCOUNT_ID}.dkr.ecr.${AWS_REGION}.amazonaws.com"
        IMAGE_TAG = "v${env.BUILD_NUMBER}" // Automatically uses the Jenkins run number (v1, v2, etc.)
    }

    stages {
        stage('Build Docker Image') {
            steps {
                script {
                    echo "Packaging the code into a Docker container..."
                    sh "docker build -t ${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG} ."
                }
            }
        }
        stage('Push to AWS ECR Warehouse') {
            steps {
                script {
                    echo "Authenticating with AWS and pushing image..."
                    sh "aws ecr get-login-password --region ${AWS_REGION} | docker login --username AWS --password-stdin ${ECR_REGISTRY}"
                    sh "docker push ${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}"
                }
            }
        }
        stage('Update GitOps Manifest') {
            steps {
                // This securely uses the SSH key we added to Jenkins earlier
                withCredentials([sshUserPrivateKey(credentialsId: 'github-ssh', keyFileVariable: 'SSH_KEY')]) {
                    sh '''
                        # Configure Git identity for Jenkins
                        git config --global user.email "jenkins@ci-server.com"
                        git config --global user.name "Jenkins CI"
                        
                        # Tell Git to use our Private Key and ignore security prompts
                        export GIT_SSH_COMMAND="ssh -i $SSH_KEY -o StrictHostKeyChecking=no"
                        
                        # Clean up any leftover folders from previous runs
                        rm -rf node-app-gitops
                        
                        # Clone your Manifest repository
                        git clone ${GITOPS_REPO}
                        cd node-app-gitops
                        
                        # Find the word 'image:' and replace that whole line with the new Docker image URL
                        sed -i "s|image: .*|image: ${ECR_REGISTRY}/${ECR_REPO_NAME}:${IMAGE_TAG}|g" deployment.yaml
                        
                        # Push the modified file back to GitHub
                        git add deployment.yaml
                        git commit -m "Jenkins automatically updated image to ${IMAGE_TAG}"
                        git push origin main
                    '''
                }
            }
        }
    }
}
