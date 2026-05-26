## PostgreSQL日本語ドキュメント内に含められないNGな語を定めています

使用NGな語が含まれていた場合は[GitHub Actions](https://github.com/pgsql-jp/jpug-doc/actions)で以下のようなエラーでテストに失敗します。

```
xaggr.sgml:それぞれのワーカが、部分状態値を生成し、最後にこれらの状態値を結合して最終状態値を生成します。
使用NGな語が見つかりました。
make: *** [Makefile:294: check-ng] エラー 1
```

このテストはローカルでも`make check`で実行できます。

```console
$ cd doc/src/sgml
$ make check
xaggr.sgml:それぞれのワーカが、部分状態値を生成し、最後にこれらの状態値を結合して最終状態値を生成します。
使用NGな語が見つかりました。
make: *** [Makefile:294: check-ng] エラー 1
```

`ワーカ`がNGな語なので、`ワーカー`に修正する必要があります。

修正する先の用語がわからない場合はDisscussionsの[NGとする語](https://github.com/pgsql-jp/jpug-doc/discussions/categories/ng%E3%81%A8%E3%81%99%E3%82%8B%E8%AA%9E)を検索してみてください。

## NGな語の登録

プロジェクト内で合意がとれたら、トップディレクトリの[.ng.list](https://github.com/pgsql-jp/jpug-doc/blob/doc_ja_18/.ng.list)に追加します。
`git grep`の正規表現にマッチする語がNGになります。実際には以下のコマンドが実行されます。

```console
git --no-pager grep -f .ng.list *sgml ref/*sgml
```

