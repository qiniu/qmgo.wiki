# Initial configuration

About initial configuration, `qmgo` will refer to some of the `official mongoDB driver`, such as using `ReadPref` instead of `Mgo`'s `Mode`

```go
	cfg = Config{
		Uri:              "mongodb://localhost:27017",
		Database:         "user",
		Coll:             "classs",
		ReadPreference:   &ReadPref{Mode: readpref.SecondaryMode, MaxStalenessMS: 500},
	}
	cli, err := Open(context.Background(), &cfg)
```
# API

- Most API need `Context` as parameter

- The implement of `NewObjectID()` is different

- Update interfaces(UpdateOne、UpdateAll...) must contain key beginning with '$':
Following codes are illegal in `qmgo` or `official mongoDB driver`, which is legal in `mgo`
```go
	filter := bson.M{
		"name": "Alice",
	}
	update := bson.M{
	//	"$set": bson.M{    // this is required in qmgo or official mongoDB driver, not required in mgo
			"name": "Alice1",
			"age":  18,
	//	},
	}
	err = cli.UpdateOne(context.Background(), filter, update)
```

- Mgo will initial the field to default value of Go when it's not initialed, Qmgo will not。
  For example, if you insert a field of slice type without initialization, it is `[]`in mongoDB when use Mgo, and `null` when use Qmgo 
  https://github.com/qiniu/qmgo/issues/117   

- The name of interface
```go
    Update(...) -> UpdateOne(...)
    Insert(...) -> InsertOne(...)
```