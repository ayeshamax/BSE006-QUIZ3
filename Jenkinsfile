pipeline {
    agent any
    stages {
        stage("Build") { steps { sh "javac Hello.java" } }
        stage("Run")   { steps { sh "java Hello" } }
        stage("Archive"){ steps { archiveArtifacts artifacts: "Hello.class", allowEmptyArchive: true } }
    }
    post {
        success { echo "Java pipeline succeeded" }
        failure { echo "Java pipeline failed" }
    }
}
