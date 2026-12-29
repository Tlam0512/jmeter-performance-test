```groovy
pipeline {
    agent {
        label 'jmeter-agent'
    }

    options {
        timestamps()
    }

    stages {
        stage('Check JMeter') {
            steps {
                sh 'jmeter --version'
            }
        }

        stage('Run Smoke Test') {
            steps {
                sh '''
                    rm -rf results
                    mkdir -p results

                    jmeter -n \
                      -t test-plan/website-test.jmx \
                      -l results/results.jtl \
                      -e \
                      -o results/html-report
                '''
            }
        }
    }

    post {
        always {
            script {
                if (fileExists('results/html-report/index.html')) {
                    publishHTML(target: [
                        reportName: 'JMeter Smoke Test Report',
                        reportDir: 'results/html-report',
                        reportFiles: 'index.html',
                        keepAll: true,
                        alwaysLinkToLastBuild: true,
                        allowMissing: false
                    ])
                } else {
                    echo 'HTML report was not generated.'
                }
            }

            archiveArtifacts(
                artifacts: 'results/**',
                allowEmptyArchive: true
            )
        }
    }
}
```
