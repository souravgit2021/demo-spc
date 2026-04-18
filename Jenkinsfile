pipeline {
    agent any
    tools {
        maven 'MAVEN3.9'
        jdk 'JAVA17'
    }

    stages{
        stage("Build") {
            steps{
               sh 'mvn -DskipTests install' 
            }
        }
    }
}