pipeline {
    agent any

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
            publishHTML(target: [
                reportName: 'JMeter Smoke Test Report',
                reportDir: 'results/html-report',
                reportFiles: 'index.html',
                keepAll: true,
                alwaysLinkToLastBuild: true,
                allowMissing: true
            ])

            archiveArtifacts(
                artifacts: 'results/**',
                allowEmptyArchive: true
            )
        }
    }
}
