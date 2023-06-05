arrow:定义了一种在内存中表示tabular data的格式,将数据以列的方式再内存中表示，进行向量化计算，能发充分利用cpu.
arrow 的数据格式（数据表中的一列可以看作一个arrow buffer ）
Int32Array[1, null, 2, 4, 8] 的buffer结构：
* Length: 5, Null count: 1
* Validity bitmap buffer:

  |Byte 0 (validity bitmap) | Bytes 1-63            |
  |-------------------------|-----------------------|
  | 00011101                | 0 (padding)           |

* Value Buffer:

  |Bytes 0-3   | Bytes 4-7   | Bytes 8-11  | Bytes 12-15 | Bytes 16-19 | Bytes 20-63 |
  |------------|-------------|-------------|-------------|-------------|-------------|
  | 1          | unspecified | 2           | 4           | 8           | unspecified |


# Arrow API的几个方面：
## Arrow Schema：定义和描述Arrow格式中的数据类型和结构。
## Arrow Array：表示和存储在Arrow格式中的数据，可以是标量、向量或表格数据。
## Arrow RecordBatch：将一组相关数组打包到一个逻辑记录批次中。
## Arrow Stream：表示流式数据结构的协议和工具，在网络上传输连续的RecordBatch。
## Arrow Format：定义了Arrow二进制和JSON格式的规范。
## Arrow C++ Library：提供C++实现的Arrow API，支持跨平台和多语言调用。
## Arrow Python Library：提供Python实现的Arrow API，支持使用Pandas和NumPy操作Arrow格式数据。
## Arrow Java Library：提供Java实现的Arrow API，与Apache Spark和Flink等大数据框架集成良好。

## Arrow Schema定义和描述了Arrow格式中的数据类型和结构。它定义了数据集合的元数据，包括每个字段的名称、类型、长度和其他属性。Arrow Schema中的每个字段都有一个单独的数据类型，如布尔型、整型、浮点型、字符串型等，还可以使用嵌套结构定义更复杂的数据类型，例如列表、映射和结构。

## Arrow Array 用于表示和存储在 Arrow 格式中的数据，可以是标量、向量或表格数据。Array 是一个顺序存储容器，其中包含相同类型的数据值列表，并且可以使用各种方式来实现其内部存储结构，例如连续数组、稀疏数组、位图等。Arrow Array 中的元素可以是各种类型的标量（如 bool、int8、float32、string）或者复合结构（如 List、Struct 和 Union）。如果元素是标量类型，则该 Array 将采用块压缩的形式进行存储，在只有一列数据的情况下，每个元素都会连续存储在一个内存块中。如果元素是复合类型，则每个元素都有子元素（即嵌套的 Array），并将使用递归方式来构建完整的数据结构树。

## Arrow RecordBatch 是 Arrow 数据格式中的一种特定数据结构，用于将同类型的多行数据记录组合到一起。RecordBatch 是由 zero-copy（零拷贝） 的方式实现的，因此可以同时高效地支持内存和磁盘 I/O 操作。每个 RecordBatch 包含了一个 schema 和一系列包含了相同数目行数据的 Arrow Array 或 Tensor 类型数据。这些数据在 RecordBatch 中被存储为列向量，即表格形式，每一列代表原始数据的一个维度。RecordBatch 是由 zero-copy（零拷贝） 的方式实现的，因此可以同时高效地支持内存和磁盘 I/O 操作。每个 RecordBatch 包含了一个 schema 和一系列包含了相同数目行数据的 Arrow Array 或 Tensor 类型数据。这些数据在 RecordBatch 中被存储为列向量，即表格形式，每一列代表原始数据的一个维度。

## Arrow Stream 是 Arrow 数据格式中的一种数据结构，主要用于流式处理和高效传输大量的 Arrow 编码数据。在沿着有稳定且连续的数据源或者通过网络接收到连续数据流时，使用 Arrow Stream 可以避免缓存整个数据集，从而提高了数据处理的效率。Arrow Stream 与 RecordBatch 相似，也由 Arrow Array 或 Tensor 类型数据组成，但不同的是它们被持续生成并异步地传输至另外一个需要执行实时计算任务的进程、节点。因此，Stream 类型中的数据是无界数量的，可以由多个 RecordBatch 组成。可以使用带有缓冲区和位置指示器等元数据信息的 Flatbuffers 格式编码数据。此外，Arrow Stream 还支持 Zero-Copy（零拷贝）方法，以减少内存复制和数据转换开销。

## Arrow Format 是一种内存布局和数据交换格式标准，它旨在解决日益增长的数据处理要求与跨多个平台和编程语言传输数据的需要。Arrow 格式允许多个系统之间共享内存中的数据，而不需要进行复制或转码操作，从而提高了计算效率和降低了存储成本。通过列式内存布局和Zero-Copy等技术，改善了庞大数据集的编码、解码和传输等操作，使不同编程语言和计算平台开发者能够更加轻松地互相交换数据。




