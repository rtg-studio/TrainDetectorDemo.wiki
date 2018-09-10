# TrainDetector
## 初始化参数
- Trainer ： darknet.exe 或 darknet_no_gpu.exe 可执行文件路径
- NetCfg ：网络结构文件，一般为 yolov3.cfg 文件路径
- NetWeights ：网络权重文件，重新训练设置为 darknet53.conv.74 文件路径。若要继续上次训练则选择上次训练输出的 .weights 文件路径
- TrainDataPath ：训练集目录路径，该目录下应当包含所有训练图片和标注信息
- DataFilePath ：设置一个 .data 结尾的文件路径，程序将自动生成该文件
- Iteration ： 训练最大轮数，当训练轮数到达最大训练轮数时将自动停止训练程序

## 其他参数
- debug ： 设置为 true 将输出所有训练信息。 默认为 false 只将结果输出到 MsgQueue
- IsTraining ： 当前训练状态
- MsgQueue ： 用于输出训练结果，训练结果以 StepResult 结构体形式保存

## 内置结构体
### 训练配置文件 DataFile
- Classes ：目标分类的所有种类数，与下方 Names 文件中的行数相对应
- Train ： 设置一个 .txt 结尾的文件路径，程序将自动生成改文件
- Valid ：设置一个 .txt 结尾的文件路径，程序将自动生成改文件
- Names ：目标分类的名称列表文件，选择 .names 文件路径
- Backup ： 设置一个备份目录，训练结果将自动保存在该目录下

### 每轮训练结果 StepResult
- Iterations ： 当前批数
- AvgLoss ： 平均损失
- Rate ： 当前学习率
- Time ： 当前batch耗时
- images ： 总共训练图片数量

## 方法
### public void prepareData(DataFile dataFile) 
`必须首先调用该方法`。 生成训练所需的相关配置文件，具体路径为 DataFilePath，具体内容为 DataFile

### public void startTrain() 
开始训练，非阻塞

### public void stopProcess() 
当未达到最大训练轮数时，可调用此方法安全退出训练程序