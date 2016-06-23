# vagrant memo

【内容】  
1. VirtualBox + Vagrant を使ってローカルにcentOS6.7の仮想環境を作る  
2. 作成した仮想環境にapache, PHP, mysql, Javaをインストール  
3. メモ

## virtual box + vagrant のインストール

1. virtual box のインストール  
	ふつーにインストール

2. vagrant のインストール  
	ふつーにインストール

3. vagrant 用フォルダ作成

4. vagrant 用フォルダ初期化  
	以下のコマンドでフォルダ内に　vagrantfile が作成される

	`> vagrant init BOXファイル名`

	BOXファイルは以下で公開している(vagrant の開発元が管理ししている)  
	https://atlas.hashicorp.com/boxes/search  
	今回は、「bento/centos-6.7」

5. vagrantfile の編集  
	割り当てるIPを設定する

6. vagrant 起動

	`> vagrant up`

7. 起動した環境にSSH接続  
	putty で割り当てたIPに対して接続する  
	putty の設定は文字コードはUTF-8を指定  
	フォントサイズも変えたり, ログ出力設定もするべし  

8. vagrant 停止

	`> vagrant halt`

9. vagrant サスペンド

	`> vagrant suspend`

10. 作成した環境の初期化

	`> vagrant destroy`  
	`> vagrant up`

## apache インストール

1. 仮想環境を起動

	`> vagrant up`  
	`> vagrant sandbox on`

	とりあえずトライ＆エラーができるようにサンドボックスモードを利用する (サンドボックスモードはメモを参照)

2. apache インストール

	`> sudo yum -y install httpd`

3. apache 起動

	`> sudo service httpd start`

4. apache 自動起動設定ON

	`> sudo chkconfig httpd on`

5. 設定確認

	`> chkconfig --list httpd`

6. ファイルウォール停止

	`> sudo service iptables stop`

7. ファイアウォール自動起動設定OFF

	`> sudo chkconfig iptables off`

8. 設定確認

	`> chkconfig --list iptables`

## PHP のインストール＆ apache との連携設定

1. PHP インストール

	`> sudo yum -y install php`

2. apache で PHP を実行する設定

	* viで設定ファイルの修正

		設定ファイルパス  
		/etc/httpd/conf/httpd.conf

		AddType の部分に以下の行を追加

		`AddType application/x-httpd-php .php`  
		`AddType application/x-httpd-php-source .phps`

3. apache 再起動

	`> sudo service httpd restart`

## mysql のインストール

1. インストール済みかをチェック

	`> rpm -qa | grep mysql`

2. いったんアンインストール

	`> sudo yum remove mysql*`

3. 最新版のmysqlをインストール

	`> sudo yum -y install http://dev.mysql.com/get/mysql57-community-release-el6-7.noarch.rpm`  
	`> sudo yum -y install mysql-client mysql-server`

4. インストール確認

	`> rpm -qa | grep mysql`

5. バージョン確認

	`> mysql -version`

6. mysql 起動

	`> sudo service mysqld start`

7. /var/log/mysqld.logで初期パスワードを確認

	> 2016-06-12T09:31:59.605012Z 1 [Note] A temporary password is generated for root@localhost: J<N3EZfWsu-d

8. mysql にrootで接続

	`> mysql -u root　-p`  
	`> 初期パスワードを入力`

9. 初期パスワード変更

	`> SET PASSWORD = '新しいパスワード';`  
	例えば、「Mysql5.7」

10. mysqlの設定ファイルを修正

	設定ファイルパス
	/etc/my.cnf

	* 文字コードをutf-8に設定

		[mysqld]部分に以下を追加

		> character-set-server = utf8

11. mysql 停止 or 再起動

	`> sudo service mysqld stop`  
	`> sudo service mysqld start`

	or

	`> sudo service mysqld restart`

11. mysql 自動起動設定ON

	`> sudo chkconfig mysqld on`

12.  設定確認

	`> sudo chkconfig | grep mysql`

## Java をインストール

1. Oracleサイトからrpmファイルをダウンロード

	今回の場合はLinux x64版

2. サーバ環境に転送

3. ローカルファイルからJavaをインストール

	`> sudo yum -y localinstall ファイルパス`

	今回の場合は、「jdk-8u92-linux-x64.rpm」

4. インストール確認

	`> java -version`

## apache経由でPHPを実行した際にDBを使う設定

1. PHP用のmysqlライブラリをインストール

	`> sudo yum -y install php-mysql`

2. mysql の使用するsocketファイルの場所を確認する

	`> mysql_config --socket`

	> /var/lib/mysql/mysql.sock

3. PHP の設定ファイルを修正

	ファイルパス  
	/etc/php.ini

	`> sudo vi /etc/php.ini`

	> old) mysql.default_port =  
	> new) mysql.default_port = /var/lib/mysql/mysql.sock

## メモ

* vagrantのデフォルト設定だとvagrantfileのパスが作成した環境の/vagrantと共有される

* vagrant destroy -> vagrant up をもっと簡単にする (サンドボックスモード)

	1. vagrant 環境のロールバックを行うプラグイン (sahara)

		sahara インストール

		`> vagrant plugin install sahara`

	2. サンドボックスモード開始

		`> vagrant sandbox on`

	3. ロールバック (サンドボックスモードを開始した環境に戻る)

		`> vagrant sandbox rollback`

	4. サンドボックスコミット

		`> vagrant sandbox commit`

	5. サンドボックスモード解除

		`> vagrant sandbox off`

* 32bitOSに64bitOS環境を作成する

	http://qiita.com/hidekuro/items/fc12344d36d996198e96

* plugin を入れると起動できない

	http://qiita.com/taiko19xx/items/cdbe7e2946f7d5dfa237

* CentOSのバージョン確認

	`> cat /etc/redhat-release`

* CentOSのアーキテクチャ確認

	`> arch`  
	64bitの場合は、「X86_64」
	32bitの場合は、「i686」

* apache 動作確認

	1. htmlファイル作成

	2. apacheの公開ディレクトリへコピー

		centosでのapacheのデフォルト公開パスは/var/www/html

	3. ローカル環境のブラウザで確認

		http://192.168.33.10/sample.html

