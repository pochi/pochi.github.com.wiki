### 行数を数える

```R
> nrow(traindata)
[1] 42000
```

### カラム数を数える

```R
> ncol(traindata)
[1] 785
> 
```

### dimでも取れる

```R
> dim(traindata)
[1] 42000   785
> 
```


### 特定行を取得

```R
> traindata[1,,]
```

### 特定列を取得

```R
> traindata[,1]
```

カラム名がついている場合（ここではtraindataにlabelプロパティがある場合）で取得可能。

```R
> traindata["label"]
or
> traindata$label
```
