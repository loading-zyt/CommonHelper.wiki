--局部变量（用户自定义的变量，通常用于储存从表中查询到的数据或当做程序执行过程中的暂存变量）
/*
--声明
declare @id char(10)
declare @age int
--赋值
-- set 一般用于将常量赋值给指定的变量。
-- select 多用于查询结果进行赋值，当然也可以将常量赋值给变量。
-- select 进行赋值时，如果查询结果是多条，会用最后一条数据赋值，之前的都将被覆盖。
select @id = 22
set @age = 55
print convert(char(10),@age)+'#'+@id
select @age,@id
*/

/*
--示例（Hello World）
declare @name varchar(20);
declare @result varchar(200);
set @name = 'pika';
set @result = @name + ' ,Hello World!';
select @result
*/

/*
--示例（查询数据）
declare @id int,@name varchar(20);
set @id = 1;
select @name = name from student where id = @id;
select @name;
*/

/*
--select赋值
declare @name varchar(20);
select @name = 'bbb'
select * from student where name = @name;
*/

--全局变量（系统内部的变量，一般存储一些系统的配置设定值、统计数据）
--最后一次自增的值
select @@identity;
--将student表的列以2自增的形式创建一个tab表
select identity(int,1,2) as id into tab from student;
select * from tab;
--影响行数
select @@rowcount;
--返回链接上打开的游标当前限定行的数目
select @@cursor_rows;
--T-SQL的错误号?
select @@error;
select @@procid;

--配置函数
--设置每周的第一天，表示周日
set datefirst 7;
--结果是3？？？
select @@datefirst as '每周第一天', datepart(dw,getDate()) as '今天是星期';
--返回当前数据库唯一时间戳
select @@dbts;
set language 'us_english';
--返回语言ID
select @@langId as 'Language ID';
--返回语言名称
select @@language as 'Language Name';
--返回当前会话的当前锁定超时设置（毫秒）
select @@lock_timeout;
--返回 SQL Server 实例允许同时进行的最大用户连接数
select @@max_connections;
--返回decimal 和 numeric 数据类型所用的精度级别
select @@max_precision as 'Max Precision';
--SQL Server 的本地服务器的名称
select @@servername;
--服务名
select @@servicename;
--当前会话进程id
select @@spid;
--text最大长度
select @@textsize;
--当前数据库版本信息
select @@version;

--系统统计函数
select @@connections;
select @@pack_received;
select @@cpu_busy;
select @@pack_sent;
select @@timeticks;
select @@idle;
select @@total_errors;
select @@io_busy;
select @@total_read;
select @@packet_errors;
select @@total_write;

--输出语句
select 1+2;
select @@language;
select user_name();
print 1+2;
print @@language;
print user_name();

--逻辑控制语句
--if示例
if 2>3
	print '2>3';
else
	print'2<3';

if (2>3)
	print '2>3';
else if(3>2)
	print '3>2';
else
	print 'other';
--查询判断
declare @id char(20),
	@pid char(20),
	@name varchar(20);
set @name = 'xian';
select @id = id from ab_area where name = @name;
select @pid = pid from ab_area where id = @id;
print @id + '#' + @pid;
if @pid>@id
	begin
		print @id + '%';
		select * from ab_area where pid like @id + '%';
	end
else
	begin
		print @id + '%';
		print @id + '#' + @pid;
		select * from ab_area where pid = @pid;
	end
go

--while循环
declare @i int;
set @i = 1;
while (@i<11)
	begin
		print @i;
		set @i = @i+1;
	end
go

--while continue 
declare @j int;
set @j = 1;
while(@j<11)
	begin
		if(@j=5)
			begin
				set @j = @j +1;
				continue;
			end
		print @j;
		set @j = @j +1;
	end
go

--while break
declare @k int;
set @k = 1;
while(1=1)
	begin
		if(@k=5)
			begin
				set @k = @k + 1;
				break;
			end
		print @k;
		set @k = @k + 1;
	end
go

--case
select *,
	case sex
		when 1 then 'boy'
		when 0 then 'girl'
		else 'alien'
	end as 'sex'
from student;

--批处理语句go
use testHome
go

--延时执行，类似于定时器、休眠
waitfor delay '00:00:03'
print 'after 3 seconds,execute.'

select s.id,s.name,c.name,
	case s.sex
		when 1 then 'boy'
		when 0 then 'girl'
		else 'alien'
	end as 'sex'
from student as s left join classes as c
on s.cid=c.id