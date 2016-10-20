### ベクトルを作る

```R
> vector <- c(1,2,3,4,5)
> vector
[1] 1 2 3 4 5
> vector <- 1:10
> vector
 [1]  1  2  3  4  5  6  7  8  9 10
> vector <- seq(1,10)
> vector
 [1]  1  2  3  4  5  6  7  8  9 10
> 
```

### 演算

```R
> vector1 <- 1:5
> vector2 <- 3:8
> vector1 + 3
[1] 4 5 6 7 8
> vector2 - 2
[1] 1 2 3 4 5 6
> vector1 <= vector2
[1] TRUE TRUE TRUE TRUE TRUE TRUE
 警告メッセージ: 
 vector1 <= vector2 で: 
   長いオブジェクトの長さが短いオブジェクトの長さの倍数になっていません 
> vector2 <- 4:8
> vector1 <= vector2
[1] TRUE TRUE TRUE TRUE TRUE
> union(vector1, vector2)
[1] 1 2 3 4 5 6 7 8
> intersect(vector1, vector2)
[1] 4 5
> setdiff(vector1, vector2)
[1] 1 2 3
> 
```

### Matrix(行列)のカラム名取得

colnamesでカラム名が取得できる。

```R
> matrix <- as.matrix(traindata[1:28000, ])
> colnames(matrix)
  [1] "label"    "pixel0"   "pixel1"   "pixel2"   "pixel3"   "pixel4"   "pixel5"   "pixel6"   "pixel7"  
 [10] "pixel8"   "pixel9"   "pixel10"  "pixel11"  "pixel12"  "pixel13"  "pixel14"  "pixel15"  "pixel16" 
 [19] "pixel17"  "pixel18"  "pixel19"  "pixel20"  "pixel21"  "pixel22"  "pixel23"  "pixel24"  "pixel25" 
 [28] "pixel26"  "pixel27"  "pixel28"  "pixel29"  "pixel30"  "pixel31"  "pixel32"  "pixel33"  "pixel34" 
 [37] "pixel35"  "pixel36"  "pixel37"  "pixel38"  "pixel39"  "pixel40"  "pixel41"  "pixel42"  "pixel43" 
 [46] "pixel44"  "pixel45"  "pixel46"  "pixel47"  "pixel48"  "pixel49"  "pixel50"  "pixel51"  "pixel52" 
 [55] "pixel53"  "pixel54"  "pixel55"  "pixel56"  "pixel57"  "pixel58"  "pixel59"  "pixel60"  "pixel61" 
 [64] "pixel62"  "pixel63"  "pixel64"  "pixel65"  "pixel66"  "pixel67"  "pixel68"  "pixel69"  "pixel70" 
 [73] "pixel71"  "pixel72"  "pixel73"  "pixel74"  "pixel75"  "pixel76"  "pixel77"  "pixel78"  "pixel79" 
 [82] "pixel80"  "pixel81"  "pixel82"  "pixel83"  "pixel84"  "pixel85"  "pixel86"  "pixel87"  "pixel88" 
 [91] "pixel89" .....
```

### Matrix(行列)の要素へのアクセス

```R
# 28000行をMatrixに変換
> matrix <- as.matrix(traindata[1:28000, ])
# 2行目3列目のデータを取得
> matrix[2,3]
[1] 0
# 2行目だけ取得
> matrix[2,][1:10]
# 1列目以外を取得して最初の3行を抽出
> matrix[,-1][1:3,]
```

### 行列積

かけ算すると各要素にたいして積を算出します。

```R
> moge <- matrix(c(1,2,3,4), nrow=2)
> fuga <- matrix(c(5,6,7,8), nrow=2)
> moge * fuga
     [,1] [,2]
[1,]    5   21
[2,]   12   32
> fuga
     [,1] [,2]
[1,]    5    7
[2,]    6    8
> sum(moge * fuga)
[1] 70
```