As the experiment shows , we got about 96% accuracy which is less than 97% of LTP POSTAGER in the same dataset . Something need to be done for improving the accuracy , or this repository may be doesn't make sense .

Following @OnePlus , a series of action will be done .

###More epoch and more frequently validation [done]

30 epoch has been demonstrated and validate at every 50K samples . 
    
After the start of several epoches , As the increasing of training epoch , training accuracy increase slowly at level 98% , and end with 98.87% at the last epoch . But validation result seems not always keep slight improving . It get the best result **96.33%** between epoch 13 and 14 . After that , it slowly decreasing and keep around 96.1% . We saved the best model , and get 96.33% at test .

**As the result , it seems that it is the limit of our model or corpus processing , instead of times of training iterating .**

**update**

The LTP got <del>97+%</del> (after fix the gold corpus subtle bug , LTP got nearly 98% accuracy )at validation and test on the *PKU* dataset , instead of *PKU-WEIBO* joint dataset . So result should be updated .

**results in table**

```
Bellow result is out of date ! keep it for temporal . 
|training acc\*| best devel(@pku-weibo)\*|test(@pku-weibo)|devel(@pku) |test(@pku)|devel(@weibo)|test(@weibo) | 
|------------|-----------------------|----------------|------------|----------|-------------|-------------|
| 98.87%     | 96.33%                | 96.33%         |  97.9456 % | 97.9853 % |93.1476 %   | 93.3387 %   |
```
The accuracy is remarked at fixed gold data .(following result are all based on the fixed data )

|dataset          | LTP accuracy | trans_number + pre_tag |
|-----------------|--------------|------------------------|
|pku-weibo-train  | -            |98.87%                |
|pku-weibo-holdout| 96.5185%     |96.3366 % ↓             |
|pku-weibo-test   | 96.5050%     |96.3295 % ↓             |
|pku-holdout      | 98.0078%     |97.9482 % ↓             |
|pku-test         | 97.9956%     |97.9871 % ↓             |
|weibo-holdout    | 93.5718%     |93.1476 % ↓             |
|weibo-test       | 93.8154%     |93.3387 % ↓             |

> training acc \:  it is the result of the last epoch

> best devel \: we save the model which get the best accuracy at developing dataset . The all following result is based on the model .
  
###Statistic incorrect tags' info[done]

using Chinese to make it clearly .

之前查看了从训练集构建的字典，发现在外部Embedding中找不到的词大多是数字（全角）、人名(*具体比例*没有统计)，因此猜测效果不佳会不会与此有关。因为看到在想过论文(Collober,2011)有将连续数字转为数字的操作，因此怀疑这步没有做会不会带来效果的降低。

怀着此疑问在devel过程中将预测出错的Tag的相关词信息都打印了出来。查看了6307个错误tag中的前5%，发现错误结果的分布与预期并不相符。

1. 的确有因为没有将数字泛化带来的错误，但很少
    
    如，在同一个句子中，"1:10"因为在字典中存在而被正确标记为m(量词)，但是"1:20"因为不在字典中而被记为UNK，被标记为v(动词)。

    此外，如果一个数字的词语被识别为UNK，即使自己不分错，但是经过LSTM，也有可能对其他结果造成潜在影响。

    因此，做 `将连续数字变为特定字符`的操作对效果提升或许是有帮助的。

2. 极少量gold词性存在疑问
    
    如：`俄_j    纪念_v  普希金_nh   **诞辰_v**  一百九十九_m    周年_q`

    `江泽民_nh   、_wp   李鹏_nh 、_wp   朱镕基_nh   、_wp   李瑞环_nh   、_wp   李岚清_nh   等_u    中央_n  **领导_v**  同志_n  走_v    上_v    主席台_n`

    `大港_n  公司_n  装卸_v  四_m    队_q    队长_n  **逄_ni**   新学_nh 说_v ` （ni表示机构类名词；这里应该首先是分词错误）
    
3. 大多数是`多词性词语`词性标注错误

    如：`和`的c和p词性(连词和介词) ， `经过`的p与v词性，`与`的p与c词性，`就`的d与c词性
        
    这似乎还是说明目前的模型表达能力还是有不足。

综上，在粗略观察错误Tag结果后，接下来就需要做：
    
