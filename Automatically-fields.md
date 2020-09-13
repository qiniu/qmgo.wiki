Qmgo support two ways to make specific fields automatically update in specific API, check [examples here](https://github.com/qiniu/qmgo/blob/master/field_test.go):

# Default fields

- Inject `field.DefaultField` in document struct, Qmgo will update `createAt`、`updateAt` and `_id` in update and insert operation.

````go
type User struct {
	field.DefaultField `bson:",inline"`

	Name string `bson:"name"`
	Age  int    `bson:"age"`
}
````

- Support fields:

| Field    | support type       | support API                               |
| -------- | ------------------ | ----------------------------------------- |
| CreateAt | time.Time          | InsertOne / InsertMany                    |
| UpdateAt | time.Time          | InsertOne / InsertMany/UpdateWithDocument |
| Id       | primitive.ObjectID | InsertOne / InsertMany                    |

# Custom fields

- The document *struct has to implement:

`CustomFields() field.CustomFieldsBuilder`

- Define the custom fields associated with `createAt`、`updateAt` and `_id`, Qmgo will update them in update and insert operation.

```go
type User struct {
    Name string `bson:"name"`
    Age  int    `bson:"age"`

    MyId         string    `bson:"myId"`
    CreateTimeAt time.Time `bson:"createTimeAt"`
    UpdateTimeAt int64     `bson:"updateTimeAt"`
}

// Implement CustomFields() field.CustomFieldsBuilder 
// And define the custom fields
func (u *User) CustomFields() field.CustomFieldsBuilder {
    return field.NewCustom().SetCreateAt("CreateTimeAt").SetUpdateAt("UpdateTimeAt").SetId("MyId")
}
```

- Supported fields

| Field                 | support type                      | support API                                 |
| --------------------- | --------------------------------- | ------------------------------------------- |
| Custom createAt filed | time.Time / int64(unix timestamp) | InsertOne / InsertMany                      |
| Custom updateAt field | time.Time / int64(unix timestamp) | InsertOne / InsertMany / UpdateWithDocument |
| Custom Id field       | primitive.ObjectID/string         | InsertOne / InsertMany                      |