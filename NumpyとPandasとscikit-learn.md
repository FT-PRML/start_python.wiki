Pythonでデータ分析する際に最もよく使うパッケージが，次の3つです．
* Numpy
* Pandas
* scikit-learn

Anacondaでダウンロードするとこれらのパッケージは初めからインストールされています．
これらのパッケージの細かい使い方は追々学ぶとして，まずは名前を覚えましょう．

Pythonのコードでパッケージ(例えば，numpy)を使用する場合は，次のコードを書いて，パッケージのインポートを行います．

import numpy

ただし，このインポート方法では，後ほど説明する関数を使用する際に毎回 numpy.○○ と書かなくてはいけないので，通常次のようにコードを書きます．

import numpy as np

これで関数を np.○○ で使うことができます．asで指定するnpなどの名前の付け方は何でもよいのですが，ほとんどのパッケージはある程度プログラマーの共通認識で決まった書き方をします．その方が，コードの可読性が高くなります．numpyの場合はnpとしてインポートするのが常識です．

### Numpy

import numpy as np

### Pandas

import pandas as pd

### scikit-learn

import sklearn


