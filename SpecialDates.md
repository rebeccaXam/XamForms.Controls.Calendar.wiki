To highlight or disable certain dates use ``SpecialDates`` property of the calendar.

For example:
```
calendar.SpecialDates = new List<SpecialDate>{
	new SpecialDate(DateTime.Now.AddDays(2)) { BackgroundColor = Color.Green, TextColor = Color.Accent, BorderColor = Color.Lime, BorderWidth=8, Selectable = true },
	new SpecialDate(DateTime.Now.AddDays(3)) { BackgroundColor = Color.Green, TextColor = Color.Blue, Selectable = true }
}
```

Or dynamically:
```
calendar.SpecialDates.Add(new SpecialDate(DateTime.Now.AddDays(5)) { BackgroundColor = Color.Fuchsia, TextColor = Color.Accent, BorderColor = Color.Maroon, BorderWidth = 8 });
calendar.SpecialDates.Add(new SpecialDate(DateTime.Now.AddDays(6)) { BackgroundColor = Color.Fuchsia, TextColor = Color.Accent, BorderColor = Color.Maroon, BorderWidth = 8 });
calendar.RaiseSpecialDatesChanged();
```

Use ``calendar.RaiseSpecialDatesChanged()`` to notify the calendar that the special dates have change and the calendar will redraw.