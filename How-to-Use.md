gs_can 
https://www.google.com/search?q=linux+how+to+use+gs_usb+can+device&oq=linux+how+to+use+gs_usb+can+device&gs_lcrp=EgZjaHJvbWUyBggAEEUYOdIBCDg3OTFqMGo5qAIAsAIB&sourceid=chrome&ie=UTF-8



```
sudo modprobe gs_usb
sudo ip link set can0 type can bitrate 500000  # Set bitrate to 500kbps (adjust as needed)
sudo ip link set up can0
```

can0 can be adjusted. If you have peakcan device connected first, this might be can3.