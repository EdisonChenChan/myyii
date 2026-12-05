pipeline {
    agent any

    environment {
        BASE      = '/Users/edison/Sites/myyii/'
        RELEASES  = "${BASE}/releases"
        SHARED    = "${BASE}/shared"
        CURRENT   = "${BASE}/current"
        KEEP      = '5'   // 保留最近 5 个版本，其余清掉
	PATH     = "/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin"
        PHP      = '/opt/homebrew/bin/php'
        COMPOSER_BIN = '/opt/homebrew/bin/composer'
    }

    stages {
        stage('Prepare release dir') {
            steps {
                script {
                    // 用构建号做版本名，比时间戳好排查
                    env.RELEASE = "release-${String.format('%03d', BUILD_NUMBER.toInteger())}"
                    env.RELEASE_PATH = "${RELEASES}/${env.RELEASE}"
                }
                sh '''
                  echo "本次发布: ${RELEASE}"
                  mkdir -p ${RELEASE_PATH}
                '''
            }
        }

        stage('Checkout') {
            steps {
                // 直接把代码拉到本次 release 目录，而不是 workspace
                dir("${RELEASE_PATH}") {
                    checkout scm
                }
            }
        }

        stage('Composer deps') {
            steps {
                dir("${RELEASE_PATH}") {
		    sh "${COMPOSER_BIN} install --no-dev --no-interaction --optimize-autoloader"
                }
            }
        }

        stage('Runtime & shared config') {
            steps {
                dir("${RELEASE_PATH}") {
                    sh '''
                      mkdir -p runtime/web runtime/logs web/assets
                      chmod -R 775 runtime web/assets

                      # 挂共享配置（数据库密码等不进 Git）
                      ln -sfn ${SHARED}/config/params-local.php config/params-local.php
                      [ -f ${SHARED}/config/db.php ] && ln -sfn ${SHARED}/config/db.php config/db.php
                    '''
                }
            }
        }

        stage('Migrate (gated)') {
            when { branch 'main' }
            steps {
                dir("${RELEASE_PATH}") {
                    sh 'php yii migrate --interactive=0 || true'
                }
            }
        }
	stage('Symlink current (atomic switch)') {
    steps {
        sh """
          set -e
          # 先建新链接（指向目录的 symlink，必须加 -n 避免被当作目录）
          ln -sfn ${RELEASE_PATH}/web ${CURRENT}.new
          # macOS 的 mv 没有 -T：先删旧链接再改名，才是真正替换 current 本身
          rm -f ${CURRENT}
          mv -f ${CURRENT}.new ${CURRENT}
          echo "current -> \\$(readlink ${CURRENT})"
        """
    }
}

        stage('Cleanup old releases') {
            steps {
                sh '''
                  # 保留最近 KEEP 个，按目录名排序删旧的；current 指向的永不删
                  ls -1dt ${RELEASES}/release-* 2>/dev/null | tail -n +$((KEEP + 1)) | while read d; do
                    [ "$(readlink -f ${CURRENT})" = "$(readlink -f $d/web)" ] && continue
                    echo "清理旧版本: $d"
                    rm -rf "$d"
                  done
                '''
            }
        }
    }

    post {
        success {
            echo "发布完成：${env.RELEASE} → 打开 http://localhost:8080 验收"
        }
        failure {
            echo "发布失败：旧版本仍在服务，未受影响。去 Console Output 翻日志。"
        }
    }
}
