# はじめに
昨年GitHubはパスワード認証を廃止しました．そのためそのままではコマンドライン上でcloneやpushなどを行うことができません．

このページではSSH接続の設定を行い，GitHub上のリポジトリを扱える様にします．

# 接続手順
## 鍵の生成
SSHは鍵認証と呼ばれるものの一つで，自分は秘密鍵を，相手側は公開鍵を持っている必要があります．秘密鍵が鍵本体，公開鍵が錠とイメージしてもらえればわかりやすいと思います．両者が揃うことで初めてサーバーとの接続が成功します．アクセス先に錠を渡して通信内容を暗号化してもらうことで，対応する鍵(秘密鍵)を持ってる自分しか通信内容を復号化できなくなるイメージです．

まずはSSHの秘密鍵と公開鍵を生成します．鍵はホームディレクトリ直下の`.ssh`ディレクトリに入れる必要があるのでない場合はディレクトリを作成します．
```sh
mkdir ~/.ssh && cd ~/.ssh
```

それでは鍵を作りましょう．鍵の生成は`ssh-keygen`コマンドで行います．
`t`オプションを使用して`ed25519`を指定していますが，これは暗号化手法を示しています．昔は`rsa`方式が主流でしたが，これからはより強固でパフォーマンスに優れる`ed25519`の時代です．こちらを使いましょう．(量子コンピュータが実用化された以降は逆に脆弱なので，むしろデフォルトの耐量子暗号がおすすめ．)

鍵の生成コマンドを実行します．
```sh
ssh-keygen -t ed25519
```
下のように保存する鍵の名前を聞かれますが，デフォルトで結構ですので何も入力せずに`Enter`を押します．
```
Generating public/private rsa key pair.
Enter file in which to save the key (/home/USERNAME/.ssh/id_ed25519):
```
以下のように鍵を使用する際のパスワードの入力を求められるので2回入力し最後に`Enter`を押すと生成が完了します．
```sh
Enter passphrase (empty for no passphrase): ### ここでパスワードを入力 ###
Enter same passphrase again: ### ここでパスワードを再度入力 ###
Your identification has been saved in /home/USERNAME/.ssh/id_ed25519.
Your public key has been saved in /home/USERNAME/.ssh/id_ed25519.pub.
The key fingerprint is:
SHA256:MbVB5VaC795Ze2DxfPbcd0IUwXlsYww/sH8UhwGAUek USERNAME@PCNAME
The key's randomart image is:
+--[ED25519 256]--+
|        .=*=+=*B.|
|        ..o+ oO+*|
|        o...o..*o|
|         oE.. +..|
|        S  . . =.|
|            . + B|
|           . + *=|
|            . +.B|
|               .+|
+----[SHA256]-----+
```

ここで`.ssh`ディレクトリの中に自分が持っておく秘密鍵`id_ed25519`，相手側が持っておく公開鍵`id_ed25519.pub`の二つが生成されているはずです．
```sh
ls
# id_ed25519	id_ed25519.pub
```

これで鍵の生成は完了です．

## 公開鍵のGitHubへの登録
次は公開鍵をGitHub側に持たせる設定を行います．
[GitHub](https://github.com)にアクセスに作成したアカウントでログインしましょう．
（ここからはスクショを撮るのがめんどくさいので言葉で説明します．すみません）

ページ右上のアイコンをクリックし，下から二番目，`Sign out`の上の`Settings`をクリックします．
するとアカウントの設定ページに飛びます．
左側に設定項目が並んでいますが，**Access**カテゴリ内の`SSH and GPG keys`をクリックします．
ここで上の**SSH keys**の右に`New SSH key`と書かれた緑色のボタンがあるのでクリックします．
`Title`は任意で構いません．複数の端末からGitHubにアクセスしたいという場合は分かりやすい名前にするのがいいでしょう．
`Key`の部分ですが，ここには公開鍵`id_ed25519.pub`の中身をコピーして貼り付けます．公開鍵をエディターなどで開いて全選択からのコピーで問題ありません．
最後に下にある緑色の`Add SSH key`ボタンを押して登録完了です．

## いざ接続
それでは登録した鍵を使って`ssh`コマンドで接続を行いましょう．
```sh
ssh -T git@github.com
```
入力すると`Enter passphrase for key 'id_ed25519' :`とパスワードの入力を求められるかもしれないので，その時は鍵作成時に決めたパスワードを入力しましょう．
```sh
# Hi 〇〇! You've successfully authenticated, but GitHub does not provide shell access.
```
と表示されたら成功です．お疲れ様でした．
