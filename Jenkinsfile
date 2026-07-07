// pipeline {
//     agent any

//     stages {

//         stage('Checkout') {
//             steps {
//                 git branch: 'feature-nginx',
//                     url: 'https://github.com/harsh2595/arth_assignment.git'
//             }
//         }

//         stage('Build Docker Image') {
//             steps {
//                 sh 'docker build -t devops-assignment .'
//             }
//         }

//         stage('Deploy Container') {
//             steps {
//                 sh '''
//                     docker rm -f nginx-container || true

//                     docker run -d \
//                     --name nginx-container \
//                     -p 8080:80 \
//                     devops-assignment
//                 '''
//             }
//         }

//         stage('Verify Deployment') {
//             steps {
//                 sh 'docker ps | grep nginx-container'
//             }
//         }
//     }

//     post {
//         success {
//             echo 'Application deployed successfully!'
//         }

//         failure {
//             echo 'Deployment failed!'
//         }

//         always {
//             echo 'Pipeline execution completed.'
//         }
//     }
// }

pipeline {
    agent any

    stages {
        stage('Build Docker Image') {
            steps {
                sh 'docker build -t devops-assignment .'
            }
        }

        stage('Deploy Container') {
            steps {
                sh '''
                    docker rm -f nginx-container || true

                    docker run -d \
                        --name nginx-container \
                        -p 8080:80 \
                        devops-assignment
                '''
            }
        }

        stage('Verify Deployment') {
            steps {
                sh 'docker ps | grep nginx-container'
            }
        }
    }
}