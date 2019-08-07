--基本常用查询
select * from student;
--查询所有 all
select all sex from student;
--过滤重复 distinct
select distinct sex from student;
--统计 count
select count(*) from student;
select count(sex) from student;
select count(distinct sex) from student;
--获取前N条记录 top
select top 3 * from student;
--列重命名 alias column name
select id as I,name 'N',sex S from student;
--表重命名 alias table name
select id,name,s.id,s.name from student s;
--列运算
select (age+id) col from student;
select s.name + '-' + c.name from classes c,student s where s.cid = c.id;
--条件 where
select * from student where id=2;
select * from student where id>7;
select * from student where id<3;
select * from student where id<>3;
select * from student where id>=3;
select * from student where id<=5;
select * from student where id!>3;
select * from student where id!<5;
--并且 and
select * from student where id>2 and sex =1;
--或者 or
select * from student where id=2 or sex =1;
--并且 between...and...
select * from student where id between 2 and 5;
select * from student where id not between 2 and 5;
--模糊查询 like
select * from student where name like '%d%';
select * from student where name not like '%d%';
select * from student where name like 'd%';
select * from student where name like '%[a,b,c]%';
--子查询 in
select * from student where id in(1,2);
-- not in
select * from student where id not in(1,2,3);
--is null
select * from student where age is null;
--is not null
select * from student where age is not null;
--排序 order by
select * from student order by name;
select * from student order by name desc;
select * from student order by name asc;
--分组 group by
--按照年龄分组统计
select count(age),age from student group by age;
--按照性别分组统计
select count(*),sex from student group by sex;
--按照年龄和性别组合分组统计并排序
select count(*),sex,age from student group by sex,age order by age;
--按照性别分组，并且是id>2的记录,最后按照性别排序
select count(*),sex from student where id>2 group by sex order by sex;
--查询id>2的数据，并完成运算后的结果进行分组排序
select count(*),(sex*id) new from student where id>2 group by sex * id order by sex * id;
--所有分组 group by all
--按照年龄分组，所有年龄
select count(*),age from student group by all age;
--分组过滤条件 having
select count(*),age from student group by age having age is not null;
--按照年龄和cid组合分组，过滤条件是cid>1的记录
select count(*),cid,sex from student group by cid,sex having cid>1;
--按照年龄分组，过滤条件是分组后的记录条数大于等于2
select count(*),age from student group by age having count(age)>=2;
--按照cid和性别组合分组，过滤条件是cid大于1，did的最大值大于2
select count(*),cid,sex from student group by cid,sex having cid>1 and max(cid)>2;

--嵌套子查询
select * from(select id,name from student where sex=1) t where t.id>2;
--查询班级信息，统计班级学生人数
select *,(select count(*) from student where cid=classes.id) as num from classes order by num;
--查询班级id大于2小于4的班级的学生信息
select * from student where cid in(select id from classes where id>2 and id<4);
--查询不是c3班的学生信息
select * from student where cid not in(select id from classes where name = 'c3');
--查询存在班级id为3的学生信息
select * from student where exists(select * from classes where id = student.cid and id =3);
--查询没有分配班级的学生信息
select * from student where not exists(select * from classes where id = student.cid);
--查询id为5的班级的学生中年龄大于id为3班级的学生年龄的学生信息
select * from student where cid=5 and age > all(select age from student where cid=3);
select * from student where cid=5 and age > any(select age from student where cid=3);
select * from student where cid=5 and age > some(select age from student where cid=3);

--聚合查询
--去掉重复数据 distinct
select distinct sex from student;
select count(sex),count(distinct sex) from student;
--汇总查询 compute compute by	???
--汇总 cube		???

--排序函数
-- row_number 根据排序子句给出递增连续序号(以下，按照名称排序顺序递增)
select s.id,s.name,cid,c.name,row_number() over(order by c.name) as number
	from student s,classes c where cid = c.id;
-- rank 根据排序子句给出递增序号，但是存在并列的数据会跳空
select id,name,cid,rank() over(order by cid) as rank from student;
select s.id,s.name,cid,c.name,rank() over(order by c.name) as rank
	from student s,classes c where cid=c.id;
-- dense_rank 根据排序子句给出递增序号，但是存在并列时不跳空
select s.id,s.name,cid,c.name,dense_rank() over(order by c.name) as dense
	from student s,classes c where cid = c.id;
-- partition by 分组子句  可完成对分组的数据进行增加排序
--按照班级名称分组，学生id排序
select s.id,s.name,cid,c.name,row_number() over(partition by c.name order by s.id) as rank
	from student s,classes c where cid = c.id;
select s.id,s.name,cid,c.name,rank() over(partition by c.name order by s.id) as rand
	from student s,classes c where cid = c.id;
select s.id,s.name,cid,c.name,dense_rank() over(partition by c.name order by s.id) as rand
	from student s,classes c where cid = c.id;
-- 平均排序函数 ntile  将要排序的数据进行平分，然后按照等分排序。ntile中的参数代表分成多少等分
select s.id,s.name,cid,c.name,ntile(5) over(order by c.name) as ntile
	from student s,classes c where cid = c.id;

--集合运算	操作两组查询结果进行交集、并集、差集运算
--并集不重复 union
select id,name from student where name like '%a%'
union
select id,name from student where id = 1;
--并集重复 union all
select * from student where name like '%a%'
union all
select * from student where id = 1;
--交集 intersect
select * from student where name like '%a%'
intersect
select * from student;
--差集 except (去掉相同部分)
select * from student where name like '%a%'
except
select * from student where name like '%ah%';