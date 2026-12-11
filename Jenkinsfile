
pipeline {
    agent any

    environment {
        JAVA_HOME = '/opt/java25'
        PATH = "/opt/java25/bin:${env.PATH}"
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
                echo 'Source code checked out from GitHub'
            }
        }

        stage('Verify Java and Maven') {
            steps {
                sh 'java -version'
                sh 'mvn -version'
            }
        }

        stage('Generate Maven Settings') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'nexus-credentials',
                    usernameVariable: 'NEXUS_USER',
                    passwordVariable: 'NEXUS_PASS'
                )]) {
                    sh '''
                        cat > settings.xml <<EOF
<settings>
    <servers>
        <server>
            <id>nexus-releases</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASS}</password>
        </server>
        <server>
            <id>nexus-snapshots</id>
            <username>${NEXUS_USER}</username>
            <password>${NEXUS_PASS}</password>
        </server>
    </servers>
</settings>
EOF
                    '''
                }
                echo 'Maven settings.xml generated successfully'
            }
        }

        stage('Build') {
            steps {
                sh 'mvn -s settings.xml clean package -DskipTests'
            }
        }

        stage('Deploy to Nexus') {
            steps {
                sh 'mvn -s settings.xml deploy -DskipTests'
                echo 'Artifact uploaded to Nexus successfully'
            }
        }

        stage('Archive JAR') {
            steps {
                archiveArtifacts artifacts: 'target/*.jar',
                                 fingerprint: true
            }
        }
    }

    post {
        always {
            sh 'rm -f settings.xml'
        }

        success {
            echo 'BUILD AND NEXUS DEPLOYMENT SUCCESSFUL'
        }

        failure {
            echo 'BUILD OR DEPLOYMENT FAILED'
        }
    }
}
