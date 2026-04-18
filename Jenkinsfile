pipeline {
    agent any
    tools {
        maven "MVN3"
        jdk "JDK17"
    }

    stages{
        stage("Build") {
            steps{
               sh 'mvn -DskipTests install' 
            }
        }
    }
}