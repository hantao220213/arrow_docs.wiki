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




