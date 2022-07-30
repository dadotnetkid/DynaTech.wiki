## Development

### DynaToast
DependecyContainer
```sh
builder.Services.AddDynToast();
```
MainLayout.razor
```sh
'' Add to the end of the document
<DynaBlazor.Component.DynToastContainer/>
```
In the page you want to call the toast
```sh
   [Inject]IDynToast dynToast{ get; set; }
'' to the method you want to call or invoke
   await dynToast.ShowToast(value.TemperatureC.ToString(), value.Summary);
```
