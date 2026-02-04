pipeline {
    agent any

    stages {
        stage('Check environment') {
            steps {
                sh 'ansible --version'
                sh 'docker --version'
            }
        }

        stage('Install Ansible Docker collection') {
            steps {
                sh 'ansible-galaxy collection install community.docker'
            }
        }

        stage('Run Ansible Playbook') {
            steps {
                sh 'ansible-playbook 5_images_playbook.yml'
            }
        }
    }
}
