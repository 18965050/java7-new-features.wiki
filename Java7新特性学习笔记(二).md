## 文件系统

### Path
JDK7 提供java.nio.file.Path接口用于方便文件或目录操作

### 使用Path.normalize()规范文件路径
比如 /root/../home/INS/./command这种路径

### 使用Path.resolve()合并文件路径
比如一个是根路径 /root, 另一个是部分路径 /.ssh/config

### 使用Path.relativize()计算两个路径的相对路径


### 使用Path.compareTO()或Files.isSameFile()来判断两个文件是否为同一个文件

### 使用Files.isSymbolicLink()判断是否为符号链接

### 通过Files.probeContentType()探测文件内容类型

### 通过Files.getAttribute()获取文件属性

### 通过Files.readAttributes()获取文件属性集合

### 通过FileSystem.supportedFileAttributeViews()获取文件系统支持的属性视图

### FileSystem和FileStore
FileSystem对应整个文件系统. FileStore对应每个挂载的磁盘分区. window中可能有多个, Linux指的是挂载的磁盘

### 使用SimpleFileVisitor遍历目录

### 使用Files.newDirectoryStream()来过滤目录

### 通过实现DirectoryStream.Filter接口来过滤目录

### 使用WatchService和WatchEvent实现FileSystem变化监听

