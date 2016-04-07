We using LTP postagger result as the baseline .

###Acuracy

|dataset          | accuracy | sentence number|tokens number|time cost(s) |
|-----------------|----------|----------------|-------------|--------------|
|pku-weibo-holdout| 96.5232% |    8,000       |   172,054   |7.6078        |
|pku-weibo-test   | 96.5075% |  12,500        |-            |12.2051       |
|pku-holdout      | 98.0148% |    5,000       |   114,293   |5.2861        |
|pku-test         | 97.9996% |    7,500       |-            |7.94973       |
|weibo-holdout    | 93.5718% |    3,000       | 57,761      |2.7445        |
|weibo-test       | 93.8154% |    5,000       |-            |4.46433       |

> using the existed LTP model while evaluation on the fixed gold data .

###Speed

速度：106.14k/s

> according to [offical report](http://www.ltp-cloud.com/intro/#pos)

###Error stat

####PKU-holdout

top 10 tags pair ( ture_tag => predict_tag )for predicting error 

```XML
v=>n    314 
n=>v    219 
v=>p    122 
v=>a    115 
p=>v    95  
a=>v    76  
d=>c    57  
c=>p    56  
p=>c    56  
n=>a    55 
``` 

top 10 words for most freqently predict error 

```XML
与  38
为  35
在  33
又  30
多  26
到  24
将  23
由于    21
以  19
作为    19
```

top 10 words and tags pair(word:true_tag => predict_tag) for predicting error

```XML
在:v=>p 21
与:p=>c 20
为:v=>p 20
又:d=>c 20
到:p=>v 19
由于:c=>p   17
与:c=>p 16
为:p=>v 15
以:p=>c 13
和:p=>c 13
```

###WEIBO-HOLDOUT


top 10 tags pair ( ture_tag => predict_tag )for predicting error 

```XML
n=>v    826 
v=>n    247 
d=>a    220 
n=>a    180 
nz=>n   95  
v=>a    87  
a=>v    77  
nh=>n   72  
a=>n    71  
d=>v    71  
```

top 10 words for most freqently predict error 

```XML
生活    31
因为    23
哦  22
工作    22
多  21
给  21
在  19
好  17
成功    16
为  16
与  16
```

top 10 words and tags pair(word:true_tag => predict_tag) for predicting error

```XML
生活:n=>v   30
工作:n=>v   22
因为:c=>p   18
哦:e=>u 14
为:v=>p 13
给:v=>p 12
爱:n=>v 12
用:v=>p 10
评论:n=>v   10
好:d=>a 9
正式:d=>a   9
给:p=>v 9
服务:n=>v   9
```

###PKU-WEIBO-holdout (merging)

top 10 tags pair ( ture_tag => predict_tag )for predicting error 

```XML
n=>v    1045
v=>n    561 
n=>a    235 
d=>a    234 
v=>a    202 
v=>p    191 
a=>v    153 
p=>v    135 
a=>n    122 
d=>v    116 
```

top 10 words for most freqently predict error 

```XML
与  54
在  52
为  51
多  47
给  39
因为    37
又  37
将  34
到  33
生活    31
```

top 10 words and tags pair(word:true_tag => predict_tag) for predicting error

```XML
为:v=>p 33
生活:n=>v   30
与:p=>c 28
因为:c=>p   28
又:d=>c 27
在:v=>p 24
工作:n=>v   24
与:c=>p 23
给:v=>p 22
到:p=>v 22
```