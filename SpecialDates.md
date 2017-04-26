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

Use ``BackgroundPattern`` of a special Date, the``BackgroundPattern(1)`` the 1 means 1 Column.
```
SpecialDates = new List<SpecialDate>{
					new SpecialDate(DateTime.Now.AddDays(3))
					{
						BackgroundColor = Color.Green,
						TextColor = Color.Blue,
						Selectable = true,
						BackgroundPattern = new BackgroundPattern(1)
						{
							Pattern = new List<Pattern>
							{
								new Pattern{ WidthPercent = 1f, HightPercent = 0.25f, Color = Color.Red},
								new Pattern{ WidthPercent = 1f, HightPercent = 0.25f, Color = Color.Purple},
								new Pattern{ WidthPercent = 1f, HightPercent = 0.25f, Color = Color.Green},
								new Pattern{ WidthPercent = 1f, HightPercent = 0.25f, Color = Color.Yellow}
							}
						}
					}
}
```


In version 1.0.1 you can add a background image in SpecialDates:
```
calendar.SpecialDates = new List<SpecialDate>{
	new SpecialDate(DateTime.Now.AddDays(4))
	{
		Selectable = true,
		BackgroundImage = FileImageSource.FromFile("icon.png") as FileImageSource
	}
}


```
*Note: Only works in Android and iOS for now*