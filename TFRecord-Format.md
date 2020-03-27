> The TFRecord format is TensorFlow’s preferred format for storing large amounts of
> data and reading it efficiently. It is a very simple binary format that just contains a
> sequence of binary records of varying sizes (each record just has a length, a CRC
> checksum to check that the length was not corrupted, then the actual data, and finally
> a CRC checksum for the data).  
> -- _Hands-on Machine Learning with Scikit-Learn, Keras & TensorFlow_