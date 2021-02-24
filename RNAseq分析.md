## 安装软件
需要用到的软件：conda、fastq-dump、sratoolkit
##下载SRA文件
文献中Data availability模块找到accession code编号，在Bioproject搜索找到Accession编号，最后在ncbi网址https://trace.ncbi.nlm.nih.gov/Traces/study/ 中搜索找到的编号。找到目标后选择需要下载的文件选择进行下载。
方法一：可以选择将想要下载的文件导出至表格用wget下载。
方法二：安装sratoolkit后可以使用prefetch SRR号 进行下载。
## 质量控制
1. 将SRA文件转换为fastq文件。
命令：fastq-dump --gzip --split-3 -O ./fastq/ -A SRR.sra
-O指定输出路径
--gzip指定输出格式为gzip压缩格式
--split-3如果是双端测序数据，则输出两个文件，如果不是则只输出一个文件
2.  