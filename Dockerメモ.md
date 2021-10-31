## Dockerとは⛵ 
- コンテナ型の仮想環境を作成、実行、管理するためのプラットフォーム
    - Dockerのソフトウェアを使用し素早くコンテナ起動が可能
    - 設定ファイルを共有することで異なる環境でも同じ仮想環境を簡単に用意することが可能
- Docker自体はGoで書かれている
- nginx/Apacheといったウェブサーバー MySQLなどのDBサーバーの テンプレートが公式で公開されている
- ハイパーバイザー型よりも軽量でオーバーヘッドが少ないのが特徴
- ホストOSのカーネルを使用して動作するため別環境のOSのコンテナは操作出来ない(windowsではLinuxコンテナの操作はできない)
    - ただしVirtual boxなどの仮想化ソフトウェア上経由でコンテナ操作すれば操作可能
    - Dockerクライアントソフトウェアを使用すればあまり意識する必要なし

## Dockerコマンド一覧 🌮 (docker [コマンド])
|コマンド  | 説明 | リンク
|----  |---- |---- 
|run |新しいコンテナを実行する命令 |[リファレンス](https://docs.docker.jp/engine/reference/commandline/run.html)


## 用語集 📝 
|用語  | 説明
|----  |---- 
|Docker Desktop |Docker管理用のDockerクライアントソフトウェア
|Dockerイメージ |Dockerコンテナ作成の雛形 アプリケーション、ライブラリなど、Appの実行に必要なもの一式をまとめた物になる
|Kubernetes(k8s) |コンテナのオーケストレーションツール
|オーケストレーションツール |複数のコンテナを効率良く管理するための機能が備わったツールのこと <br> (コンテナ設定定義ツールのイメージでOK メモリ割り当て 停止時の復旧処理などの定義が出来る。)
|Infrastructure as code | インフラ環境をコードで定義したもの
|ホストOS        |仮想化において、仮想サーバーを起動させる側のOSのこと
|ゲストOS        |仮想化において、ホストOS上に作成された仮想マシン上で動作するOS
|ホスト型仮想化   | ホストOSにハイパーバイザーと呼ばれる仮想化の機能を用意して行う仮想化のこと(Virtual Box、Hyper-V)など
|コンテナ型仮想化 |Dockerといったコンテナ仮想化を行うソフトウェアを用いて行う仮想化のこと <br> Dockerエンジンによってコンテナの作成、削除などの管理が行われる
|ハイパーバイザー |ホスト型仮想化の仮想マシンを管理するための機能を提供するもの
|Dockerエンジン  |Dockerにおいてコンテナ型仮想化を実現するためのコアとなる機能を持った部分
|オーバーヘッド|コンピュータで何らかの処理を行う際に、その処理を行うために余計に費やされるシステムへかかる負荷や処理時間
|ミドルウェア    |コンピュータの基本的な制御を行うオペレーティングシステムと、各業務処理を行うアプリケーションソフトウェアとの中間に入るソフトウェア
|Dockerデーモン    |Dockerの常駐型プログラム Dockerコンテナの作成やDockerイメージの作成などDockerに対する操作はこのDockerデーモンが受け取り<br> 実際の処理を行う
|バインドマウント    |DockerにおいてホストOS（Dockerデーモンが動作しているOS）上のファイルをコンテナに共有する機能のこと
|    |
|    |



## 参考リンク
[Udemyの講座](https://www.udemy.com/course/docker-k/)  
[Docker イメージ一覧](https://hub.docker.com/search?type=image)
[コマンドリファレンス](https://docs.docker.jp/engine/reference/commandline/toc.html)
[仮想化とコンテナの違い](https://www.sbcloud.co.jp/entry/difference-between-container-and-virtual-machine)  
[WSL 2 対応 Docker Desktop for Windowsを使うための手順](https://astherier.com/blog/2020/08/install-docker-desktop-on-windows10-with-wsl2/#)
