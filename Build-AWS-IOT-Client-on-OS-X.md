Following along the [AWS IOT Device Client Tutorial](https://docs.aws.amazon.com/iot/latest/developerguide/iot-dc-install-download.html)

For me on OS X with openssl installed via homebrew, this was the correct commandline at the end of step 1

```
cmake -DOPENSSL_ROOT_DIR=/opt/homebrew/opt/openssl ../
```