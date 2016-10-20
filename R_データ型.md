### 型の確認方法

```R
> class(traindata)
[1] "data.table" "data.frame"
> typeof(traindata)
[1] "list"
> mode(traindata)
[1] "list"
> 
```

classはOOP的な観点で、typeofはどういったオブジェクトとして振舞うかで、modeは基本型に近いのは何かという観点でだしてくれる（らしい）

### 型一覧

- 数値
- 文字列
- ベクトル
- 行列
- リスト
- データフレーム
- NULL
- Boolean(TRUE/FALSE)
- NA(欠損値)
- NaN
- Inf(無限大)