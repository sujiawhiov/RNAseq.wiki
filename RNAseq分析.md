## 安装软件
需要用到的软件：conda、fastq-dump、sratoolkit
## 下载SRA文件
文献中Data availability模块找到accession code编号，在Bioproject搜索找到Accession编号，最后在ncbi网址https://trace.ncbi.nlm.nih.gov/Traces/study/ 中搜索找到的编号。找到目标后选择需要下载的文件选择进行下载。
方法一：可以选择将想要下载的文件导出至表格用wget下载。
方法二：安装sratoolkit后可以使用prefetch SRR号 进行下载。
## 质量控制
1. 将SRA文件转换为fastq文件。
命令：`fastq-dump --gzip --split-3 -O ./fastq/ -A SRR.sra`
* -O指定输出路径
* --gzip指定输出格式为gzip压缩格式
* --split-3如果是双端测序数据，则输出两个文件，如果不是则只输出一个文件
2.  使用fastqc分析解压缩的fastq文件
`fastqc SRR3589956_1.fastq.gz`打开html就可以直接查看。
* -t 线程
* -c: 测序中可能会有污染， 比如说混入其他物种
* -a: 接头
3. MultiQC是一个基于Python的模块, 用于整合其它软件的报告结果。
`multiqc ./`也会生成一个html。具体详细教程可见：https://blog.csdn.net/ada0915/article/details/77201871
## 序列比对
### 建立index
使用wget下载，下载完成后`tar -zxvf`解压。
