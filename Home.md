Welcome to the ApiGateway-python wiki!


===================  git  =======================

tf@tf:~/Downloads/ApiGateway-python$ git add .

tf@tf:~/Downloads/ApiGateway-python$ git commit -m "first commit test"

tf@tf:~/Downloads/ApiGateway-python$ git remote add orgin git@github.com:figosoar/ApiGateway.git

tf@tf:~/Downloads/ApiGateway-python$ git push origin master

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

============================================
=====  Create Web Apps on Serveral Platforms =====
https://docs.microsoft.com/en-us/learn/modules/host-a-web-app-with-azure-app-service/4-exercise-implement-a-web-application?pivots=python

==========================================

Fisher Paykel healthcare
rXBZ59EMVqBFamp