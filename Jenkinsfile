pipeline {
    agent {
        docker {
            image 'projectdiscovery/nuclei:v3.3.7'  
            args '--entrypoint= -e HOME=/tmp'
        }
    }

    parameters {
        string(name: 'TARGET', defaultValue: 'https://scanme.sh', description: 'URL to scan (only authorized targets)')
    }

    options {
        timeout(time: 30, unit: 'MINUTES')
        timestamps()
    }

    environment {
        REPORT = 'nuclei-report.jsonl'
    }

    stages {
        stage('Nuclei Scan') {
            steps {
                sh 'nuclei -version'
                sh 'nuclei -update-templates'

                script {
                    // nuclei возвращает 0 даже при находках, поэтому проверяем сам отчет
                    // TARGET передается как переменная окружения и берется в кавычки в shell,
                    // поэтому Groovy не подставляет его в команду и shell не выполняет содержимое.
                    sh '''
                        nuclei -u "$TARGET" \
                          -severity low,medium,high,critical \
                          -rate-limit 50 \
                          -nc \
                          -jsonl -o "$REPORT"
                    '''

                    // Код 0 = отчет непустой (есть находки)
                    int hasFindings = sh(returnStatus: true, script: '[ -s "$REPORT" ]')
                    if (hasFindings == 0) {
                        unstable('Nuclei found issues, see nuclei-report.jsonl')
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'nuclei-report.jsonl', allowEmptyArchive: true, fingerprint: true
        }
    }
}
