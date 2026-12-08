pipeline {
    agent any

    tools {
        jdk 'java17'
    }

    stages {
        stage('Build') {
            steps {
                echo 'Build Jar package'
            }
        }

        stage('Test') {
            steps {
                echo 'Running tests'
            }
        }

        stage('Package') {
            steps {
                sh 'java -version'
                sh '/opt/apache-maven-3.9.10/bin/mvn -version'
                sh '/opt/apache-maven-3.9.10/bin/mvn clean package'
            }
        }
        stage('Publish to Nexus') {
            steps {
                sh '/opt/apache-maven-3.9.10/bin/mvn deploy'
            }
        }

        stage('Post-Build') {
            steps {
                echo 'Build successful..'
            }
        }

         stage('Build Docker Image from JAR') {
            steps {
                script {
                    sh '''
                        cp target/simple-java-app-1.0.jar app.jar
                        docker build -t gthanu/dockerproject:33 .
                    '''
                }
            }
        }
        stage('Push Docker Image to Docker Hub') {
            steps {
                withDockerRegistry(credentialsId: 'docker-hub-credentials', url: 'https://index.docker.io/v1/') {
                    sh 'docker push gthanu/dockerproject:33'
                }
            }
        }
        stage('Deploy to EC2') {
            steps {
                sshagent(['ec2-ssh-key']) { // Use the credential ID here
                    ansiblePlaybook(
                        playbook: '/var/lib/jenkins/workspace/deploy-container.yml',
                        inventory: '/var/lib/jenkins/workspace/inventory.ini',
                        
                    )
                }
            }
        }
     
    }
}