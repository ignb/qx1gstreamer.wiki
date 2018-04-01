gst-launch-1.0 -q souphttpsrc location=http://192.168.122.1:8080/liveview/liveviewstream is-live=TRUE keep-alive=TRUE compress=TRUE ssl-use-system-ca-file=TRUE ! image/jpeg,width=1920,height=1080,framerate=60/1 ! jpegparse ! jpegdec ! x264enc speed-preset=ultrafast tune=zerolatency -f  ! mpegtsmux ! rtpmp2tpay ! udpsink host=192.168.1.100 port=9000

#Host "the ip address of ground station"
#Port "the port of the groundstation"