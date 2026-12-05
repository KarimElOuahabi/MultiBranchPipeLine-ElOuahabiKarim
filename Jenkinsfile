pipeline {
    agent any
    tools { maven 'Maven3' }
    options { skipDefaultCheckout(true) }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Compile') { steps { sh 'mvn -B clean compile' } }
        stage('Test') { steps { sh 'mvn -B test' } }
        stage('Package') { steps { sh 'mvn -B -DskipTests package' } }
        stage('Main branch validation') {
            when { branch 'main' }
            steps { echo 'Validation de la branche principale' }
        }
    }
    post {
        always { junit testResults: 'target/surefire-reports/*.xml', allowEmptyResults: true }
        success { archiveArtifacts artifacts: 'target/*.jar', fingerprint: true }
    }
}
