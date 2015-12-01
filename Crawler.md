#爬虫模块设计

## 模块描述
    利用Nutch,从各大电商、论坛爬取手机相关的信息，例如：标题、品牌、型号、容量、屏幕尺寸、
评论数、评论详情等。供后续模块分析。
## 运行环境
    1、Hadoop2.6.0。 
    2、Apache-Gora0.5。
    3、MongoDB2.6。
    4、Nutch2.3
## 主要功能
	1、Inject
		将种子URls注入crawldb。
	2、Generate
		创建抓取列表，存放于segments目录下，以时间为文件夹名称。
	3、Fetch
		将页面内容抓取下来，存于segment目录下。
	4、Parse
		将fetch得到的页面解析为text和data，存于segments目录下。
	5、DbUpdate
		更新了crawldb数据库：新增Urls，更新现有urls的状态，为下一轮抓取做准备。
## 逻辑图
![](https://github.com/ZhangRuige/easyDataInsightV1.0/blob/master/NLP/code/edi_nlp_common/images/%E7%88%AC%E8%99%AB%E9%80%BB%E8%BE%91%E7%BB%93%E6%9E%84%E5%9B%BE.jpg)