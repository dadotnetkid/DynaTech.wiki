## Installation

Install the dependencies and devDependencies and start the server.

```sh
Install-Package DynaBlazor 
```

## Development

Using Templated Items

```sh
<DynSelect Adaptor="typeof(HomeAdaptor)" Text="Summary" Value="TemperatureC" @bind-SelectedItem="@item">
    <Template Context="item">
       <h5>@item.Text <span class="fas fa-lock"></span></h5>
    </Template>
</DynSelect>
<p>Selected Value @SelectedItem?.Value SelectedText @SelectedItem?.Text</p>

@code {
    public DynSelectModel? SelectedItem{ get; set; }
}
```
No Template

```sh
<DynSelect Adaptor="typeof(HomeAdaptor)" Text="Summary" Value="TemperatureC" @bind-SelectedItem="@item">
    
</DynSelect>
<p>Selected Value @SelectedItem?.Value SelectedText @SelectedItem?.Text</p>

@code {
    public DynSelectModel? SelectedItem{ get; set; }
}
```
HomeAdaptor.cs
```sh
  public class HomeAdaptor : DataAdaptor
    {
        public override Task<DataObject> Get(DataSettings settings)
        {

            var data = new List<WeatherForecast>()
            {
                new WeatherForecast()
                {
                    Date = DateTime.Now,
                    Summary="weather is hot1",
                    TemperatureC=46
                },
                new WeatherForecast()
                {
                    Date = DateTime.Now,
                    Summary="weather is hot2",
                    TemperatureC=204
                },
                new WeatherForecast()
                {
                    Date = DateTime.Now,
                    Summary="weather is hot3",
                    TemperatureC=269
                },
                new WeatherForecast()
                {
                    Date = DateTime.Now,
                    Summary="weather is hot4",
                    TemperatureC=355
                }
            }.AsQueryable();
            var result = data.ToDynaAdaptor(settings);


            return Task.FromResult(result);
        }
    }
```
![image](https://user-images.githubusercontent.com/13300183/182050228-154abbc4-fbc9-4dd3-afef-8dc8bb7cd198.png)
![image](https://user-images.githubusercontent.com/13300183/182050237-9bee61a6-d26b-4ac3-9400-dacb360869cd.png)