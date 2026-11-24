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

        stage('Deploy to EC2') {
            steps {
                sshagent(['ec2-ssh-key']) { // Use the credential ID here
                    ansiblePlaybook(
                        playbook: '/var/lib/jenkins/workspace/deploy-jar.yml',
                        inventory: '/var/lib/jenkins/workspace/inventory.ini',
                        extras: '-e "ansible_ssh_private_key_file=/var/lib/jenkins/workspace/deploy.pem"'
                    )
                }
            }
        }
     
    }
}