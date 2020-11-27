# BMI assignement

[This report is available here](https://github.com/UTBM-AGH-courses/agh-android-samples/wiki/BMI-report)


<p float="center">
  <img src="images/Screenshot_1606466813.png" width="300" />
  <img src="images/Screenshot_1606466819.png" width="300" /> 
</p>

## The conception

This game is based on a simple activity "BMIActivity" with some basics widgets : 

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_height="match_parent"
        android:layout_width="match_parent"
        android:orientation="vertical">

    <EditText .../>

    <EditText .../>

    <Button ... />

    <ImageView .../>

</LinearLayout>
```

The first *EditText* is where the user will input is mass \
The second *EditText* is where the user will input is height \
The *Button* will call the *computeBMI()* function \
The *ImageView* will display the picture according to the BMI score

### The *computeBMI()* function is built like this :

```kotlin
    fun computeBMI() {
        // Get the mass
        val mass = (mass_edit_text.text.toString()).toDouble()
        // Get the height
        val height = (height_edit_text.text.toString()).toDouble()

        // Compute the BMI
        val bmi = mass / height.pow(2)

        // Choose the right image according to the BMI
        val imageID = when {
            bmi < 18.5 -> R.drawable.underweight
            bmi >= 18.5 && bmi < 24.9 -> R.drawable.healthy
            bmi >= 25 && bmi < 29.9 -> R.drawable.overweight
            bmi >= 30 -> R.drawable.obesity
            else -> 0
        }
        // Display the image
        image_bmi.setImageResource(imageID)
    }
```
This function will get the mass and the height from the corresponding *EditText*, compute the BMI score and set the right picutre into the *ImageView*