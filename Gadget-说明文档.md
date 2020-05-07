## 去除停用词

#### remove_stopwords

给定一串经过分词后的词汇组成的 list，去除其中的停用词。

```
>>> import jieba
>>> import jionlp as jio
>>> text = '《新华词典》，是一部以语文为主兼收百科的中型词典，适合中学师生及中等以上文化程度的读者使用。'
>>> text_segs = jieba.cut(text)
>>> res = jio.remove_stopwords(text_segs)
>>> print(res)

# ['新华', '词典', '一', '部', '语文', '主', '兼', '收', '百科', '中型',
#  '词典', '适合', '中学', '师', '生', '文化', '程度', '读者', '使用']
```
- 词典使用 [新华词典](https://github.com/pwxcoo/chinese-xinhua) 项目中的若干词典综合而成。
- 若须调整词典，需要进入工具包的 ```jionlp/dictionary/stopwords.txt``` 文件直接修改。

----------

## 文本分句

#### split_sentence

给定一段文本，按照标点对其做分句。
```
>>> import jionlp as jio
>>> text = '他说：“中华古汉语，泱泱大国，历史传承的瑰宝。。。”'
>>> res = jio.split_sentence(text, criterion='fine')
>>> print(res)

# ['他说：', '“中华古汉语，', '泱泱大国，', '历史传承的瑰宝。。。”']
```

- 参数 criterion 分为 ```coarse```粗粒度 和 ```fine```细粒度 两种。
    - 粗粒度按照```。！？“”```等来确定
    - 细粒度按照```。！？，：；、“”‘’``` 等来确定
- 引号的处理依照与前后文本结合紧密度来确定。

-----------

## 地址解析

#### parse_location

给定一个（地址）字符串，识别其中的**省、市、县三级地名**。

```
# 例 1
>>> import jionlp as jio
>>> text = '武侯区红牌楼街19号红星大厦9楼2号'
>>> res = jio.parse_location(text)
>>> print(res)

# {'province': '四川省',
#  'city': '成都市',
#  'county': '武侯区',
#  'detail': '红牌楼街19号红星大厦9楼2号',
#  'full_location': '四川省成都市武侯区红牌楼街19号红星大厦9楼2号',
#  'orig_location': '武侯区红牌楼街19号红星大厦9楼2号'}

# 例 2
>>> text = '四川金阳2019年易地扶贫搬迁工程'
>>> res = jio.parse_location(text)
>>> print(res)

# {'province': '四川省', 
#  'city': '凉山彝族自治州', 
#  'county': '金阳县', 
#  'detail': '2019年易地扶贫搬迁工程', 
#  'full_location': '四川省凉山彝族自治州金阳县2019年易地扶贫搬迁工程', 
#  'orig_location': '四川金阳2019年易地扶贫搬迁工程'}

```

- 若字符串中缺少省市信息，可依据词典做自动补全，如上例1中，根据“武侯区” 补全 “四川、成都”。
- 若字符串中仅有 “高新区”，无法做补全，则按原样返回结果。
- 字符串不局限于地址，如上例2，若不包含任何地址，则返回为空。
- 若地址名仅仅为简称，如上例2，会自动补全。
- 词典位置：```jionlp/dictionary/china_location.txt```，该词典从 [2020年中国行政区划](http://www.mca.gov.cn/article/sj/xzqh/2020/2020/202003061536.html)得到
- 若地址中涉及多个省市县，则以最靠前的地址为准，仅匹配一个。
- 该词典仅返回省、市、县三级，未包含镇（街道、镇、乡），社区（社区、村）级，后续考虑利用[2019年国家统计局行政区划](http://www.stats.gov.cn/tjsj/tjbz/tjyqhdmhcxhfdm/2019)制作。

--------------

## 身份证号码解析

#### parse_id_card

给定一个身份证号码，解析其对应的**省、市、县、出生年月、性别、校验码**

```
>>> text = '52010320171109002X'
>>> res = jio.parse_id_card(text)
>>> print(res)

# {'province': '贵州省',
#  'city': '贵阳市',
#  'county': '云岩区',
#  'birth_year': '2017',
#  'birth_month': '11',
#  'birth_day': '09',
#  'gender': '女',
#  'check_code': 'x'}

```

- 若给定字符串不是身份证号，返回为 None
- 某些行政区划码已被撤销，如 140402（原山西省长治市城区），但仍有此类身份证号，此时仅能解析部分（山西省长治市）


----------

## 繁体转简体字

#### tra2sim

给定一段文本，将其中的繁体字转换为简体字，提供```char``` 和 ```word```两种模式，区别如下：
```
>>> import jionlp as jio
>>> text = '今天天氣好晴朗，想喫速食麵。妳還在工作嗎？在太空梭上工作嗎？'
>>> res1 = jio.tra2sim(text, mode='char')
>>> res2 = jio.tra2sim(text, mode='word')
>>> print(res1)
>>> print(res2)

# 今天天气好晴朗，想吃速食面。你还在工作吗？在太空梭上工作吗？
# 今天天气好晴朗，想吃方便面。你还在工作吗？在航天飞机上工作吗？
```

- ```char``` 模式是按照字符逐个替换为简体字
- ```word``` 模式是将港台地区的词汇表述习惯，替换为符合大陆表述习惯的相应词汇
- 采用前向最大匹配的方式执行

----------

## 简体转繁体字

#### sim2tra

给定一段文本，将其中的简体字转换为繁体字，提供```char``` 和 ```word```两种模式，区别如下：
```
>>> import jionlp as jio
>>> text = '今天天气好晴朗，想吃方便面。你还在工作吗？在航天飞机上工作吗？'
>>> res1 = jio.sim2tra(text, mode='char')
>>> res2 = jio.sim2tra(text, mode='word')
>>> print(res1)
>>> print(res2)

# 今天天氣好晴朗，想喫方便面。妳還在工作嗎？在航天飛機上工作嗎？
# 今天天氣好晴朗，想喫速食麵。妳還在工作嗎？在太空梭上工作嗎？
```

- ```char``` 模式是按照字符逐个替换为繁体字
- ```word``` 模式是将大陆的词汇表述习惯，替换为符合港台表述习惯的相应词汇
- 采用前向最大匹配的方式执行



