# Model
Model文件夹下的一些helper类，封装了一些数据库的基本操作（增删改查），与后台的数据库组成了Model层。
```
public static int ExecuteNonQuery(string sql, params OracleParameter[] parameters)
{
    using (OracleConnection conn = new OracleConnection(connectString))
    {
        conn.Open();
        using (OracleCommand com = conn.CreateCommand())
        {
            com.CommandText = sql;
            foreach (var parameter in parameters)
            {
                com.Parameters.Add(parameter);
            }
            return com.ExecuteNonQuery();
        }
    }
}
```
## 参数
参数包含sql语句以及参数化查询所需的参数。

## 执行过程
1. 使用连接字符串新建连接
2. 打开连接
3. 通过sql新建命令
4. 添加参数
5. 执行命令