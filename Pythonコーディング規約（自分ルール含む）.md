## 自分なりのコーディングルール

基本はPEP8に準拠する。
それ以外のルールをいくつか決めておく。

1. メソッドの引数の粒度はできるだけ小さくする
引数の粒度を小さくすることで、依存関係を低減することができる。

``` python
# Bad Example
def getUser(user_obj):
    return user_dao.findById(user_obj.getId)

# Good Example
def getUser(userId)
    return user_dao.findById(userId)
```

2. メソッドは動詞（＋目的語）にする

3. メソッドの長さは理想的には30行以内、少なくとも100行以内にする

4. for分の中の処理が長い場合、あるいは処理を再利用したい場合はメソッドとして切り出す


## その他意識しておくべき指針
1. コードの重複は悪である。(Don't Repeat Yorself)
重複がある場合は、重複をメソッドにして切り出すなどする。

2. 疎結合になるように書く（依存関係が少なくなるように）
例えば、次のようなプログラムは避ける。
```python
# user_objがidを持つという前提を使ってしまっている
def do_something(user_obj):
    return user_obj.id
```

3. 書いたコードは、可能な限り後で抽象化する

## よくわからないところリスト（いつか解決したい）

1. クラスにするかしないかの判断

2. インナーメソッドを使うかどうかの判断


