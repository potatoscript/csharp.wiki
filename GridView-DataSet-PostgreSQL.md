#Read data from PostgreSQL database and display it on GridView

1. Create a Server class
```c#
public class _Server
    {
        public string _database { get; set; }
        private string server_;
        private string port_;
        private string userid_;
        private string password_;
        private string timeout_;
        private string database_;
        public _Server()
        {
            server_     = "localhost";
            port_       = "5432";
            userid_     = "ptr";
            password_   = "ptr";
            database_   = "ptr";

            _database = string.Format("Server = {0};Port = {1};UserId = {2};PassWord = {3};Database={4};Timeout=300;CommandTimeout=300", 
                server_, port_, userid_, password_, database_);
        }
    }
```
2. Connect to the Server and read data from the database
```c#
 _Server s = new _Server();
 NpgsqlConnection conn = new NpgsqlConnection(s._database);
 conn.Open();
 var sql = "SELECT * FROM TABLE";
 NpgsqlCommand query = new NpgsqlCommand(sql, conn);
 NpgsqlDataReader dr = query.ExecuteReader();
```
3. Send the data to the GridView
```c# 
 _.GridView1.DataSource = dr;
 _.GridView1.DataBind();
```
4. Close the connection
```c#
 conn.Close();
```