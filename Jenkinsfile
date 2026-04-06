pipeline {
    agent (label 'ubuntu'}
    stages {
        stage('stage1') {
            steps {
                sh 'sleep 5'
                echo 'stage1'
                // Add your build steps here
            }
        }
        stage('stage2') {
            steps {
                sh '''
                   #!/bin/bash
                   pwd
                   ls -lrt
                   sleep 5
                 '''
                echo 'stage2'
                // Add your test steps here
            }
        }
    }
}
