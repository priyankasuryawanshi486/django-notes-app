@Library('shared') _ 

pipeline{
    agent{
        label 'client'
    }
    stages{
        stage('hello devops'){
            steps{
                script{
                    hello()
                }
            }
        }
        stage('clone the code'){
            steps{
                echo 'code is cloning'
                
                git url: 'https://github.com/priyankasuryawanshi486/django-notes-app.git', branch: 'main'
                echo 'code sucesfully cloned'
            }
        }
        stage('build'){
            steps{
                echo 'the code is building'
                sh 'docker build -t notes-app:latest .'
            }
            
        }
        stage('test'){
            steps{
                echo 'this is testing code'
            }
        }
        stage('deploy'){
            steps{
                echo 'this is deploying the code'
                sh 'docker compose down || true'
                sh 'docker compose up -d'
            }
            
        }
        
    }
}
 
