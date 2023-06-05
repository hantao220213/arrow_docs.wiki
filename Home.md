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
* Arrow Schema：定义和描述Arrow格式中的数据类型和结构。
* Arrow Array：表示和存储在Arrow格式中的数据，可以是标量、向量或表格数据。
* Arrow RecordBatch：将一组相关数组打包到一个逻辑记录批次中。
* Arrow Stream：表示流式数据结构的协议和工具，在网络上传输连续的RecordBatch。
* Arrow Format：定义了Arrow二进制和JSON格式的规范。
* Arrow C++ Library：提供C++实现的Arrow API，支持跨平台和多语言调用。
* Arrow Python Library：提供Python实现的Arrow API，支持使用Pandas和NumPy操作Arrow格式数据。
* Arrow Java Library：提供Java实现的Arrow API，与Apache Spark和Flink等大数据框架集成良好。

> Arrow Schema定义和描述了Arrow格式中的数据类型和结构。它定义了数据集合的元数据，包括每个字段的名称、类型、长度和其他属性。Arrow Schema中的每个字段都有一个单独的数据类型，如布尔型、整型、浮点型、字符串型等，还可以使用嵌套结构定义更复杂的数据类型，例如列表、映射和结构。

> Arrow Array 用于表示和存储在 Arrow 格式中的数据，可以是标量、向量或表格数据。Array 是一个顺序存储容器，其中包含相同类型的数据值列表，并且可以使用各种方式来实现其内部存储结构，例如连续数组、稀疏数组、位图等。Arrow Array 中的元素可以是各种类型的标量（如 bool、int8、float32、string）或者复合结构（如 List、Struct 和 Union）。如果元素是标量类型，则该 Array 将采用块压缩的形式进行存储，在只有一列数据的情况下，每个元素都会连续存储在一个内存块中。如果元素是复合类型，则每个元素都有子元素（即嵌套的 Array），并将使用递归方式来构建完整的数据结构树。

> Arrow RecordBatch 是 Arrow 数据格式中的一种特定数据结构，用于将同类型的多行数据记录组合到一起。RecordBatch 是由 zero-copy（零拷贝） 的方式实现的，因此可以同时高效地支持内存和磁盘 I/O 操作。每个 RecordBatch 包含了一个 schema 和一系列包含了相同数目行数据的 Arrow Array 或 Tensor 类型数据。这些数据在 RecordBatch 中被存储为列向量，即表格形式，每一列代表原始数据的一个维度。RecordBatch 是由 zero-copy（零拷贝） 的方式实现的，因此可以同时高效地支持内存和磁盘 I/O 操作。每个 RecordBatch 包含了一个 schema 和一系列包含了相同数目行数据的 Arrow Array 或 Tensor 类型数据。这些数据在 RecordBatch 中被存储为列向量，即表格形式，每一列代表原始数据的一个维度。

> Arrow Stream 是 Arrow 数据格式中的一种数据结构，主要用于流式处理和高效传输大量的 Arrow 编码数据。在沿着有稳定且连续的数据源或者通过网络接收到连续数据流时，使用 Arrow Stream 可以避免缓存整个数据集，从而提高了数据处理的效率。Arrow Stream 与 RecordBatch 相似，也由 Arrow Array 或 Tensor 类型数据组成，但不同的是它们被持续生成并异步地传输至另外一个需要执行实时计算任务的进程、节点。因此，Stream 类型中的数据是无界数量的，可以由多个 RecordBatch 组成。可以使用带有缓冲区和位置指示器等元数据信息的 Flatbuffers 格式编码数据。此外，Arrow Stream 还支持 Zero-Copy（零拷贝）方法，以减少内存复制和数据转换开销。

> Arrow Format 是一种内存布局和数据交换格式标准，它旨在解决日益增长的数据处理要求与跨多个平台和编程语言传输数据的需要。Arrow 格式允许多个系统之间共享内存中的数据，而不需要进行复制或转码操作，从而提高了计算效率和降低了存储成本。通过列式内存布局和Zero-Copy等技术，改善了庞大数据集的编码、解码和传输等操作，使不同编程语言和计算平台开发者能够更加轻松地互相交换数据。

