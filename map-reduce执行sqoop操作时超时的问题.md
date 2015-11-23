一、问题现象    
1.console显示如下，task进度到100%卡住，很久后提示time out。     
2.查看yarn-edi-resourcemanager-HadoopNamenode.log、yarn-edi-nodemanager-HadoopNamenode.log无异常。    
`15/11/20 14:36:57 INFO mapreduce.Job: Running job: job_1447925196943_0002
15/11/20 14:37:08 INFO mapreduce.Job: Job job_1447925196943_0002 running in uber mode : false
15/11/20 14:37:08 INFO mapreduce.Job:  map 0% reduce 0%
15/11/20 14:37:37 INFO mapreduce.Job:  map 25% reduce 0%
15/11/20 14:37:38 INFO mapreduce.Job:  map 75% reduce 0%
15/11/20 14:37:43 INFO mapreduce.Job:  map 100% reduce 0%
15/11/20 14:48:06 INFO mapreduce.Job: Task Id : attempt_1447925196943_0002_m_000001_0, Status : FAILED
AttemptID:attempt_1447925196943_0002_m_000001_0 Timed out after 600 secs
15/11/20 14:48:08 INFO mapreduce.Job:  map 75% reduce 0%
15/11/20 14:48:24 INFO mapreduce.Job:  map 100% reduce 0%
15/11/20 14:58:37 INFO mapreduce.Job: Task Id : attempt_1447925196943_0002_m_000001_1, Status : FAILED
AttemptID:attempt_1447925196943_0002_m_000001_1 Timed out after 600 secs
15/11/20 14:58:38 INFO mapreduce.Job:  map 75% reduce 0%
15/11/20 14:58:51 INFO mapreduce.Job:  map 100% reduce 0%
15/11/20 15:09:07 INFO mapreduce.Job: Task Id : attempt_1447925196943_0002_m_000001_2, Status : FAILED
AttemptID:attempt_1447925196943_0002_m_000001_2 Timed out after 600 secs
15/11/20 15:09:08 INFO mapreduce.Job:  map 75% reduce 0%
15/11/20 15:09:26 INFO mapreduce.Job:  map 100% reduce 0%`

二、原因分析     
  网络搜索也没有找到明确答案。后来在打开hadoop-2.6.0/logs/userlogs查看时发现其中包括job目录及其下的task目录，按照console显示的task Id，在syslog中找到了如下信息：   
`2015-11-20 14:48:18,357 ERROR [Thread-10] org.apache.sqoop.mapreduce.AsyncSqlOutputFormat: Got exception in update thread: java.sql.SQLException: Incorrect string value: '\xE4\xB8\x89\xE6\x98\x9F...' for column 'NAME' at row 1
	at com.mysql.jdbc.SQLError.createSQLException(SQLError.java:959)
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:3870)
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:3806)
	at com.mysql.jdbc.MysqlIO.sendCommand(MysqlIO.java:2470)
	at com.mysql.jdbc.MysqlIO.sqlQueryDirect(MysqlIO.java:2617)
	at com.mysql.jdbc.ConnectionImpl.execSQL(ConnectionImpl.java:2550)
	at com.mysql.jdbc.PreparedStatement.executeInternal(PreparedStatement.java:1861)
	at com.mysql.jdbc.PreparedStatement.execute(PreparedStatement.java:1192)
	at org.apache.sqoop.mapreduce.AsyncSqlOutputFormat$AsyncSqlExecThread.run(AsyncSqlOutputFormat.java:233)`   

只有商品信息表才有“column 'NAME'”，原因是sqoop写入mysql时不是按utf-8编码写入的，编码不一致导致。  

三、解决方法    
sqoop连接mysql的url添加useUnicode=true&characterEncoding=utf-8参数
mysql_url='jdbc:mysql://HadoopMySQL/edi?useUnicode=true&characterEncoding=utf-8'