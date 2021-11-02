[在线mysql 练习题](https://note.youdao.com/ynoteshare/index.html?id=45d4298f42397bd52ccf6fc716e27ee9&type=note&_time=1635726617583#/)

```sql
#7. 查询没有学全所有课程的同学的信息
select DISTINCT student.*
from
    (select student.SId,course.CId
     from student,course ) as t1 LEFT JOIN (SELECT sc.SId,sc.CId from sc)as t2 on t1.SId=t2.SId and t1.CId=t2.CId,student
where t2.SId is null
  and   t1.SId=student.SId;

#8. 查询至少有一门课与学号为" 01 "的同学所学相同的同学的信息

#8.1 “01” 学生的所有学习课程
select sc.CId
from sc
where sc.SId = 01;

#8.2 非“01” 学生的学习课程和 “01” 学生有相同的
select distinct  sc.SId
from sc
where  sc.CId in (select sc.CId
                  from sc
                  where sc.SId = 01)
       and sc.SId != 01;

#8.3 过滤出符合sid的学生信息

select student.*
from (select distinct  sc.SId
      from sc
      where  sc.CId in (select sc.CId
                        from sc
                        where sc.SId = 01)
        and sc.SId != 01) sid inner join  student
      on   sid.SId = student.SId;
#8 答案: sc 和 student 关联 ，过滤出sc 中符合条件的
select DISTINCT student.*
from  sc ,student
where sc.CId in (select CId from sc where sc.SId='01')
  and   sc.SId=student.SId;

#9 查询和" 01 "号的同学学习的课程完全相同的其他同学的信息
#   注意：=ALL(),只适用于 单个值  全等(全满足) 多个值。不适合 多 和 多的关系判断
#  思路，这是多匹配多筛选过程，即 其他人多课程和 01 人多课程匹配。 采用差集=全集-不匹配集合方法

#9.1 全集(所有人都匹配情况)
select SId,Scid
from student ,(select sc.CId as Scid from sc where sc.SId = 01) scid;

#9.1 全集(多对多) 和sc 表关联(多对多)
select q.*
from (select student.*,Scid
      from student ,(select sc.CId as Scid from sc where sc.SId = 01) scid) q
     left join sc
    on q.SId =sc.SId and q.scid = sc.CId
where q.SId != 01 # 过滤01 学生
group by q.SId
having sum(case when sc.SId is null then 1 else 0 end) = 0; # 组内没有null 的过滤
```