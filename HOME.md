## はじめに

初めまして！ゲーム班4年のAzisioです！

この記事ではゲーム開発体験会の内容を、自身の手元で実行できるようにするまでの導入部分の解説を行います。
大まかに以下のことを行います。

- [Unityのインストール](#Unityのインストール)
- [体験会データのダウンロード&Unityで開いてみる](#体験会データのダウンロードUnityで開いてみる)
- [Visual Studio Codeのインストール](#Visual-Studio-Codeのインストール) (任意)

それでは早速導入に移りましょう！

(わからないことがあったり、導入途中で詰まったりした場合はTwitterのDMに質問をもらえればお答えします！)

## Unityのインストール
**それでは早速Unityをインストールしてみましょう！**

...と意気込んでみたものの、実はインストール手順については同じくゲーム班メンバーのST_Blackericさんが既に解説ページを作ってくださっています。
**(マジでありがとうございます)**

下のページの初めから、「1.3 UnityHub から Unity をインストールする」までを読んで、Unityをインストールしましょう！(一部、下サイトと**異なる手順**を踏む部分があるので、下の補足を一通り見た上でインストールをしてもらえると嬉しいです)

[01. Unity をインストールしよう](https://github.com/AiletS/CasRu_UnityTutorial/wiki/01.-Unity-%E3%82%92%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%97%E3%82%88%E3%81%86)

### **補足**
- リンクをクリックしてこのページから他のページに飛ぶ場合、普通にクリックをすると別タブが開かれないので、この説明書きを読みながら別のページを開きたい場合はリンクの上で右クリック⇒「新しいタブで開く」をクリックしてください。

> Recommend Version と書かれているバージョンのエディターをインストールします。

~~ちなみに2024/04/08時点で、「**2022.3.23f1**」がRecommnded Versionですので、バージョンが変わってなければこちらのインストールをお願いします。~~**2022.3.24f1**に更新されていたのでこちらのインストールをお願いします。既に**2022.3.23f1**をインストールした人は新しくインストールし直す必要はないです。結構長い時間がかかると思うので、なかなかインストールが終わらなくても焦らなくて大丈夫です。

![2024/03/29時点の最新バージョン](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/01_Unity_version_20240329.png)

> 図 6,7 からわかるように Microsoft Visual Studio Community と下の日本語パックの欄にチェックを入れます。

### コードエディタとは

Microsoft Visual Studio Communityとは統合開発環境であり、ソフト一つにシステム開発に必要な機能が詰まっています。チェック欄にチェックを入れた場合、Microsoft Visual Studio Communityが自動でインストールされ、コードエディタの機能を用いて快適にUnityのプログラムを書くことができます。以下は、あとで導入の紹介をするコードエディタ、Visual Studio Codeの画面です。コードが色分けされていたり、フォルダ構造が左側に表示されていたりと、プログラムを快適に書くのに必要な機能が詰まっています。

![](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/VScode%E3%81%AE%E7%94%BB%E9%9D%A2.png)

のちの説明で使用する「Visual Studio Code」をコードエディタとして使用する場合、こちらの欄には**チェックを入れる必要はないです**。~~(Visual Studio Codeの方がVisual Studioより軽いので、本サークルとしては推奨してます)~~

[Visual Studio Codeのインストール](#Visual-Studio-Codeのインストール)にて紹介するサイトを元に、実際に私自身でVisual Studio CodeをダウンロードしてUnityへ導入までしてみたのですが、手順が少々多く複雑に感じたため、PCやネットに不慣れな方は以下の欄にチェックをつけておくのがいいと思います。(チェックをつけた場合、[Visual Studio Codeのインストール](#Visual-Studio-Codeのインストール)の手順は不要になります。)


![チェックを入れる必要はない](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/01_01_Unity%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB.png)

### Unity Hubの日本語化
Unity Hubはデフォルトでは英語で表示されますが、拡張機能などを入れずに日本語化できます。まず、ホーム画面左上の歯車のマークをクリックしてください。

![UnityHub日本語化1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/UnityHub%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%961.png)

その後、AppearanceからLanguageを選択し、日本語にしてください。

![UnityHub日本語化2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/UnityHub%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%962.png)

これで日本語化が完了しました。

## 体験会データのダウンロード&Unityで開いてみる
Unityがインストールできたら、体験会で使うデータを実際にUnityで開いて見ましょう！

### 体験会データのダウンロード
まず、下のページにアクセスしましょう！(GitHubというサービスを用いてデータを保管しています)

[体験会のデータ保管場所](https://github.com/Elise3993/unityCASruTutorial)

以下の通りにDownload ZIPをクリックし、 このサイトに保管されているゲームのデータをダウンロードしましょう！
![ZIPダウンロード、手順1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_01_data%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%891.png)

![ZIPダウンロード、手順2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_02_data%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%892.png)

### ダウンロードしたZIPファイルの展開
ダウンロードされたファイルはZIPと呼ばれる形式でデータ自体が圧縮されているため、**展開**して圧縮される前の状態に戻します。

![ZIP解凍、手順1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_03_%E8%A7%A3%E5%87%8D1.png)

展開先のフォルダはどこでも大丈夫です。(今回はZIPファイルと同じ場所に展開しています。)
![ZIP解凍、手順2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_04_%E8%A7%A3%E5%87%8D2.png)

### 展開したデータをUnityで開く
[Unityのインストール](#Unityのインストール)でインストールしたUnity Hubを開き、以下の写真の通りに開く→taikenkai2023を選択するとUnityでデータが開けると思います

(バージョンが違います、みたいな注意が表示された場合、**2022.3.23f1**を選択して開いてください)

![Unityで開く1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_05_Unity%E3%82%92%E9%96%8B%E3%81%8F.png)

![Unityで開く2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/02_06_Unity%E3%82%92%E9%96%8B%E3%81%8F2.png)

ここで、左側のhierarchyウインドウにuntitledと表示されている場合、以下の手順に沿って、GameSceneに移動してください(SceneはUnityの場面を指します。TitleScene、GamaSceneみたいに分けて使います)

![Untitled対策1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/README_01.png)

![Untitled対策2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/README_02.png)

## Visual Studio Codeのインストール

[こちら](https://qiita.com/riekure/items/ec35feeef553637a4113)の記事を参考に導入を進めてください！！以下、↑の導入をすべて進めたものとして、導入手順を書きます。""で囲まれた部分は記事中の見出しと対応しています。

- "VSCodeをインストールする"
- "VSCodeに拡張機能をインストールする"
- "Unity の新規プロジェクトを作成する"の代わりに、[体験会データのダウンロード&Unityで開いてみる](#体験会データのダウンロードUnityで開いてみる)で開いたプロジェクトを開く
- "UnityのPackage ManagerからVisual Studio EditorをImportする"
(画面にunlockのボタンが出てない場合は飛ばしてください、既にimportされています(下のような場合))

![](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/Unity%E3%81%ABVScode%E5%B0%8E%E5%85%A5.png)

[こちら](https://dotnet.microsoft.com/ja-jp/download)から.NET8.0をダウンロード

.NETダウンロード後はPCを再起動すると適用されるようです。
([こちら](https://www.orionn.silver-fruit.com/netcoresdkerr/)のページを参考にさせていただきました。)

以上でVisual Studio Codeの導入は完了です！お疲れさまでした！

### 補足:Visual Studio Codeの日本語化

Visual Studio Codeを入れたばかりだと、日本語化されておらず英語になっていると思います。これを拡張機能を用いて日本語化することが出来ます。

VScodeの左側に表示されるサイドバーから四角4つのマークをクリックし、画面左上の検索窓にJapaneseと打ちます。Japanese Language Packが一番上に表示されると思うので、それをInstallします。

![VScodeの日本語化1](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/VScode%E3%81%AE%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%961.png)

インストールが終わると画面右下に以下の画像のようなポップアップが表示されると思うので、青いボタンをクリックします。

![VScodeの日本語化2](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/VSCode%E3%81%AE%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%962.png)

再起動後、日本語化が完了しているはずです！

![VScodeの日本語化3](https://github.com/Elise3993/unityCASruTutorial/blob/main/Wiki_Images/VSCode%E3%81%AE%E6%97%A5%E6%9C%AC%E8%AA%9E%E5%8C%963.png)
