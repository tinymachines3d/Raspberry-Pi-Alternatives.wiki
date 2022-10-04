Welcome to the Raspberry-Pi-Alternatives wiki!  

## ### Le Potato  
[Libre Computer Le Potato](https://amzn.to/3SuL9N4)  
![](https://m.media-amazon.com/images/I/81cHSFz1K8L._AC_SX679_.jpg)  
### Touchscreens for KlipperScreen  
[Waveshare 5inch Capacitive Touch Screen LCD](https://amzn.to/3BXoHFm) - [Documentation](https://www.waveshare.com/wiki/5inch_HDMI_LCD_(H))

[Waveshare 5 Inch HDMI LCD](https://amzn.to/3ruN3Sa) - [Documentation](https://www.waveshare.com/wiki/5inch_HDMI_LCD)  

[kuman 5 inch Resistive Touch Screen 800x480 HDMI TFT LCD](https://amzn.to/3UWRi6r) - [Documentation](http://www.lcdwiki.com/5inch_HDMI_Display)  

![](https://m.media-amazon.com/images/I/81VntSOynPL._AC_SX466_.jpg)  

### Resources  
[Libre Computer Wiring Tool](https://hub.libre.computer/t/libre-computer-wiring-tool/40)  
[Libre Computer Wiring Tool github](https://github.com/libre-computer-project/libretech-wiring-tool)  

To install:

``sudo apt install git``  
``git clone https://github.com/libre-computer-project/libretech-wiring-tool.git``  
``cd libretech-wiring-tool``  
``sudo ./install.sh`` 
 
To update:  

`cd libretech-wiring-tool`  
`git pull origin master`  
`make`  

To enable overlays for 5in resistive HDMI screens:  

`sudo ldto merge spicc-ce1 spicc-ce1-ads7846-irq-22`  
`sudo reboot`  

Wifi Adapters:  

[Realtek](https://hub.libre.computer/t/realtek-wifi-drivers/57)  

![](https://m.media-amazon.com/images/I/512a22oP9cL._AC_SX679_.jpg)

