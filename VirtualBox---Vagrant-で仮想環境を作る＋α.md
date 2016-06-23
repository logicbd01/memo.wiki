# vagrant memo

【内容】  
1. VirtualBox + Vagrant を使ってローカルにcentOS6.7の仮想環境を作る
2. 作成した仮想環境にapache, PHP, mysql, Javaをインストール
3. インストールしたものの動作確認
4. メモ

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

### 仮想環境を起動
	'> vagrant up'
	'> vagrant sandbox on'
	とりあえずトライ＆エラーができるようにサンドボックスモードを利用する (サンドボックスモードはメモを参照)

	'- apache インストール'
	'> sudo yum -y install httpd'
	'- apache 起動'
	'> sudo service httpd start'
	'- apache 自動起動設定ON'
	'> sudo chkconfig httpd on'
	'- 設定確認'
	'> chkconfig --list httpd'
	'- ファイルウォール停止'
	'> sudo service iptables stop'
	'- ファイアウォール自動起動設定OFF'
	'> sudo chkconfig iptables off'
	'- 設定確認'
	'> chkconfig --list iptables'
