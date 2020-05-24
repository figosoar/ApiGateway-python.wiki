Welcome to the ApiGateway-python wiki!


===================  git  =======================

tf@tf:~/Downloads/ApiGateway-python$ git add .

tf@tf:~/Downloads/ApiGateway-python$ git commit -m "first commit test"

tf@tf:~/Downloads/ApiGateway-python$ git remote add orgin git@github.com:figosoar/ApiGateway.git

tf@tf:~/Downloads/ApiGateway-python$ git push origin master


============= Virtualenv ==================

sudo pip install --upgrade virtualenv
virtualenv -p python3 MYVENV  #到有权限的目录下 我是到家目录下
source MYVENV/bin/activate

=============  'Access-Control-Allow-Origin' header =========
No 'Access-Control-Allow-Origin' header is present on the requested resource.

from flask import make_response
response = make_response(jsonify({'results':json_data}))
    response.headers['Access-Control-Allow-Origin']='*'
    return response
================= Python sql语句含中文 Linux环境报错 ============

python3 UnicodeEncodeError错误，cx_oracle模块执行sql报错：UnicodeEncodeError: 'ascii' codec can't encode characters in position

import os
os.environ['NLS_LANG'] = 'SIMPLIFIED CHINESE_CHINA.UTF8'
https://www.cnblogs.com/by1994/p/11612339.html

=================== python XML =========================

PYTHON XML解析-DOM方式
https://www.jianshu.com/p/158c738e8a27

https://blog.csdn.net/Tcorpion/article/details/75247168
Python中dom写xml，含属性设置

https://blog.csdn.net/kongsuhongbaby/article/details/84869838
python3基础：操作xml

https://www.cnblogs.com/wcwnina/p/7222180.html
Python minidom模块(DOM写入和解析XML)


==================== requests.post  ======================
    rqs_headers = {}
    #headers = {"Content-Type": "application/json"}
    rqs_headers={'Content-Type': 'application/json; charset=utf-8'}
    requrl ='http://127.0.0.1:5000/mes/api/v1.0/packinf'

    #new_packinf = {'blcode':'0797184477','packid':'101PB5565556554620777','createtime':'2020-04-22 09:16:44','createuser':'fei77'}
    new_packinf = {"blcode": "0797184422", "packid": "101PB5565556554620222", "createtime": "2020-04-22 09:16:22", "createuser": "fei22"}

    test_data = json.dumps(new_packinf)
    print(requrl)
    print(test_data)
    response = requests.post(url=requrl, headers=rqs_headers, data=test_data)
    print(response.json())
    return response.json()

=========== python模块requests返回值用json（）["h"][key]可以取出下面的value ==================

for i in packageList:
    for j in i["moduleList"]
        for k in j["cellList"]

    print(packageList)
    print("--------------------------------------")
    print(packageList[0])
    print("=====================================")
    print(packageList[0]["moduleList"])    //moduleList 是数组
    print("==============================")
    print(packageList[0]["moduleList"][0])
    print("==============================")
    print(packageList[0]["moduleList"][0]['moduleCode']) //moduleCode 是字典名称
    print("==============================")
    print(packageList[0]["moduleList"][0]["cellList"])   //cellList 是数组
    print("==============================")
    print(packageList[0]["moduleList"][0]["cellList"][0])
    print("==============================")
    print(packageList[0]["moduleList"][0]["cellList"][0]['cellCode'])  ////cellCode 是字典名称

==============  db   ================

ORA-00911：invalid character
分号；解析错误

insert into tablefortest(a,b)values(1,2) ,(3,4) ,(5,6)

mysql增删改操作时是否需要commit，取决于存储引擎，

如果是不支持事务的引擎，如myisam，则是否commit都没有效的。

如果是支持事务的引擎，如innodb，则得知道你事物支持是否自动提交事务（即commit）

看自己的数据库是否是自动commit，可以使用mysql> show variables like '%autocommit%';来进行查看，如果是OFF即不自动commit，需要手动commit操作（命令行可以直接“commit；“命令），否则是自动commit。

===============  Create Web Apps on Serveral Platforms =====

https://docs.microsoft.com/en-us/learn/modules/host-a-web-app-with-azure-app-service/4-exercise-implement-a-web-application?pivots=python

==========================================

Fisher Paykel healthcare
rXBZ59EMVqBFamp