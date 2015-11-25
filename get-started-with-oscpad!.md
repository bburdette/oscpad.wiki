Oscpad gives you a simple way to make touchscreen control panels which you can access via web browser.  


    {
      "title": "test",
      "rootControl": 
        { "type": "sizer",
          "orientation": "vertical",
          "name": "szname",
          "controls": [
          ,{ "type": "label"
           , "name": "lb3"
           , "label": "blah"
           }
          ,{ "type": "button"
          ,  "name": "b1"
           }
          ,{ "type": "slider"
           , "orientation": "horizontal"
           , "name": "hs2"
           }
          ]
        }
    }

This yields a control panel containing a label, button, and slider.  These three controls are contained in a sizer.  Sizers and sliders have either vertical or horizontal orientation. You can contain sizers inside other sizers as well.   

![sample layout](https://raw.githubusercontent.com/wiki/bburdette/oscpad/images/sample_layout.jpg)

Once you're created your control panel, you can point it at an OSC program to receive messages from it.  I have a haskell program 'oscrecv' which prints out OSC messages sent to it.  Using the controls in the above example layout makes messages such as these:

    [bburdette@nixosthe1:~/code/oscpad.wiki]$ oscrecv 127.0.0.1 7070
    "2015-11-25 23:15:24.710061 UTC"
    Just (Message {messageAddress = "b1", messageDatum = [ASCII_String {d_ascii_string = "b_pressed"}]})
    "2015-11-25 23:15:25.055088 UTC"
    Just (Message {messageAddress = "b1", messageDatum = [ASCII_String {d_ascii_string = "b_unpressed"}]})
    "2015-11-25 23:15:26.352999 UTC"
    Just (Message {messageAddress = "hs2", messageDatum = [ASCII_String {d_ascii_string = "s_pressed"},Float {d_float = 0.49405235}]})
    "2015-11-25 23:15:26.493717 UTC"
    Just (Message {messageAddress = "hs2", messageDatum = [ASCII_String {d_ascii_string = "s_moved"},Float {d_float = 0.49405235}]})
    "2015-11-25 23:15:26.556471 UTC"
    Just (Message {messageAddress = "hs2", messageDatum = [ASCII_String {d_ascii_string = "s_unpressed"},Float {d_float = 0.49405235}]})

One can send messages the other way, to change the state of the controls from the OSC side.  The program oscsend can do this, just sending the same messsage back to the server.  Here I change the label text, then change the button state to pressed, then change the slider position.  

    [bburdette@nixosthe1:~]$ oscsend localhost 9000 "lb3" ss "l_label" "test text"

    [bburdette@nixosthe1:~]$ oscsend localhost 9000 "b1" s "b_pressed"

    [bburdette@nixosthe1:~]$ oscsend localhost 9000 "hs2" sf "s_moved" 0.75


Here's the result of those commands:

![sample layout](https://raw.githubusercontent.com/wiki/bburdette/oscpad/images/sample_controls_altered.jpg)