1. 读输入时，将连续数字串转为特定字符(Transform continues digits to specified character in reading words)
     
2. 增强模型表达能力(Enhance model expression ability)
     
        按照师兄的指导，目前主要想将前一个的Tag输出加入到当前Tag的预测中，这样一定程度上考虑了Tag间的转移。

###corpus processing or feature engineering[DOING]

####1.Translate continues number to specific character

When reading tokens , we translate continues numbers to specific characters(##) , as (Collebert,2011) did ;

Also adding prevois tag information(as described at following) , The result seems not bad \:

|dataset          | LTP accuracy | trans_number + pre_tag |
|-----------------|--------------|------------------------|
|pku-weibo-train  | -            |98.4776%                |
|pku-weibo-holdout| 96.5185%     |96.4691 % ↓             |
|pku-weibo-test   | 96.5050%     |96.3994 % ↓             |
|pku-holdout      | 98.0078%     |98.1031 % ↑             |
|pku-test         | 97.9956%     |98.0442 % ↑             |
|weibo-holdout    | 93.5718%     |93.4316 % ↓             |
|weibo-test       | 93.8154%     |93.2359 % ↓             |

It seems indicated that , for weibo , we may need some more feature engineering .

###Check current Model[TODO]
    
\-noise processing

\+dropout    

###update model[doing]

####1.issues \#7 ， model 2 (加入前一个Tag的信息)

目前在训练时上一个TAG完全使用Gold。最大迭代轮次10轮。TAG的Embedding维度设置为5。

最后一次迭代 `training accuracy = 98.29%` , 在迭代过程中最好的devel效果为`best devel acc = 96.34%` , 使用此时的模型得到测试集上的结果：` test acc = 96.31%`

**效果与不加前一个tag信息相比并没有提升**。

目前测试将Embedding维度设置为7后效果是否有提升；

将TAG的Embedding设置为7维后，发现在10轮迭代中，最大的devel结果为`best devel acc = 96.26%` , 使用此时的模型得到的测试集上的结果为：` test acc = 96.28` , 速度在14k/s tokens(比LTP低了10倍)

看出将维度增大后在不改变迭代轮次的情况下效果出现了轻微的下降！ 猜测增大维度后需要更多的迭代轮次去学习。考虑到性能问题，更大的TAG Embedding维度是没有必要的。

在修改速度度量后，设置Tag Embedding 维度为5，最大迭代轮次为15 ， 得到以下结果：

|dataset          | LTP accuracy | pre_tag                |
|-----------------|--------------|------------------------|
|pku-weibo-train  | -            |98.4855%                |
|pku-weibo-holdout| 96.5185%     |96.2750 % ↓             |
|pku-weibo-test   | 96.5050%     |96.2261 % ↓             |
|pku-holdout      | 98.0078%     |97.9798 % ↓             |
|pku-test         | 97.9956%     |98.0088 % ↑             |
|weibo-holdout    | 93.5718%     |92.9018 % ↓             |
|weibo-test       | 93.8154%     |93.0096 % ↓             |

###改变低频词训练逻辑

之前在训练时，UNK是不能被训练的（因为UNK在training data中是肯定不会出现的！）。这里为了训练UNK，将训练集中低频词以一定的概率替换为UNK来训练。

这里，将替换低频词的阈值设定为1（在训练集中仅出现一次），将替换概率设置为0.2 . (即 `freq <= 1 && rand_prob <= 0.2` 时做替换。)

> \+ Trans_number , \+ pre_tag

|dataset          | LTP accuracy | trans_number + pre_tag + UNK_replace |
|-----------------|--------------|------------------------|
|pku-weibo-train  | -            |98.1760%                |
|pku-weibo-holdout| 96.5185%     |96.3808 % ↓             |
|pku-weibo-test   | 96.5050%     |96.3482 % ↓             |
|pku-holdout      | 98.0078%     |98.0042 % ↓             |
|pku-test         | 97.9956%     |98.0202 % ↑             |
|weibo-holdout    | 93.5718%     |93.1684 % ↓             |
|weibo-test       | 93.8154%     |93.3315 % ↓             |

加入此种策略后在此参数设置下相比不加UNK_replace大部分结果略有下降（在weibo_test下有轻微提高）。主要还是微博语料上做得不如LTP，需要尽可能详细分析一下错误信息。