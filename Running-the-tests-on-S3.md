## Minio (local)

Build with S3 enabled:

`$ ../bootstrap --enable-s3 && make -j4`

In a separate terminal, start the minio server:

`$ MINIO_ACCESS_KEY=minio MINIO_SECRET_KEY=miniosecret minio server --address=127.0.0.1:9999 --config-dir /tmp/etc/minio /tmp/minio`

Then in your main terminal:

```
$ export AWS_SECRET_ACCESS_KEY=miniosecret
$ export AWS_ACCESS_KEY_ID=minio
$ make check
```

## AWS S3

0. `cd TileDB/build`
1. `../bootstrap --enable-s3 && make -j4`
2. `cmake -DTILEDB_TESTS_AWS_S3_CONFIG=ON .. && make -j4`
3. `export AWS_SECRET_ACCESS_KEY=...`
   `export AWS_ACCESS_KEY_ID=...`
4. `make -j4 check`

The only difference here is the second `cmake` step.

**Note**: If any tests fail, the created buckets may not be removed. Remember to remove them manually after test failures.