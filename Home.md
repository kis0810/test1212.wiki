# 1.1目的  
该文档是关于用户对教务管理系统的功能和性能的要求，重点描述了教务管理系统的设计需求，将作为对该工具在概要设计阶段的设计输入。\
本文档的预期读者是:\
  设计人员  \
  开发人员  \
  项目管理人员  \
  测试人员  \
  用户\
#1.2范围  \
该文档是借助于当前系统的逻辑模型导出目标系统的逻辑模型，解决整个项目系统的“做什么”的问题。在这里，对于开发技术并没有涉及，而主要是通过建立模型的方式来描述用户的需求，为客户、用户、开发方等不同参与方提供一个交流的渠道。  \
# 1.3缩写说明  \
cno	cname	description	college		status	 \		
课程号	课程名	课程描述	开课学院	课程状态（未审核/审核)   \
semester	cno	tno	capacity    classroom	start_week  \
学期		课程号	教师工号	课程容量	    教室编号	教学起始周  	\
end_week	teach_time  \
教学结束周	上课时间（1-3）  \
sno	sname	sex	major	klass	come_year	grade	  \
学号	姓名	性别	专业	班级	入学年份	        年级*  \

semester	sno	cno	tno		grade	  		\
学期		学号	课程号	任课教师工号	课程成绩  \
start_year	end_year	semester\
起始学年	        终止学年	        学期号  \

# 1.4术语定义  
排课子系统： ClassScheduling  \

选课子系统：SelectCourse  \

毕业设计子系统： GraduationProject  \

成绩管理子系统： GradeManagement  \

后台管理系统：BackstageManagement  \
# 1.5引用标准  
无  \
# 1.6参考资料  
无  \
# 1.7版本更新信息  
本文档的更新记录如表A-1。  \
表A-1 版本更新记录  \
修改编号	修改日期	修改后版本	修改位置	修改内容概述  \
001	2019.4.7	0.1	全部	初始发布版本	\  			
002				  \
003				  \
004				  \
005				  \
