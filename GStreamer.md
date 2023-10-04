# Debug logs
GST_DEBUG=
0 none, 1 error, 2 warning, 3 fixme, 4 info, 5 debug, 6 log, 7 trace, 8 memdump

GST_DEBUG=2,audiotestsrc:6

GST_DEBUG=2,audio*:6

GST_DEBUG_DUMP_DOT_DIR= place to save dot files that can be opened with xdot.


# Pipeline Examples

```
gst-launch-1.0 playbin uri=file://
```
```
gst-launch-1.0 videotestsrc ! videoconvert ! kmssink force-modesetting=true
```
```
gst-launch-1.0 filesrc location=./H264_1280_720_1.h264 ! decodebin ! videoscale ! videoconvert ! autovideosink
```
```
gst-launch-1.0 uridecodebin uri=file:///root/H264_1280_720_1.h264 expose-all-streams=false caps="video/x-h264" ! h264parse ! queue ! g1h264dec ! video/x-raw,width=800,height=480 ! g1kmssink
```
```
gst-launch-1.0 filesrc location=/usr/share/egt/examples/video/microchip_corporate_mpeg3.avi ! decodebin ! videoscale ! videoconvert ! autovideosink
```

Display webcam stream:
```
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! video/x-raw,width=320,height=240 ! autovideosink
```

Save webcam stream:
```
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! video/x-raw,width=320,height=240 ! avimux ! filesink location=toto.avi
```

Display and save webcam stream:
```
gst-launch-1.0 v4l2src device=/dev/video0 ! videoconvert ! video/x-raw,width=320,height=240 ! tee name=t ! queue ! autovideosink t. ! queue ! avimux ! filesink location=toto.avi
```
Better perf with the above one
```
gst-launch-1.0 v4l2src device=/dev/video0 ! tee name=t ! queue ! videoconvert ! video/x-raw,width=320,height=240 ! autovideosink t. ! queue ! videoconvert ! video/x-raw,width=320,height=240 ! avimux ! filesink location=toto.avi
```

Using HW video decoder:
```
gst-launch-1.0 -e v4l2src device=/dev/video0 ! tee name=t ! queue ! video/x-h264,width=640,height=480 ! g1h264dec ! video/x-raw,width=640,height=480 ! g1kmssink t. ! queue ! videoconvert ! video/x-raw,width=320,height=240 ! avimux ! filesink location=test.avi
```
```
gst-launch-1.0 -e v4l2src device=/dev/video0 ! video/x-h264,width=640,height=480 ! tee name=t ! queue ! g1h264dec ! video/x-raw,width=640,height=480 ! g1kmssink t. ! queue ! avimux ! filesink location=test.avi
```


# Legacy
```
== API ==

* gst_init(int* argc, char*** argv)
Initializes the GStreamer library, setting up internal path lists, registering
built-in elements, and loading standard plugins.
Warning: This function will terminate your program if it was unable to
initialize GStreamer for some reason. If you want your program to fall back, use
gst_init_check instead.

* gst_deinit()
Clean up any resources created by GStreamer in gst_init.
It is normally not needed to call this function in a normal application as the
resources will automatically be freed when the program terminates. This function
is therefore mostly used by testsuites and other memory profiling tools.
After this call GStreamer should not be used anymore.


source = gst_element_factory_make("videotestsrc", "source");
sink = gst_element_factory_make("audiovideo", "sink");
pipeline = gst_pipeline_new("test-pipeline");
gst_bin_add_many(GST_BIN(pipeline), source, sink, NULL);
g_object_set(source, "pattern", 0, NULL);
gst_element_set_state(pipeline, GST_STATE_PLAYING);
bus = gst_element_get_bus(pipeline);


= Foundations =
== Elements and Plugins ==
An element is an object derived from the GstElement class. Elements provide some
sort of functionality when linked with other elements.
You will need to encapsulate your element in a plugin to enable GStreamer to use
it. A plugin is essentially a loadable block of code, usually called a shared
object file or a dynamically linked library. A single plugin may contain the
implementation of several elements, or just a single one.
Producers and consommers of data are called source and sink elements,
respectively.
Bin elements contain other elements.
== Pads ==
Pads are used to negotaite links and data flow between elements in GStreamer.
Pads have specific data handling capabilities: A pad can restrict the type of
data that flows through it. Links are only allowed between two pads when the
allowed data types of the two pads are compatible.
For the most part, all data in GStreamer flows one way through a link between
elements. Data flows out of one element through one or more source pads, and
elements accept incoming data through one or more sink pads. Source and sink
elements have only source and sink pads, respectively.


static void gst_my_filter_init (GstMyFilter *filter)
{
  filter->sinkpad = gst_pad_new_from_static_template (&sink_template, "sink");
  gst_element_add_pad (GST_ELEMENT (filter), filter->sinkpad);
  ...
}


gst-discoverer-1.0 file

v4l2-ctl --list-formats
```

