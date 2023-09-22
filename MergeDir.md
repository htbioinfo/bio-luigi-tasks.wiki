## 简介
合并一个文件夹下的所有文件到一个文件，有两种：

（1）MergeDir：不管文件类型，直接合并到一个文件中

（2）MergeCompressedFastqDir：合并gzip压缩的fastq文件到一个文件中

## 安装

```shell
pip install bio-luigi-tasks[merge-dir]
```

## 使用

```python
from bio_luigi_tasks import MergeDir, MergeCompressedFastqDir


MergeDir(dir='some-dir', file='some-file').run()
MergeCompressedFastqDir(dir='some-dir', file='some-file').run()
```