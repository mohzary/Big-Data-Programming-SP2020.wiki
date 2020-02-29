**M1ICP3: Hadoop and MapReduce**

Repository Link: https://github.com/mohzary/Big-Data-Programming-SP2020/tree/master/M1ICP3

| Student Name | Class ID | Lab ID | Email |
| :------: | :------: | :------: | :------: |
| Muhammed Mohzary | 13 |  5 | mmohzary@mail.umkc.edu |

![](https://dwgeek.com/wp-content/uploads/2016/10/Basic-Hadoop-HDFS-Filesystem-Operations-e1477898937624.jpg) ![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTgwieLa6eJoqv51X1U2gWtf8FVUdQojdLna6RNOqvQKLPXEg-c&s)

## i. Introduction
In this wiki, I explain what I have done in M1ICP3. In this class, we learned how to use the Apache Maven, which used to manage a project's build, reporting, and documentation. In the ICP, we used HDFS to store two text files, each file contains a matrix of numbers. Then, we used Hadoop MapReduce to apply matrix multiplication on the two text files and show the output.

**Matrix Multiplication**, to multiply a matrix (A) of size m×n (m: number of rows, n: number of columns) by a matrix (B) of size n×p (n: number of rows, p: number of columns), the (n)s must be the same,
and the result (product matrix) is an m×p (m: number of rows, p: number of columns) matrix.

To solve this problem, **the Mapper function** will produce (key, values) pairs for each element in A up to the number of columns in B. After that, it will generate (key, values) pairs for each element in B up to the number of rows in A. Finally, it will return a set of (key, values) pairs that each key (m,p) will have a list of values from A and B. 

For each key (m,p), **the Reducer function** will sort values starts with A by m in list A. After that, it will sort all values starts with B by m in list B. Next, it will multiply items from list A and list B for the corresponding m value. Then, it will sum up the multiplication and return the result.

## ii. Objectives
M1ICP2 objectives are as follows:
1. To use the MapReduce concept to solve new problems.
2. To learn how to implement and execute Hadoop MapReduce on IntelliJ.


## iii. Approaches/Methods:
I used the Intellij IDE to implement the matrix multiplication using Hadoop MapReduce. I created three separate classes, MatrixMultiply class, Map class, and Reduce class. Input data files are stored in HDFS.

-Matrix multiplication running on IntelliJ IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/IDE.png)

-Sample of MatrixMultiply class code that I used in this ICP:

```

 public class MatrixMultiply {

    public static void main(String[] args) throws Exception {
        if (args.length != 2) {
            System.err.println("Usage: MatrixMultiply <in_dir> <out_dir>");
            System.exit(2);
        }
        Configuration conf = new Configuration();
        // M is an m-by-n matrix; N is an n-by-p matrix.
        conf.set("m", "1000");
        conf.set("n", "100");
        conf.set("p", "1000");
        @SuppressWarnings("deprecation")
        Job job = new Job(conf, "MatrixMultiply");
        job.setJarByClass(MatrixMultiply.class);
        job.setOutputKeyClass(Text.class);
        job.setOutputValueClass(Text.class);

        job.setMapperClass(Map.class);
        job.setReducerClass(Reduce.class);

        job.setInputFormatClass(TextInputFormat.class);
        job.setOutputFormatClass(TextOutputFormat.class);

        FileInputFormat.addInputPath(job, new Path(args[0]));
        FileOutputFormat.setOutputPath(job, new Path(args[1]));

        job.waitForCompletion(true);
    }
} 

```

-Map class running on IntelliJ IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/Map.png)

-Sample of Map class code:

```

public class Map
        extends org.apache.hadoop.mapreduce.Mapper<LongWritable, Text, Text, Text> {
    @Override
    public void map(LongWritable key, Text value, Context context)
            throws IOException, InterruptedException {
        Configuration conf = context.getConfiguration();
        int m = Integer.parseInt(conf.get("m"));
        int p = Integer.parseInt(conf.get("p"));
        String line = value.toString();
        // (M, i, j, Mij);
        String[] indicesAndValue = line.split(",");
        Text outputKey = new Text();
        Text outputValue = new Text();
        if (indicesAndValue[0].equals("M")) {
            for (int k = 0; k < p; k++) {
                outputKey.set(indicesAndValue[1] + "," + k);
                // outputKey.set(i,k);
                outputValue.set(indicesAndValue[0] + "," + indicesAndValue[2]
                        + "," + indicesAndValue[3]);
                // outputValue.set(M,j,Mij);
                context.write(outputKey, outputValue);
            }
        } else {
            // (N, j, k, Njk);
            for (int i = 0; i < m; i++) {
                outputKey.set(i + "," + indicesAndValue[2]);
                outputValue.set("N," + indicesAndValue[1] + ","
                        + indicesAndValue[3]);
                context.write(outputKey, outputValue);
            }
        }
    }
}

```


-Reduce class running on IntelliJ IDE:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/Reduce.png)

-Sample of Map class code:

```

public class Reduce
        extends org.apache.hadoop.mapreduce.Reducer<Text, Text, Text, Text> {
    @Override
    public void reduce(Text key, Iterable<Text> values, Context context)
            throws IOException, InterruptedException {
        String[] value;
        //key=(i,k),
        //Values = [(M/N,j,V/W),..]
        HashMap<Integer, Float> hashA = new HashMap<Integer, Float>();
        HashMap<Integer, Float> hashB = new HashMap<Integer, Float>();
        for (Text val : values) {
            value = val.toString().split(",");
            if (value[0].equals("M")) {
                hashA.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
            } else {
                hashB.put(Integer.parseInt(value[1]), Float.parseFloat(value[2]));
            }
        }
        int n = Integer.parseInt(context.getConfiguration().get("n"));
        float result = 0.0f;
        float m_ij;
        float n_jk;
        for (int j = 0; j < n; j++) {
            m_ij = hashA.containsKey(j) ? hashA.get(j) : 0.0f;
            n_jk = hashB.containsKey(j) ? hashB.get(j) : 0.0f;
            result += m_ij * n_jk;
        }
        if (result != 0.0f) {
            context.write(null,
                    new Text(key.toString() + "," + Float.toString(result)));
        }
    }
}

```

- Sample of the input Files:

-Matrix M:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/M-matrix.png)
  
-Matrix N:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/N-Matrix.png)

- The output after the Hadoop MapReduce successfully performed the matrix multiplication on the previous two matrices:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/output-1.png)

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/output-2.png)

-The process to extract the Jar file:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/jar.png)

## iv. Datasets
Our datasets for this ICP are two text files contain matrices of numbers, matrix elements are entered in this format (M, m, n, Element) such as (M,0,2,10). M is the matrix name, 0 is the row number, 2 is the column number, 10 is the element.

- Sample of dataset file:

![](https://github.com/mohzary/Big-Data-Programming-SP2020/blob/master/M1ICP3/documentation/M-matrix.png)

## v. Conclusion
In this class, I learned how to use Hadoop MapReduce to solve the matrix multiplication problem. Also, I learned how to run the Hadoop MapReduce program locally with Intellij and Maven. 

## References:
[1]. Matrix Multiplication with Hadoop: https://github.com/marufaytekin/MatrixMultiply

[2]. Matrix Multiplication in MapReduce (Advanced) | Stanford University: https://www.youtube.com/watch?v=SMGETXHYCyM

[3]. Matrix Multiplication using MapReduce (Arabic): https://www.youtube.com/watch?v=wyu671tBF6Y

[4]. Run Hadoop program locally with Intellij and Maven: https://github.com/autopear/Intellij-Hadoop/blob/master/README.md

 