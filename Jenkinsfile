pipeline {
    agent any

    parameters {
        choice(name: 'NETWORK_MODE', choices: ['auto', 'direct'], description: 'auto: direct для каждой проверки, затем proxy fallback; direct: только прямое подключение.')
    }

    triggers {
        cron('TZ=Europe/Moscow\n0 6,12,17,20 * * *')
    }

    options {
        disableConcurrentBuilds()
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        PYTHONUNBUFFERED = '1'
        REPORT_FILE = 'mts_gpon_report.json'
        CHECKER_CACHE_DIR = '/var/lib/jenkins/shared/Checker_mts_gpon'
        VENV_DIR = '/var/lib/jenkins/shared/Checker_mts_gpon/venv'
        PIP_CACHE_DIR = '/var/lib/jenkins/.cache/pip'
        PLAYWRIGHT_BROWSERS_PATH = '/var/lib/jenkins/.cache/ms-playwright'
    }

    stages {
        stage('Tests') {
            steps {
                script {
                    if (isUnix()) {
                        sh '''
                            set -e
                            rm -f "$REPORT_FILE"
                            mkdir -p "$CHECKER_CACHE_DIR" "$PIP_CACHE_DIR" "$PLAYWRIGHT_BROWSERS_PATH"
                            if [ ! -x "$VENV_DIR/bin/python" ]; then python3 -m venv "$VENV_DIR"; fi
                            "$VENV_DIR/bin/python" -m pip install -r requirements.txt
                            "$VENV_DIR/bin/python" -m playwright install chromium
                        '''
                    } else {
                        bat '''
                            if exist "%REPORT_FILE%" del /q "%REPORT_FILE%"
                            if not exist "%VENV_DIR%\\Scripts\\python.exe" py -m venv "%VENV_DIR%"
                            "%VENV_DIR%\\Scripts\\python.exe" -m pip install -r requirements.txt
                            "%VENV_DIR%\\Scripts\\python.exe" -m playwright install chromium
                        '''
                    }
                }
                script {
                    int testRc
                    if (isUnix()) {
                        testRc = sh(returnStatus: true, script: '"$VENV_DIR/bin/python" -m pytest -q tests')
                    } else {
                        testRc = bat(returnStatus: true, script: '"%VENV_DIR%\\Scripts\\python.exe" -m pytest -q tests')
                    }
                    if (testRc != 0) {
                        currentBuild.result = 'UNSTABLE'
                        echo "Unit tests failed with exit code ${testRc}; checker will still run."
                    }
                }
            }
        }

        stage('Checker') {
            steps {
                script {
                    def runChecker = {
                        int rc
                        if (isUnix()) {
                            rc = sh(returnStatus: true, script: '"$VENV_DIR/bin/python" checker.py')
                        } else {
                            rc = bat(returnStatus: true, script: '"%VENV_DIR%\\Scripts\\python.exe" checker.py')
                        }
                        if (rc == 2) {
                            currentBuild.result = 'UNSTABLE'
                            echo 'Checker completed with skipped URLs; marking build UNSTABLE.'
                        } else if (rc != 0) {
                            error("Checker failed with exit code ${rc}")
                        }
                    }
                    if (params.NETWORK_MODE == 'auto') {
                        withCredentials([
                            string(credentialsId: 'mts_gpon_proxy_1_url', variable: 'PROXY_1_URL'),
                            string(credentialsId: 'mts_gpon_proxy_2_url', variable: 'PROXY_2_URL')
                        ]) {
                            runChecker()
                        }
                    } else {
                        echo 'NETWORK_MODE=direct: proxy credentials не используются.'
                        runChecker()
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: 'mts_gpon_report.json', allowEmptyArchive: true
            script {
                withCredentials([
                    string(credentialsId: 'telegram_proxy_url', variable: 'TELEGRAM_PROXY_URL'),
                    string(credentialsId: 'telegram_proxy_auth_secret', variable: 'TELEGRAM_PROXY_AUTH_SECRET'),
                    string(credentialsId: 'telegram_proxy_global_test', variable: 'TELEGRAM_PROXY_CREDS')
                ]) {
                    if (isUnix()) {
                        sh 'if [ -x "$VENV_DIR/bin/python" ] && [ -f "$REPORT_FILE" ]; then "$VENV_DIR/bin/python" notify.py || true; else echo "Telegram notification skipped: checker runtime/report unavailable."; fi'
                    } else {
                        bat 'if exist "%VENV_DIR%\\Scripts\\python.exe" if exist "%REPORT_FILE%" "%VENV_DIR%\\Scripts\\python.exe" notify.py'
                    }
                }
            }
        }
    }
}
