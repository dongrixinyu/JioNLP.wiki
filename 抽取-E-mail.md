## 抽取 E-mail

抽取文本中的 E-mail 信息，并返回其在文本中的位置，以及所属域名。

```
>>> import jionlp as jio
>>> text = '请发简历至dongyu@163.com。' 
>>> emails = jio.extract_email(text, detail=True))
# [{'text': 'dongyu@163.com', 
    'offset': [6, 18], 
    'domain_name': '163'}, 
   {'text': '52257246@qq.com', 
    'offset': [23, 36], 
    'domain_name': 'qq'}]

```








