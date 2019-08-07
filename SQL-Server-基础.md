-- testHome DB存在的话删除
if(exists(select * from sys.databases where name = 'testHome'))
	drop database testHome

--创建testHome DB
create database testHome
on(
	name = 'testHome',
	filename = 'E:\play\demo\CSharp\students.mdf'
)

--切换到testHome DB
use testHome

--创建、删除表
if(exists(select * from sys.objects where name = 'classes'))
	drop table classes
go
create table classes(
	id int primary key identity(1,2),
	name varchar(22) not null,
	createDate datetime default getDate()
)
if(exists(select * from sys.objects where object_id = object_id('student')))
	drop table student
go
create table student(
	id int identity(1,1) not null,
	name varchar(20),
	age int,
	sex bit,
	cid int
)
go

--判断表或对象是否存在
if(exists(select * from sys.objects where name = 'classes'))
	print 'have';
go
if(exists(select * from sys.objects where object_id = object_id('student')))
	print 'have';
go
if(object_id('student', 'U') is not null)
	print 'have';
go

--表字段操作（添加、修改、删除）
--添加表字段
alter table student add address varchar(50) not null;
alter table student add tel varchar(11) not null;
--修改表字段
alter table student alter column address varchar(20);

--判断列是否存在，存在就删除
if(exists(select * from sys.columns where object_id=object_id('classes') and name = 'idCard'))
	alter table classes drop column idCard
go
if(exists(select * from information_schema.columns where table_name = 'classes' and column_name = 'col1'))
	alter table classes drop column col1
go
if(exists(select * from information_schema.columns where table_name = 'classes' and column_name = 'tel'))
	alter table classes drop column tel
go

--添加多个字段
alter table student
add tel varchar(11),
	idCard varchar(3);

--添加、删除约束
--添加新列、约束
alter table student
	add number varchar(20) null constraint no_uk unique;
--添加主键
alter table student
	add constraint pk_id primary key(id);
--添加外键约束
alter table student
	add constraint fk_cid foreign key(cid) references classes(id)
--添加唯一约束
alter table student
	add constraint name_uk unique(name);
--添加check约束
alter table student with nocheck
	add constraint check_age check(age>1);
alter table student
	add constraint ck_age check(age>=15 and age<=50)
--添加默认约束
alter table student
	add constraint sex_def default 1 for sex;
--添加一个包含默认值可以为空的列
alter table student
	add createDate smalldatetime null
	constraint createDate_def default getDate() with values;

--删除约束
alter table student drop constraint no_uk;


--插入数据
insert into classes(name) values('c1');
insert into classes values('c2','2012-01-01');
insert into classes(name) values('c3');
insert into classes values('c4',default);

insert into student values('aaa',22,1,1);
insert into student values('bbb',25,0,1);
insert into student values('ccc',24,1,3);
insert into student values('ddd',23,0,3);
insert into student values('eee',21,1,5);
insert into student values('fff',28,0,5);
insert into student values('ggg',null,0,5);
insert into student values(null,null,0,5);
--多条记录同时插入
insert into student 
	select 'hhh',23,1,5 union
	select 'iii',24,0,3 union
	select 'jjj',25,0,5;


--查询、修改、删除数据
--查询数据
select * from classes;
select * from student;
select id,name,age,sex,cid from student where name='aaa';
select * ,(select max(age) from student) from student where name ='aaa';
--修改数据
update student set name = 'admin',sex =1 where id = 1;
--删除数据
delete from student where id = 10;

--备份数据、表
select * into stu from student;
select * into stu1 from(select * from stu) t;

--利用存储过程查询表信息
exec sp_help student;
exec sp_help classes;