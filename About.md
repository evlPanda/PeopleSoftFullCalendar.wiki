PeopleCode implementation/wrapper for [fullcallendar.io](https://fullcalendar.io).
1. Add 1 Stylesheet and 3 JavaScripts to your component: (Component Properties > Style)


   StyleSheet.RX_FULL_CALENDAR_CSS

   JavaScript.RX_MOMENT_JS
   JavaScript.RX_JQUERY_3_3_1_JS
   JavaScript.RX_FULL_CALENDAR_3_9_0_JS
Important: The javascript must be in the above order. 

2. Drop in some example code:

```import RX_UTILS_PKG:Factory;

Function GetCalendar() Returns any
   Local any &Factory = create RX_UTILS_PKG:Factory();
   Return &Factory.Build("Calendar", Null);
End-Function;

&Calendar = GetCalendar();

&Event = &Calendar.NewEvent();
&Event.Title = "Christmas";
&Event.Start = "2018-12-25T09:00";
&Event.End = "2018-12-25T17:00";
&Event.ClassName = "red";
&Calendar.Events.Push(&Event);

&Event = &Calendar.NewEvent();
&Event.Title = "Boxing Day";
&Event.Start = "2018-12-25T09:00";
&Event.End = "2018-12-25T17:00";
&Event.ClassName = "orange";
&Calendar.Events.Push(&Event);

MN_CALENDAR.HTMLAREA.Value = &Calendar.Draw();
'''


# Screenshots from a demo component:

![](https://i.imgur.com/sFPG7bI.png)

![](https://i.imgur.com/ybWCvoL.png)

![](https://i.imgur.com/vN9B3qV.png)

![](https://i.imgur.com/NfWZeda.png)