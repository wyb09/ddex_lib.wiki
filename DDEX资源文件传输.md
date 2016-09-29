# 简介
当发行方需要向分发商发行歌曲时，需要双方进行事先约定后，遵守DDEX标准进行资源文件以及数据交换。而在DDEX标准中，支持两种信息交换协议：SFTP以及Web Service Exchange。

##SFTP
以FTP的方式传输资源文件，可以采取单独发行方和批量发行方式。发行方提供元数据和资源文件（单个和批量的xml文件格式不同，资源文件编排格式大致相同）给分发商，双方或第三方平台均需要提供SFTP服务器，或者以发行人寄送硬盘的方式保证数据的传递。

### 单独发行
Release by Release Profile，一次发行单个release。

### 批量发行
Batch Profile，一次发行多个release。