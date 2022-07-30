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
![image](https://user-images.githubusercontent.com/13300183/181919244-5d4948ca-dc6e-47e7-8e70-ecb0e21298bc.png)
