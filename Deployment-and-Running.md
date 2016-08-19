### Deploying

The distribution folder (`dist` folder incase you compile from source) contains multiple executable. Currently out of box, there are following binaries for each architecture:
 * **arm-server** - For ARM based Linux distributions (Raspberry Pi, Banana Pi, Android phones, etc.)
 * **chat-server-32** - For 32-bit 386 based Linux distributions
 * **chat-server** - For 64-bit amd64 based Linux distributions
 * **macos-chat-server-32** - For 32-bit 386 based macOS distributions
 * **macos-chat-server** - For 64-bit amd64 based macOS distributions
 * **windows-chat-server-32.exe** - For 32-bit x86 based windows distributions
 * **windows-chat-server.exe** - For 64-bit amd64 based windows distributions

You have to execute the corresponding binary for your system to start the server. For example running it on RPi:

```sh
$> cd dist
$> ./arm-server
```

will run server on ```localhost:8080``` by default, and using temporary directories (/tmp/raspchat-xxxx) to store uploads and logs. This can be customized with 1 plain JSON configuration file, that can be passed in as a --config parameter, so imagine having a config.json in same directory as binary folder having content:

```json
{
  "bind_address": ":8080",
  "log_file": "/home/pi/logs/raspchat.log",
  "db_path": "/home/pi/db",
  "gcm_token": "xxxxxxxxxxxxx",
  "allowed_origins": [],
  "websocket_url": "ws://{host}/chat",
  "websocketsecure_url": "wss://{host}/chat",
  "external_sign_in": null,
  "allow_hot_reboot": false,
  "uploader_config": {
    "provider": "local",
    "disk_storage_path": "/home/pi/uploads"
  }
}
```

You can now launch RaspChat by:

```sh
$> cd dist
$> ./arm-server --config ./config.json
```

Details of these configurations can be found on Configuration variables wiki. **Please make sure the statics directory lies in current working directory, otherwise server won't be able to server static assets**. 