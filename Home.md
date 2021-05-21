接口设计

一、车

车辆查询接口
参数：车架号
返回：车辆实体属性。

车辆关联案件信息

参数: 车架号（根据车辆与案件关系查出所有案件号-》案件号查询所有案件信息）
返回：案件信息与车辆关系

车辆关联修理厂信息

参数: 车架号（根据车辆与修理厂关系查出所有修理厂编号-》 修理厂编号查询工厂信息）
返回：修理厂信息与车辆关系

车辆关联人员信息

参数: 车架号（根据车辆与人关系查出所有人编号-》查询人员信息）
返回：人员信息与车辆关系

二、修理厂

修理厂查询接口
参数：工厂编号
返回：工厂实体信息

修理厂关联车辆接口
参数：工厂编号（工厂编号与车辆关系查询车架号-》车辆）
返回：车辆信息与工厂关系

三、人员

查询接口
参数：证件号码
返回：人员信息

人与人关联查询接口
参数：证件号码（人与人关联关系-》关联人员）
返回：关联人信息与关联关系

人与修理厂关联查询接口
参数：证件号码（与修理厂关联关系-》修理厂）
返回：修理厂信息与关联关系


四、案件

查询接口
参数：案件号
返回：案件信息

案件与人关联查询接口
参数：案件号（案件人员关系-》相关人员）
返回：人员信息与人员案件关联关系



# 四、数据字典  

*  车子信息

 Name | Type | Nullable | Comments   
--- | --- | --- | --- 
labels |	arr        |N	| 标签	    
frameno |	String	   |N	| 车架号	   
licenseno |	String	   |N	| 车牌号  
 

* 工厂信息

 Name | Type | Nullable | Comments   
--- | --- | --- | --- 
 labels |	arr        |N	| 标签
 factorycode|	String	   |N	| 工厂编号（唯一）
 factoryname|	String	   |N	| 工厂名称
 factorykind|	String	   |N	| 工厂类型
 	 
* 人员信息

 Name | Type | Nullable | Comments   
--- | --- | --- | --- 
 labels |	arr        |N	| 标签
 name   |	String	   |N	| 姓名
 identifyid|	String	   |N	| 证件号码（唯一）

* 案件信息

 Name | Type | Nullable | Comments   
--- | --- | --- | --- 
 labels |	arr        |N	| 标签
 chgownerflag|	String	   |N	| 是否过户车
 damagedate|	String	   |N	| 出险时间
 reportphone|	String	   |N	| 电话号码
 buiscomcode|	String	   |N	| 机构
 reportdate|	String	   |N	| 报案时间
 settleamt|	String	   |N	| 已决金额
 loanflag|	String	   |N	| 是否贷款车
 registno|	String	   |N	| 报案号
 startdate|	String	   |N	| 保险起期
 acceptdate|	String	   |N	| 承保确认时间
 enddate|	String	   |N	| 保险止期
 damagename|	String	   |N	| 出险类型
 endcaseind|	String	   |N	| 是否结案
 typ3|          String	   |N	| 客户类别3
 applytype|	String	   |N	| 投保人类型
