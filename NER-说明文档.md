## 前言

- 该工具包中，对 NER 模型的输入、输出数据做了规范范式，数据格式有两种，一种是易于理解的 ```entity``` 格式，另外一种是方面模型接收的 ```tag``` 格式，同时，模型一般接收的数据分为字符(char)级别和词汇(word)级别作为输入 token，样例如下：

```python
>>> # 字 token
>>> text = ['胡', '静', '静', '在', '水', '利', '局', '工', '作', '。']
>>> entity = [{'text': '胡静静', 'offset': [0, 3], 'type': 'Person'},
              {'text': '水利局', 'offset': [4, 7], 'type': 'Orgnization'}]
>>> tag = ['B-Person', 'I-Person', 'E-Person', 'O', 'B-Orgnization',
           'I-Orgnization', 'E-Orgnization', 'O', 'O', 'O']

>>> # 词 token
>>> text = ['胡静静', '在', '重庆', '水利局', '人事科', '工作', '。']
>>> entity = [{'text': '胡静静', 'offset': [0, 1], 'type': 'Person'},
              {'text': '水利局', 'offset': [2, 5], 'type': 'Orgnization'}]
>>> tag = ['S-Person', 'O', 'B-Orgnization', 'I-Orgnization', 'E-Orgnization', 'O', 'O']

```

- 本工具包中的所有 NER 数据处理均基于以上两种数据格式、两个 token 级别的转换。
- tag 标签的标注标准是 B(Begin)I(Inside)O(Others)E(End)S(Single) 格式。

------------------------

## entity 转 tag

#### entity2tag

给定文本以及其 entity，返回其对应的 tag 格式标签。

```python
>>> import jionlp as jio
>>> token_list = '胡静静在水利局工作。'  # 字级别
>>> token_list = ['胡', '静', '静', '在', '水', 
                  '利', '局', '工', '作', '。']  # 字或词级别
>>> ner_entities =                 
        [{'text': '胡静静', 'offset': [0, 3], 'type': 'Person'},
         {'text': '水利局', 'offset': [4, 7], 'type': 'Orgnization'}]
>>> print(jio.ner.entity2tag(token_list, ner_entities))

# ['B-Person', 'I-Person', 'E-Person', 'O', 'B-Orgnization',
#  'I-Orgnization', 'E-Orgnization', 'O', 'O', 'O']

```

- 不支持批量处理，仅支持单条数据处理。


------------------------

## tag 转 entity

#### tag2entity

给定文本以及其 tag，返回其对应的 entity 格式标签。

```python
>>> import jionlp as jio
>>> token_list = '胡静静在水利局工作。'  # 字级别
>>> token_list = ['胡', '静', '静', '在', '水', 
                  '利', '局', '工', '作', '。']  # 字或词级别
>>> tags = ['B-Person', 'I-Person', 'E-Person', 'O', 'B-Orgnization',
            'I-Orgnization', 'E-Orgnization', 'O', 'O', 'O']
>>> print(jio.ner.tag2entity(token_list, tags))
        
# [{'text': '胡静静', 'offset': [0, 3], 'type': 'Person'},
#  {'text': '水利局', 'offset': [4, 7], 'type': 'Orgnization'}]]

```

- 不支持批量处理，仅支持单条数据处理。
- 该步骤在实施时，一般在模型预测(predict、inference)阶段完成后，BIOES 标注标准下，实体的范式为 ```S|B(nI)E```，因此，必定会存在不满足范式的 tag，造成实体无法识别，因此，函数中提供了参数 ```verbose(bool)```，指示是否打印无法转为 entity 的 tag。


------------------------

## 字 token 转词 token

#### char2word

给定**字符**级别的 token 文本以及其 entity，返回其对应的**词汇**级别的 entity。

```python
>>> import jionlp as jio
>>> char_token_list = '胡静静喜欢江西红叶建筑公司'  # 字级别
>>> char_token_list = [
        '胡', '静', '静', '喜', '欢', '江', '西',
        '红', '叶', '建', '筑', '公', '司']  # 字或词级别
>>> char_entity_list = [
        {'text': '胡静静', 'offset': [0, 3], 'type': 'Person'},
        {'text': '江西红叶建筑公司', 'offset': [5, 13], 'type': 'Company'}]
>>> word_token_list = ['胡静静', '喜欢', '江西', '红叶', '建筑', '公司']
>>> print(jio.ner.char2word(char_entity_list, word_token_list))

# [{'text': '胡静静', 'offset': [0, 1], 'type': 'Person'},
#  {'text': '江西红叶建筑公司', 'offset': [2, 6], 'type': 'Company'}]

```

- 不支持批量处理，仅支持单条数据处理。
- 所有转换在 entity 格式基础上。
- 由于分词器的词汇边界可能和标注实体的边界不一致造成偏差，会导致一部分实体无法转换为词级别，称为**分词偏差**。因此，提供参数 ```verbose(bool)``` 打印无法转换的实体。
- 分词偏差，根据经验，jieba 分词器错误率在 4.62%，而 pkuseg 分词器错误率在 3.44%。


------------------------

## 词 token 转字 token

#### word2char

给定**词汇**级别的 token 文本以及其 entity，返回其对应的**字符**级别的 entity。

```python
>>> import jionlp as jio
>>> word_entity_list = [
        {'type': 'Person', 'offset': [0, 1], 'text': '胡静静'},
        {'type': 'Company', 'offset': [2, 6], 'text': '江西红叶建筑公司'}]
>>> word_token_list = ['胡静静', '喜欢', '江西', '红叶', '建筑', '公司']
>>> print(jio.ner.word2char(word_entity_list, word_token_list))

# [{'text': '胡静静', 'offset': [0, 3], 'type': 'Person'},
#  {'text': '江西红叶建筑公司', 'offset': [5, 13], 'type': 'Company'}]

```

- 不支持批量处理，仅支持单条数据处理。
- 所有转换在 entity 格式基础上。

------------------------

## 基于词典 NER

#### LexiconNER

给定各个类别的实体数据，采用基于 Trie 树的前向最大匹配方法，匹配找出文本中的实体。

```python
>>> import jionlp as jio
>>> entity_dicts = {
        'Person': ['张大山', '岳灵珊', '岳不群'],
        'Organization': ['成都市第一人民医院', '四川省水利局']}
>>> lexicon_ner = jio.ner.LexiconNER(entity_dicts)
>>> text = '岳灵珊在四川省水利局上班。'
>>> result = lexicon_ner(text)
>>> print(result)

# [{'type': 'Person', 'text': '岳灵珊', 'offset': [0, 3]},
#  {'type': 'Organization', 'text': '四川省水利局', 'offset': [4, 10]}]

```

- 实体词典如上 ```entity_dicts``` 所示。
- 所有匹配找出的实体均为 entity 格式。


