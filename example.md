测试例子
为了方便查看, 演示的时候我使用sql, 实际使用要使用base64格式. 

# 解析为SQL
`--sql`
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/34665cb6-7da0-491d-9bcf-f9165a69cce1)

# 解析为回滚SQL
`--sql --rollback`
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/238ce669-03d6-4154-93ec-3c7dbe896d11)

# 解析为BASE64格式
`--base64 --verbose=4`
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/9ffc2676-0bcf-44ea-a41c-3ad4138d94eb)

# 分析BINLOG
`--analyze`
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/a10229f8-ba38-4c48-9f81-d66c9f81304d)
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/fa2bebad-242b-4a3b-a392-a9dd0c33ef3b)
![image](https://github.com/ddcw/pymysqlbinlog/assets/32298386/e8376753-27a1-428f-9bfa-32eed3a36e2a)
