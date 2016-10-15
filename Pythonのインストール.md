Welcome to the start_python wiki!

## Pythonのダウンロード
PythonはAnacondaでダウンロードするのが便利です．
[Anacondaはここからダウンロード](https://www.continuum.io/downloads)

AnacondaにはPythonでよく使うパッケージ，特にデータ分析でよく使うパッケージが一通り一緒にダウンロードできます．

## Python2とPython3
Pythonには2系と3系があります．この2つは基本的に互換性がありません．例えば，print文が違います．

* Python2
print 'Hello World'
* Python3
print('Hello World')

そのため，2か3かを選ぶ必要があります．
両方入れることもできますが，システム周りで問題が起こりやすいです．

現在，徐々に3系に移植されていますが，2系でしか使えないパッケージも結構あります．

可視化パッケージなどはまだ3系に対応していないものも多いです．

適当ですが，選ぶ際の参考に．
* しばらくはそれほどPythonは使わないが，いずれはPythonをやりたい人→Python3
* 今のうちからPythonで可視化などいろんなパッケージに触りたい人→Python2
* システム周りの問題も含めて，Pythonをじっくりやりたい人→Python3とPython2両方

## パッケージのインストール
Pythonではコマンドプロンプト(ターミナル)上でpipをたたいてパッケージをインストールします．

例えば，SymPyという代数用パッケージをインストールする場合，コマンドプロンプトを立ち上げて，

pip install sympy

と打ち込むだけでパッケージをインストールできます．

## バージョンの確認
インストールしたPythonのバージョンを確認するには，コマンドライン上で

python -V

と打ち込みます．