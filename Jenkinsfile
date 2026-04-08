pipeline {
    agent any
    parameters {
        string(name: 'PARAM1', defaultValue: 'default value', description: 'A string parameter')
        booleanParam(name: 'PARAM2', defaultValue: true, description: 'A boolean parameter')
        choice(name: 'PARAM3', choices: ['option1', 'option2', 'option3'], description: 'A choice parameter')  
    }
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