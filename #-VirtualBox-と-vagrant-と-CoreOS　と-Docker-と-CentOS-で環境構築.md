
なんか数え役満みたい。。。

## 参考URL

http://omiend.hatenablog.jp/entry/2015/12/24/234459

http://knowledge.sakura.ad.jp/tech/3390/

## 1. VirtualBox と vagrant のインストール

ふつーにインストール

## 2. vagrant 用フォルダ作成

`> mkdir フォルダ名`

## 3. CoreOS 用の vagrantfile の取得

CoreOS　開発元がgithubで公式にvagrantfileを配布しているので、それを取得

参照ドキュメント :  
https://coreos.com/os/docs/latest/booting-on-vagrant.html

github リポジトリ :  
https://github.com/coreos/coreos-vagrant.git

`> git clone https://github.com/coreos/coreos-vagrant.git`

## 4. vagrantfile の編集

CPUやメモリの割り当て量や、IPの設定、ホストとゲストの共有ディレクトリ設定等が行えるので、必要があれば設定する

ちなみにデフォルトの設定はこんな感じ \(詳しいことはよくわからん\)

IP設定  
> ip = "172.17.8.#{i+100}"  
> config.vm.network :private_network, ip: ip  

共有ディレクトリ設定  
> \# Uncomment below to enable NFS for sharing the host machine into the coreos-vagrant VM.  
> \#config.vm.synced_folder ".", "/home/core/share", id: "core", :nfs => true, :mount_options => ['nolock,vers=3,udp']  
> $shared_folders.each_with_index do |(host_folder, guest_folder), index|  
> config.vm.synced_folder host_folder.to_s, guest_folder.to_s, id: "core-share%02d" % index, nfs: true, mount_options: ['nolock,vers=3,udp']  
> end

> if $share_home  
> config.vm.synced_folder ENV['HOME'], ENV['HOME'], id: "home", :nfs => true, :mount_options => ['nolock,vers=3,udp']  
> end

## 5. vagrant 起動

`> vagrant up`

※最初に起動したときには、以下のメッセージが出たのでVirtualBoxのGUIのほうから paused を解除した

> The guest machine entered an invalid state while waiting for it
> to boot. Valid states are 'starting, running'. The machine is in the
> 'paused' state. Please verify everything is configured
> properly and try again.

> If the provider you're using has a GUI that comes with it,
> it is often helpful to open that and watch the machine, since the
> GUI often has more helpful error messages than Vagrant can retrieve.
> For example, if you're using VirtualBox, run `vagrant up` while the
> VirtualBox GUI is open.

> The primary issue for this error is that the provider you're using
> is not properly configured. This is very rarely a Vagrant issue.

## 6. SSH 接続情報を確認

`> vagrant ssh-config`

> Host core-01  
>   HostName 127.0.0.1  
>   User core  
>   Port 2222  
>   UserKnownHostsFile /dev/null  
>   StrictHostKeyChecking no  
>   PasswordAuthentication no  
>   IdentityFile "C:/99.vagrant/.vagrant.d/insecure_private_key"  
>   IdentitiesOnly yes  
>   LogLevel FATAL  
>   ForwardAgent yes  

## 7. CoreOS に SSH で接続

デフォルト設定接続情報  
IP : 127.0.0.1  
PORT : 2222
UID : core

※Putty で接続する場合

* PuTTYgen を起動  
* 「既存の秘密鍵の読込」を選択  
* `vagrant ssh-config` で表示した IdentityFile を読み込む \(読込ダイアログですべてのファイルにしないと表示されないので注意\)  
* 「生成した鍵の保存 : 秘密鍵の保存」を選択 \(「パスフレーズが～」と表示されるがOK\)  
  
* PuTTY を起動  
* 「接続 -> SSH -> 認証」の「認証のためのプライベートキーファイル」で、保存した秘密鍵ファイルを指定  
* 「セッション」で接続先情報を入力して、接続する  

## 8. CoreOS に Docker でCentOS のコンテナを作る

* CoreOS にログイン  
* CentOS の docker イメージを取得  
	`> docker pull centos`  
	公式イメージ配布サイトは以下  
	https://hub.docker.com/explore/  
* 取得したイメージの確認  
	`> docker images`  
* docker のコンテナ作成  
	`> docker run -it --name="centos01" centos /bin/bash`  
	コンテナの作成と実行が同時に行われる。この場合は、bashが実行されるので、`> exit`でログアウトする  
* コンテナの確認  
	`> docker ps -a`  
* コンテナ起動  
	`> docker start centos01`  
* コンテナへのログイン  
	`> docker attach centos01`



