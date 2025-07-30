# はじめに
実験室で使用しているロボットシステム制御用GUIソフトウェア`Choreonoid`のインストールを行います．

基本的に端末（ターミナル）での作業となるのでLinuxに慣れ親しむことをおすすめします．

端末への入力は基本的に下に示すような矩形で囲んだ部分です．
```sh
pwd
```

現在ubuntu20.04のサポート終了予告に伴いubunt24.04へのアップデート作業中です。
下記環境表をもとに対応するchoreonoidのバージョンを選択してください。

# 環境
|-|version|-|
|:---:|:---:|:---:|
| Ubuntu | 20.04 | 24.04 |
|Choreonoid|1.7.0|2.2.0|

# Choreonoidのインストール

### ソースコードのビルド
[Choreonoidのホームページ](https://choreonoid.org/ja/downloads.html)からソースコードをダウンロードしビルドを行う．

ホームディレクトリへ移動
```sh
cd
```

<details>
<summary>ubuntu20.04</summary>

バージョン1.7.0のZIPファイルをダウンロード

```sh
wget https://choreonoid.org/_downloads/82c0099aa3492a273519e1906ea56e54/choreonoid-1.7.0.zip
```

ZIPファイルの解凍

```sh
unzip choreonoid-1.7.0.zip
```

開発ツールと依存ソフトウェアのインストール

```sh
cd ~/choreonoid-1.7.0/
misc/script/install-requisites-ubuntu-18.04.sh
```

</details>

<details>
<summary>ubuntu24.04</summary>

バージョン2.2.0のZIPファイルをダウンロード

```sh
wget https://choreonoid.org/_downloads/a2dce3a4e92a511ba45c7ef0094f72ab/choreonoid-2.2.0.zip
```

ZIPファイルの解凍

```sh
unzip choreonoid-2.2.0.zip
```

開発ツールと依存ソフトウェアのインストール

```sh
cd ~/choreonoid-2.2.0/
misc/script/install-requisites-ubuntu-24.04.sh
```
</details>

choreonoid本体のビルド（インストール）
```sh
cmake .
make -j$(nproc)
sudo make install
```

### 動作確認（起動）
インストールで生成したchoreonoidの実行ファイルは`~/choreonoid-*.*.0/bin`に配置される．

それを実行し起動確認を行う．

<details>
<summary>ubuntu20.04</summary>

```sh
cd ~/choreonoid-1.7.0
bin/choreonoid
```

</details>

<details>
<summary>ubuntu24.04</summary>

```sh
cd ~/choreonoid-2.2.0
bin/choreonoid
```

</details>

### bin/choreonoidへのシンボリックリンク作成
現状のままだと，カレントディレクトリによってchoreonoidを起動するためのコマンドを適宜変えないといけない．

そこで単に
```sh
choreonoid
```
と打ち込んでchoreonoidを使用するためにシンボリックリンクを作成する．

既存のシンボリックリンクが存在するかを確認
```sh
which choreonoid
# /usr/local/bin/choreonoid
```
存在すれば一旦削除
```sh
sudo rm /usr/local/bin/choreonoid
```
先ほどビルドしたchoreonoidへのシンボリックリンクを作成

<details>
<summary>ubuntu20.04</summary>

```sh
sudo ln -s /home/robotlab/choreonoid-1.7.0/bin/choreonoid /usr/local/bin/choreonoid
```
</details>

<details>
<summary>ubuntu24.04</summary>

```sh
sudo ln -s /home/robotlab/choreonoid-2.2.0/bin/choreonoid /usr/local/bin/choreonoid
```

</details>

作成したリンクの確認
```sh
readlink /usr/local/bin/choreonoid
# /home/robotlab/choreonoid-*.*.0/bin/choreonoid
```

# 参考文献
* [Choreonoid Install](https://choreonoid.org/ja/manuals/1.7/install/install.html)