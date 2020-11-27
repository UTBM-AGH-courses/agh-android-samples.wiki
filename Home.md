# How many fingers assignement

<p float="center">
  <img src="images/Screenshot_1605863839.png" width="300" />
  <img src="images/Screenshot_1605863845.png" width="300" /> 
</p>

## The rule

This game is simple. The user enter a number between 1 and 12 and press "PLAY". If he guessed the right number, the message "Yeah! You win! I'm showing..." appear, if not "No! You lost! I'm showing..." appear

## The conception

This game is based on a simple activity "HowManyFingersActivity" with some basics widgets : 

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_height="match_parent"
        android:layout_width="match_parent"
        android:orientation="vertical"
        android:background="@color/blue">

    <TextView .../>

    <EditText .../>

    <Button ... />

    <TextView .../>

    <LinearLayout ...>

        <ImageView .../>

        <ImageView .../>

    </LinearLayout>

</LinearLayout>
```

The first *TextView* contain the game rule's \
The *EditText* is where the user will input is number \
The *Button* will call the *play()* function \
The *TextView* will display the message if weither or not the player won \
The *LinearLayout* contains two *ImageView* to display the dices according to the number picked by the game

### The *play()* function is built like this :

```kotlin
    fun play() {
        // Get the number enter by the player
        val input = Integer.parseInt(edit_text_number.text.toString())
        // Pick a random number
        val random = (1..12).random()

        // Show the correct dices
        showDices(random)
        // Show the correct message
        showText(random, input)
    }
```
This function will just get the input of the user and pick a random number between 1 and 12

### Then the *showDices()* function is called

```kotlin
    private fun showDices(random: Int) {
        val image1ID = when {
            random == 1 -> R.drawable.dice1
            random == 2 -> R.drawable.dice2
            random == 3 -> R.drawable.dice3
            random == 4 -> R.drawable.dice4
            random == 5 -> R.drawable.dice5
            random == 6 -> R.drawable.dice6
            random >= 7 -> R.drawable.dice6
            else -> 0
        }

        val image2ID = when (random) {
            7 -> R.drawable.dice1
            8 -> R.drawable.dice2
            9 -> R.drawable.dice3
            10 -> R.drawable.dice4
            11 -> R.drawable.dice5
            12 -> R.drawable.dice6
            else -> 0
        }

        image1.setImageResource(image1ID)
        image2.setImageResource(image2ID)
    }
```
This function will pick the correct dice images to display the random number picked by the game. First, we have to get the *ImageView* by their IDs and then if the random number is > 6, two dices will be display. If not, the second *ImageView* image resource will be set to 0 (empty)

```kotlin
    private fun showText(random: Int, input: Int) {
        if (input == random) {
            result.text = "Yeah! You win! I'm showing $random"
            result.setTextColor(Color.GREEN)
        } else {
            result.text = "No! You lost! I'm showing $random"
            result.setTextColor(Color.RED)
        }
    }
```
To finish, the last function will just compare the input of the player and the random number. If they match, we display the win message, if not the loose message

