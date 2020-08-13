- 初始化的配置不一样

`Qmgo`将参考了一些official mongoDB driver的初始化配置，比如用`ReadPref`来替代`Mgo`的`Mode`
```go
	cfg = Config{
		Uri:              "mongodb://localhost:27017",
		Database:         "user",
		Coll:             "classs",
		ReadPreference:   &ReadPref{Mode: readpref.SecondaryMode, MaxStalenessMS: 500},
	}
	cli, err := Open(context.Background(), &cfg)
```
- 接口差异

    - 大部分接口需要传入Context
    - UpdateOne API need operate $

    - 接口命名变化
```go
    Update -> UpdateOne
    Insert -> InsertOne
```