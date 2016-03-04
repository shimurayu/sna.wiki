【フォルダ構成】
　/vagrant
     /sna
       /public　→　PC上のpublicフォルダ

【手順】

■git pull
vagrant@enpit:/vagrant/sna$ git pull

■branch作成
vagrant@enpit:/vagrant/sna$ git branch (branch name)

■branchへ移動
vagrant@enpit:/vagrant$ git checkout (branch name)
vagrant@enpit:/vagrant$ git branch -v

■branch確認（snaフォルダ）
vagrant@enpit:/vagrant$ cd sna/
vagrant@enpit:/vagrant/sna$ git branch -v

（htmlファイル編集）

■add
vagrant@enpit:/vagrant/sna/public$ git add .

■stasus確認
vagrant@enpit:/vagrant/sna/public$ git status

■commit
vagrant@enpit:/vagrant/sna/public$ git commit -a -m 'kakunin'

■push
vagrant@enpit:/vagrant/sna/public$ git push -u origin ponishixxx


【参考】

■PC上のフォルダ（C:\Users\nttdata07\vagrant\sna\public）照会
vagrant@enpit:/vagrant/sna$ cd public/
vagrant@enpit:/vagrant/sna/public$ ll
