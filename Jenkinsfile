pipeline {
    agent any

    options {
        timestamps()
        disableConcurrentBuilds()
    }

    triggers {
        pollSCM('H/5 * * * *')
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Website Files') {
            steps {
                sh '''
                    set -eu
                    test -s index.html
                    test -s style.css
                    test -s script.js
                    grep -qi '<html' index.html
                    grep -q 'style.css' index.html
                    grep -q 'script.js' index.html
                    echo "HTML, CSS and JavaScript files are present."
                '''
            }
        }

        stage('JavaScript Syntax Check') {
            steps {
                sh '''
                    if command -v node >/dev/null 2>&1; then
                        node --check script.js
                    else
                        echo "Node.js is not installed on this Jenkins agent; skipping syntax check."
                    fi
                '''
            }
        }

        stage('Package Website') {
            steps {
                archiveArtifacts artifacts: 'index.html,style.css,script.js', fingerprint: true
            }
        }
    }

    post {
        success {
            echo 'CI checks passed. GitHub Actions + GitHub Pages handles the live deployment on pushes to main.'
        }
        failure {
            echo 'Pipeline failed. Review the stage logs and fix the reported issue.'
        }
    }
}
