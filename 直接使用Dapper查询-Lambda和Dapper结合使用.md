Lambda和Dapper结合使用

```C#
db.SetTypeMap<SysUser>(); //设置数据库字段名与实体类属性名映射(当实体类属性名称和数据库字段名称不一致时需要设置)

var conn = db.GetConnection(); // 获取数据库连接，也可以直接new MySqlConnection

var sql = db.Queryable<SysUser>().Where(t => t.Id < 20 && t.RealName.Contains("管理员"));

var list = conn.Query<SysUser>(sql.SQL, sql.DynamicParameters).ToList();

foreach (var item in list)
{
    Console.WriteLine(ModelToStringUtil.ToString(item));

    Assert.IsTrue(!string.IsNullOrWhiteSpace(item.UserName));
}
```
