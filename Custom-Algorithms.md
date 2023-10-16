**If you want to use 5controlS platform with your Custom Algorithm, you should complete the following steps:**

## 1. Create a Custom Algorithm

When creating your Custom Algorithm for 5S platform you have to make sure your Algorithm takes as input data in the following form:

```
{
  "camera_url": "rtsp://admin:just4Taqtile@192.168.1.168/h264_stream",
  "algorithm": "name custom algorithm",
  "server_url": "http://192.168.1.110",
  "extra": [
    {
      "coords": [
        {
          "x1": 667.8260869565217,
          "x2": 1023.6521739130435,
          "y1": 35.91543075453677,
          "y2": 716.564905444126,
          "zoneId": 72,
          "zoneName": "Zone2"
        }
      ]
    }
  ]
}
```

The output of your Algorithm have to be data in the following form:

```
{
  "algorithm": "name custom algorithm",
  "camera": "192.168.1.163",
  "start_tracking": "2023-03-23 09:08:45.5",
  "stop_tracking": "2023-03-23 09:09:45.5",
  "photos": [
    {
      "image": "images/192.168.1.167/ebb7057f-529e-4f47-a739-a61f0cd058b5.jpeg",
      "date": "2023-03-23 09:09:45.5"
    },

    ...

    {
      "image": "images/192.168.1.167/ebb7057f-529e-4f47-a739-a61f0cd058b5.jpeg",
      "date": "2023-03-23 09:09:45.5"
    }
  ],
  "violation_found": true,
  "extra": {
    "zoneId": 54,
    "zoneName": "zone1"
  }
}
```

Stop of the Algorithm:

```
{
  "pid": 1
}
```

## 2. Create a Docker image of your Algorithm

[See official Docker manual on creating Docker images](https://docs.docker.com/build/building/packaging/)


## 3. Plug in your Algorithm to 5controlS platform using UI
[See User Documentation](https://github.com/5sControl/5s-user-documentation/wiki/5.-Configuration#51---add-an-algorithm)