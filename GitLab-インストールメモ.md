# GitLabのインストール

## GitLabとは？

GitHubクローン。  
GitHubの環境をローカルで構築できる。  
on-premise(オンプレミス = 自前のサーバ環境)版は無料で使える。  
他に似ているものとしてはGitBucketがある。(こっちは日本人が作ってるけど、機能が少ない？)

## インストール作業

* 環境

OS : CentOS7.2  
インストール対象 : gitlab-ce-8.8.5-ce.1.el7.x

* 手順

1. https://about.gitlab.com/downloads/ にアクセス
2. 「Select Operation System」のプルダウンを選択
3. サーバ上で実行するインストール用のコマンドが表示されるので、その通りに実行  
今回はローカルサーバでfirewallが動いていなかったので、firewallの設定コマンドはスキップ
「2. Add the GitLab package server and install the package」部分のコマンドは、上のコマンドを実行するだけでOK (下の部分は、シェルでやっている部分を手動でやるための手順)
4. 初期アクセス  
「http://サーバアドレス」にアクセスすると、rootユーザのパスワード変更画面が表示されるので、パスワードを変更する  
uid : root  
pw : alphacmc
5. Active Directory\(LDAP\) 連携対応  
設定ファイル「/etc/gitlab/gitlab.rb」があるので、LDAP設定の箇所を修正

<変更前>

    \# gitlab_rails['ldap_enabled'] = false  
    \# gitlab_rails['ldap_servers'] = YAML.load <<-'EOS' # remember to close this block with 'EOS' below  
    \#   main: # 'main' is the GitLab 'provider ID' of this LDAP server  
    \#     label: 'LDAP'  
    \#     host: '_your_ldap_server'  
    \#     port: 389  
    \#     uid: 'sAMAccountName'  
    \#     method: 'plain' # "tls" or "ssl" or "plain"  
    \#     bind_dn: '_the_full_dn_of_the_user_you_will_bind_with'  
    \#     password: '_the_password_of_the_bind_user'  
    \#     active_directory: true  
    \#     allow_username_or_email_login: false  
    \#     block_auto_created_users: false  
    \#     base: ''  
    \#     user_filter: ''  
    \#     attributes:  
    \#       username: ['uid', 'userid', 'sAMAccountName']  
    \#       email:    ['mail', 'email', 'userPrincipalName']  
    \#       name:       'cn'  
    \#       first_name: 'givenName'  
    \#       last_name:  'sn'  
    \#     ## EE only  
    \#     group_base: ''  
    \#     admin_group: ''  
    \#     sync_ssh_keys: false  
    \#  
    \#   secondary: # 'secondary' is the GitLab 'provider ID' of second LDAP server  
    \#     label: 'LDAP'  
    \#     host: '_your_ldap_server'  
    \#     port: 389  
    \#     uid: 'sAMAccountName'  
    \#     method: 'plain' # "tls" or "ssl" or "plain"  
    \#     bind_dn: '_the_full_dn_of_the_user_you_will_bind_with'  
    \#     password: '_the_password_of_the_bind_user'  
    \#     active_directory: true  
    \#     allow_username_or_email_login: false  
    \#     block_auto_created_users: false  
    \#     base: ''  
    \#     user_filter: ''  
    \#     attributes:  
    \#       username: ['uid', 'userid', 'sAMAccountName']  
    \#       email:    ['mail', 'email', 'userPrincipalName']  
    \#       name:       'cn'  
    \#       first_name: 'givenName'  
    \#       last_name:  'sn'  
    \#     ## EE only  
    \#     group_base: ''  
    \#     admin_group: ''  
    \#     sync_ssh_keys: false  
    \# EOS  

<変更後>  
一番下のEOSの行のコメントを外すのを忘れないようにする

    gitlab_rails['ldap_enabled'] = true  
    gitlab_rails['ldap_servers'] = YAML.load <<-'EOS' # remember to close this block with 'EOS' below  
      main: # 'main' is the GitLab 'provider ID' of this LDAP server  
        label: 'LDAP'  
        host: 'xx.xx.xx.xx'  
        port: 389  
        uid: 'sAMAccountName'  
        method: 'plain' # "tls" or "ssl" or "plain"  
        bind_dn: 'xxxx@xxxx.xxxx.xxxx'  
        password: 'xxxx'  
        active_directory: true  
        allow_username_or_email_login: false  
        block_auto_created_users: false  
        base: 'ou=xxxx,dc=xxxx,dc=xxxx,dc=xxxx'  
        user_filter: ''  
    \#     attributes:  
    \#       username: ['uid', 'userid', 'sAMAccountName']  
    \#       email:    ['mail', 'email', 'userPrincipalName']  
    \#       name:       'cn'  
    \#       first_name: 'givenName'  
    \#       last_name:  'sn'  
    \#     ## EE only  
    \#     group_base: ''  
    \#     admin_group: ''  
    \#     sync_ssh_keys: false  
    \#  
    \#   secondary: # 'secondary' is the GitLab 'provider ID' of second LDAP server  
    \#     label: 'LDAP'  
    \#     host: '_your_ldap_server'  
    \#     port: 389  
    \#     uid: 'sAMAccountName'  
    \#     method: 'plain' # "tls" or "ssl" or "plain"  
    \#     bind_dn: '_the_full_dn_of_the_user_you_will_bind_with'  
    \#     password: '_the_password_of_the_bind_user'  
    \#     active_directory: true  
    \#     allow_username_or_email_login: false  
    \#     block_auto_created_users: false  
    \#     base: ''  
    \#     user_filter: ''  
    \#     attributes:  
    \#       username: ['uid', 'userid', 'sAMAccountName']  
    \#       email:    ['mail', 'email', 'userPrincipalName']  
    \#       name:       'cn'  
    \#       first_name: 'givenName'  
    \#       last_name:  'sn'  
    \#     ## EE only  
    \#     group_base: ''  
    \#     admin_group: ''  
    \#     sync_ssh_keys: false  
    EOS  

6. 設定変更の反映  
以下のコマンドを実行。GitLabが起動している状態で実行しないとエラーになるので注意！
`# gitlab-ctl reconfigure`  

## 参考資料

* 公式サイト

https://about.gitlab.com/

* 概要スライド

http://masakura.github.io/gitlab-slide/#/

* CentOS7 + GitLab8.2版設定情報

メール連携, タイムゾーン, HTTPS, SSHとか

https://blog.apar.jp/linux/3555/

* Active Directory\(LDAP\) 連携対応

http://blog.techlab-xe.net/archives/3850

## メモ

* データの場所
gitで管理しているデータの場所

/var/opt/gitlab
