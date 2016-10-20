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