### ControllerQD

`ControlerQD` can dynamically manage AlertDialog, for example. can insert your own view. If the method that listens return response from AlerDialog, add the parameter `Foo: ControllerQD`, you will get it back!

Here is an example how to insert dialogue TextView and how to read (in activity) it entered teskt.

```Cs
//Create class controller QD must be a public!
    public class ControllerAlert : ControllerQD {
        public EditText EditText { get; private set; }
        
        public override AlertDialog.Builder CreatingAlertDialogBuilder(AlertDialog.Builder builder) {
            View v = LayoutInflater.Inflate(Resource.Layout.get_text_alert, null);
            EditText = v.FindViewById<EditText>(Resource.Id.ed1);
            builder.SetView(v);  //append my view for QuickDialog
            return builder;
        }
    }
    
//in activity or fragment
    //create QuickDialog
     new QuickDialog.Builder(this, QD_REQUEST_ALERT_1)
            .Title("Any title")
            .PositiveButton("positive")
            .Controller(typeof(ControllerAlert))    //<--!!!
            .Show(SupportFragmentManager, "err");
            
    //Method for positive button
    [PositiveButtonQD(QD_REQUEST_ALERT_1)]
    public void OnPositiveButtonClick(ControllerAlert controller, QuickDialog qd) {
        string text = controller.EditText.Text; // get entered text on EditText
        if (text.Length > 0) ShowText("Writen text: " + controller.EditText.Text);
    }    
```
[more in sample](https://github.com/ralfbox/XamarinAndroidQuickDialog/blob/master/Sample/Fragment1.cs)