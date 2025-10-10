pipeline {
    agent any

    stages {
        stage('Checkout from GitHub') {
            steps {
                echo 'Fetching HTML project from GitHub...'
                git branch: 'master',
                    url: 'https://github.com/mhr29391-2/ProjectJenkins.git'
            }
        }

        stage('Validate HTML') {
            steps {
                echo 'Checking HTML files...'
                bat 'dir *.html'
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying HTML file for lab experiment...'
                // For demo, copy files to a temp folder
                bat 'if not exist C:\\temp\\jntuh-lab-deploy mkdir C:\\temp\\jntuh-lab-deploy'
                bat 'copy *.html C:\\temp\\jntuh-lab-deploy\\'
            }
        }

        stage('Publish Report') {
            steps {
                echo 'Publishing HTML file for viewing inside Jenkins...'
                publishHTML([
                    allowMissing: false,
                    alwaysLinkToLastBuild: true,
                    keepAll: true,
                    reportDir: '.',          // current workspace
                    reportFiles: 'Registration form.html', // change if your file has a different name
                    reportName: 'Lab HTML Report'
                    ])
            }
        }
    }
}
