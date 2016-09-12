# Welcome to the XamarinAndroidQuickDialog wiki!


### How to use:
```Cs
using Android.Support.V4.App;
using Android.Support.V7.App;
using QuickDialogLibrary.Listeners;
using QuickDialogLibrary.Support.V7;

namespace Sample{
	public class MainActivity extends AppCompatActivity {	
        	private const int QD_REQUEST_ALERT_1 = 1;
		(...)
	
	//Create dialog
		private void createDialog(){
			new QuickDialog.Builder(this, QD_REQUEST_ALERT_1)
				.Title("Alert 1")
				.Message("Any massage")
				.PositiveButton("Positive")
				.NegativeButton("Negative")
				.Build()
				.Show(SupportFragmentManager, "err");
		}
		
	//create method for positive button click
		[PositiveButtonQD(QD_REQUEST_ALERT_1)]
		private void AnyName_f_g_Dupa1() {
				ShowText("PositiveButton alert 1");
		}
		
	//create method for negative button click
		[NegativeButtonQD(QD_REQUEST_ALERT_1)]
        private void OnNegativeClickAlert1() {
            ShowText("cancel alert 1");
        }
        
        private void ShowText(string text) {
            Toast.MakeText(this, text, ToastLength.Long).Show();
        }
	}
}
```