# 繋がる継手迷路の未制作モジュール

[繋がる継手迷路](https://omoshironics.com/tsugite/)のモジュールのうち、**まだだれも刷っていないもの**の STL、STEP、組み立ての手順書を置いている所です。CAD で確かめただけなので、動かないかもしれません。

- 絵と動きを見て選ぶ：[モジュール一覧（未制作）](https://omoshironics.com/tsugite/modules/?state=plan)
- 作った結果を送る：[作った結果を送るページ](https://omoshironics.com/tsugite/report/)
- つなぎ目の規格：[tsugite-maze-standard](https://github.com/sibucho86/tsugite-maze-standard)

## ダウンロード

ZIP は[リリース](https://github.com/sibucho86/tsugite-maze-modules/releases)にあります。1台に1つで、名前は `tsugite-<モジュールの名前>-v<バージョン>-<規格の稿>.zip`（例：`tsugite-kettle-v0.2-draft7.zip`）です。同じモジュールの ZIP がいくつかあるときは、いちばん新しいリリースのものを使ってください。名前に規格の稿が付いていない ZIP には、前の形の軸受キャップが入っています。そのまま使えます。それぞれのモジュールのページのボタンからもダウンロードできます。

| ZIP の中身 | |
|---|---|
| `print_all.stl` | 1台を作るのに要る部品の全部を、刷る向きで並べたもの |
| `*.stl` | 部品1つずつの STL |
| `module.step` | 組んだ形の STEP。直すときはこれを使う |
| `ASSEMBLY.pdf` | 絵だけの組み立ての手順書（A4 1枚） |
| `PRINT_SET.md` | 部品の数、勧める色、刷る条件 |
| `module.json` | 規格の申告（ポートの位置、速度比など） |

## 作ったら

動いたかどうかを[報告のフォーム](https://omoshironics.com/tsugite/report/)から教えてください。うまくいかなかった報告や、直したモデルも受け付けています。届いた報告をもとに形を直し、直したバージョンのページに協力者として名前を載せます。

## ライセンス

CC BY 4.0 です。使うときは作者（しぶちょー）の表示をしてください。くわしくは [LICENSE.md](LICENSE.md) を見てください。
