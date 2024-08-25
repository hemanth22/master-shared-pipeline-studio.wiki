Welcome to the master-shared-pipeline-studio wiki!

Creating Jenkins Pipeline to verify if shared pipeline is working or not

```Jenkins.groovy
@Library('master-shared-pipeline-studio') _

pipeline {
    agent any

    stages {
        stage('Test Library') {
            steps {
                script {
                    echo "Library loaded successfully."
                }
            }
        }
    }
}
```