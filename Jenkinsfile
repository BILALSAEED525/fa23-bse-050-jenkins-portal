pipeline {
    // Run every stage on the agent, never on the controller
    agent { label 'fa23-bse-050-linux' }

    options {
        // We check out the code ourselves in the "Checkout" stage
        skipDefaultCheckout(true)
    }

    // Check GitHub for new commits every 2 minutes (SCM polling)
    triggers {
        pollSCM('H/2 * * * *')
    }

    environment {
        REPORT_URL = 'http://host.docker.internal:5001/report'
    }

    stages {
        stage('Checkout') {
            steps {
                script {
                    def scmVars = checkout scm
                    env.GIT_COMMIT = scmVars.GIT_COMMIT
                    env.GIT_BRANCH = scmVars.GIT_BRANCH
                    env.GIT_URL = scmVars.GIT_URL
                }
                echo "Checked out commit ${env.GIT_COMMIT}"
            }
        }

        stage('Environment Check') {
            steps {
                echo "Job name:     ${env.JOB_NAME}"
                echo "Build number: ${env.BUILD_NUMBER}"
                echo "Agent name:   ${env.NODE_NAME}"
                sh 'node --version && npm --version'
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                // A failing test marks the build FAILED, but the next stages still run
                catchError(buildResult: 'FAILURE', stageResult: 'FAILURE') {
                    sh 'npm test -- --ci --json --outputFile=jest-results.json'
                }
            }
        }

        stage('Generate Report') {
            steps {
                sh 'node make-report.js'
            }
        }

        stage('Archive Artifacts') {
            steps {
                archiveArtifacts artifacts: 'test-report.json, jest-results.json', allowEmptyArchive: true, fingerprint: true
            }
        }

        stage('Send Report') {
            steps {
                // If the receiver is offline, only this stage turns red; the build result still comes from the tests
                catchError(buildResult: 'SUCCESS', stageResult: 'FAILURE') {
                    sh 'curl --fail-with-body -sS -X POST "$REPORT_URL" -H "Content-Type: application/json" --data-binary @test-report.json'
                }
            }
        }
    }

    post {
        success {
            echo 'All tests passed.'
        }
        failure {
            echo 'Build FAILED: see the Test stage and the archived test-report.json.'
        }
    }
}