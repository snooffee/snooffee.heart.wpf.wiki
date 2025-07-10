# Update data to DB when selected the DataGrid Row

- If the selected row having the model property of `IsinitData = 0` then set the `Width` of the beam to `sangi` width 
- Added the following into `LoadAndDrawBeamsAsync`

```csharp
foreach (var beam in data)
{
    if (beam.IsInitData == 0) // if the data is initial value
    {
        double sangiData = await Beam.GetSangiLengthAsync() * _selectedItem.Factor;
        sangiData = Math.Ceiling(sangiData); // round up to nearest whole number
        if (sangiData > 600) sangiData = 600;
        beam.Width = sangiData;
        await DbHelper.UpdateDatabaseWhereAsync<EnvKoukanBeamModel>(
            new Dictionary<string, object>
            {
                { "Width", sangiData },
                { "IsInitData", 1 }
            },
            new Dictionary<string, object>
            {
                { "GroupId", _selectedItem.Id }
            });
    }
}
```

## `LoadAndDrawBeamsAsync`
```csharp
private async Task LoadAndDrawBeamsAsync(EnvKoukannokumiawaseModel _selectedItem)
{
    if (_selectedItem == null) return;

    Beam.DisableCanvasInteraction();


    if (_selectedItem.Id == double.Parse(AppDbConfig.MaxBeamId))
    {
        _selectedItem.LengthMaxText = _selectedItem.LengthMinText;
        _selectedItem.LengthMax = _selectedItem.LengthMin;
    }

    var factor = 0.6 / _selectedItem.LengthMax;
    _selectedItem.Factor = (double)factor;
    BeamHelper.Factor = (double)factor;

    Beam.Visibility = Visibility.Visible;
    DataContext = _selectedItem;

    await BeamHelper.ClearAllBeams();
    
    await Beam.AddBeamCanvasStaticElements(_selectedItem.LengthMin,_selectedItem.LengthMax, _selectedItem.Factor);

    await BeamHelper.ClearExistingBeams(Beam.beamCanvas);

    InitializeBeamHelper(_selectedItem);
    await LoadBeamItemAsync();
    var data = await GetBeamDataByGroupId(_selectedItem.Id);
    foreach (var beam in data)
    {
        if (beam.IsInitData == 0) // if the data is initial value
        {
            double sangiData = await Beam.GetSangiLengthAsync() * _selectedItem.Factor;
            sangiData = Math.Ceiling(sangiData); // round up to nearest whole number
            if (sangiData > 600) sangiData = 600;
            beam.Width = sangiData;
            await DbHelper.UpdateDatabaseWhereAsync<EnvKoukanBeamModel>(
                new Dictionary<string, object>
                {
                    { "Width", sangiData },
                    { "IsInitData", 1 }
                },
                new Dictionary<string, object>
                {
                    { "GroupId", _selectedItem.Id }
                });
        }
    }
    await Dispatcher.Yield(DispatcherPriority.Background);
    await DrawAllBeams(data);

    //reset back the maxLength for the last item
    if (_selectedItem.Id == 24)
    {
        _selectedItem.LengthMaxText = AppDbConfig.MaxBeamLengthText;
        _selectedItem.LengthMax = AppDbConfig.MaxBeamLength;
    }
    await Dispatcher.Yield(DispatcherPriority.Background);
    Beam.EnableCanvasInteraction();
}
```