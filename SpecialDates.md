To highlight or disable certain dates use ``SpecialDates`` property of the calendar.

*Note: Only works in Android and iOS for now*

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


In version 1.1.0 you can add a background image in SpecialDates:
```
calendar.SpecialDates = new List<SpecialDate>{
	new SpecialDate(DateTime.Now.AddDays(4))
	{
		Selectable = true,
		BackgroundImage = FileImageSource.FromFile("icon.png") as FileImageSource
	}
}
```

In version 1.1.1 you can add text to the Pattern in SpecialDates:
```
var white_row = new Pattern { WidthPercent = 1f, HightPercent = 0.04f, Color = Color.Transparent };
var white_col = new Pattern { WidthPercent = 0.04f, HightPercent = 1f, Color = Color.Transparent };


calendar.SpecialDates = new List<SpecialDate>{
		new SpecialDate(DateTime.Now.AddDays(3))
		{
			BackgroundColor = Color.White,
			TextColor = Color.Black,
			Selectable = true,
			BackgroundPattern = new BackgroundPattern(7)
		{
			Pattern = new List<Pattern>
				{
				new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Red, Text = "X", TextColor=Color.White, TextSize=11, TextAlign=TextAlign.Middle},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Gold, Text = "Y", TextColor=Color.White, TextSize=11, TextAlign=TextAlign.Middle},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Green, Text = "Z", TextColor=Color.White, TextSize=11, TextAlign=TextAlign.Middle},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Purple,Text = "Q", TextColor=Color.White, TextSize=11, TextAlign=TextAlign.Middle},

					white_row,white_row,white_row,white_row,white_row,white_row,white_row,

					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Blue},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Chocolate},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Cyan},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Fuchsia},

					white_row,white_row,white_row,white_row,white_row,white_row,white_row,

					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Crimson},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Aquamarine},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.OrangeRed},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.DarkOrchid},

					white_row,white_row,white_row,white_row,white_row,white_row,white_row,

					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Black},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.DeepSkyBlue},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.DarkGoldenrod},
					white_col,
					new Pattern{ WidthPercent = 0.22f, HightPercent = 0.22f, Color = Color.Firebrick},
				}
			}
		}
};
```
will result in:
![patternText]( https://raw.githubusercontent.com/rebeccaXam/XamForms.Controls.Calendar/master/images/patternText.png )