# Arrow Java API
* org.apache.arrow.vector.*：这是一系列向量类，支持存储和操作不同类型的数据，例如整数、浮点数、二进制数据和时间戳等。
* org.apache.arrow.vector.ipc.ArrowStreamWriter 和 org.apache.arrow.vector.ipc.ArrowStreamReader：这两个类分别提供了将 Arrow 数据写入流和从流读取 Arrow 数据的能力。
* org.apache.arrow.memory.BufferAllocator：这是一个内存分配器接口，允许开发者按需分配和释放内存区域。
* org.apache.arrow.memory.RootAllocator：这是一个内存分配器实现，它提供了自动管理和回收内存的功能。
* org.apache.arrow.dataset.Dataset：这是一个数据集类，支持按列读取和过滤 Arrow 数据。
* org.apache.arrow.vector.types.Types：这是一个包含 Arrow 所有数据类型和标记的枚举类。
* 除此之外，Arrow Java API 还提供了一些辅助类和工具，帮助开发者进行数据转换、压缩、加密和解密。
* org.apache.arrow.util.ByteFunctionHelpers：这是一个实用程序类，包含许多针对字节和位运算的工具方法。
* org.apache.arrow.compression.*：这是一系列压缩器和解压器类，提供了多种数据压缩算法，例如 LZ4、Zstandard 和 Snappy 等。
* org.apache.arrow.crypto.*：这是一系列加密和解密器类，提供了多种数据加密算法，例如 AES 和 ChaCha20 等。
* org.apache.arrow.schema: 该包提供了用于表示数据架构的类和接口。Schema 表示具有一组列（即域）的数据结构；Field 引用单个列；而 FieldType 描述了一个列或向量的数据类型及其元数据。
* [org.apache.arrow.io](http://org.apache.arrow.io/): 该包中包含各种输入输出流类，例如 ArrowFileWriter 和 ArrowFileReader 可以用于将 Arrow 数据写入磁盘文件、从磁盘读取 Arrow 数据。这些类可以被用于在本地设备和远程服务器之间迅速传输数据，同时以压缩格式保存数据。
* org.apache.arrow.util: 该包含了一些实用的方法和类，例如 BitVectorHelper 和 ByteFunctionHelpers 可以高效地执行位向量的相关操作；Hex.encodeHexString 方法则可以将字节数组转换成十六进制字符串。

## 由于 Arrow 数据存储格式是跨平台的，因此需要使用本地字节序和网络字节序之间的转换来正确处理二进制数据。Arrow 提供了一组用于执行此类转换的工具，例如 ByteFunctionHelpers 类提供了一些方便的方法，如 fromNetworkByteOrder(), toNetworkByteOrder() 等，以帮助您编写跨平台代码。

#  Arrow C++ API
* arrow::Array：这个类用于表示一个数组或者列表数据结构，并可以支持大量的不同的数据类型，例如整数、浮点数、布尔值、日期时间、字节串等等。
* arrow::RecordBatch: 它表示相同模式的多行矩阵数据集合，也就是列数据的有序集合，可以使用序号或名称来获取指定列数据。
* arrow::Schema: 该类包含 RecordBatch 中所有 Column 的元数据信息，通过获取这些信息可以读写每一列的数据。
* arrow::Buffer: 表示连续的内存块，通常在数组、记录批次和其他数据格式中使用。
* arrow::MemoryPool: 内存分配器接口，用于在 Arrow 中控制内存分配。
* arrow::Result<T>: 该类封装了函数执行结果的状态值和返回值，用于错误处理和异常处理。返回类型T可以是整数、字符串或任何其他数据类型。
* arrow::io::OutputStream 和 arrow::io::InputStream 类：它们分别用于输出流和输入流来进行数据的处理和读写操作。

