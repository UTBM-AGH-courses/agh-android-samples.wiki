# Calculator assignement

[This report is available here](https://github.com/UTBM-AGH-courses/agh-android-samples/wiki/Calculator-report)


<p float="center">
  <img src="images/Screenshot_1607621065.png" width="300" /> 
  <img src="images/Screenshot_1607621072.png" width="300" />
</p>

## Conception

This game is based on a simple activity "CalculatorActivity" with some basics widgets : 

```xml

<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
        android:layout_height="match_parent"
        android:layout_width="match_parent"
        android:orientation="vertical">

    <TextView/>

    <GridLayout
            android:rowCount="5"
            android:columnCount="4">

        <Button "!"/>
        <Button "^"/>

        <GridLayout
                android:rowCount="2"
                android:columnCount="1">
            <Button "DEC"/>
            <Button "BIN"/>
        </GridLayout>

        <Button "x"/>
        <Button "1"/>
        <Button "2"/>
        <Button "3"/>
        <Button "/"/>
        <Button "4"/>
        <Button "5"/>
        <Button "6"/>
        <Button "-"/>
        <Button "7"/>
        <Button "8"/>
        <Button "9"/>
        <Button "+"/>
        <Button "CE"/>
        <Button "0"/>
        <Button "."/>
        <Button "="/>

    </GridLayout>

</LinearLayout>
```

The *TextView* display the input and the result of the computation \
The *GridLayout* contains 5 rows and 4 colums for all the buttons \
The *Button* for the num pad and the operators \

### The main function *computeCalculus()* looks like this :

```kotlin
fun computeCalculus(view: View) {
    val input = edit_text_input.text.toString()
    var result = 0.0
    var format = "%.1f"
    val calculusRegex = "([0-9]+\\.?[0-9]*)([x\\/\\-\\+\\^])([0-9]+\\.?[0-9]*)".toRegex()
    val factorialRegex = "([0-9]+\\.?[0-9]*)!".toRegex()
    if (calculusRegex.matches(input)) {
        val calculusResult = calculusRegex.find(input)
        val left = calculusResult!!.groupValues[1].toDouble()
        val right = calculusResult.groupValues[3].toDouble()
        result = when (calculusResult.groupValues[2]) {
            "+" -> left + right
            "-" -> left - right
            "x" -> left * right
            "/" -> left / right
            "^" -> recursivePower(left, right.toInt())
            else -> 0
        }.toDouble()
        format = "%.2f"
    } else if (factorialRegex.matches(input)) {
        val factorialResult = factorialRegex.find(input)
        val left = factorialResult!!.groupValues[1].toDouble()
        val factorial = recursiveFactorial(left)
        result = factorial
    }
    edit_text_input.text = String.format(Locale.US, format, result)
}
```

This method is called when the user press the "=" buttons. The main idea behind this is the use of regex to parse 
the user input. There are two of them :

The one with with an operator and two numbers *(+, -, x, /, ^)* : 
```kotlin
val calculusRegex = "([0-9]+\\.?[0-9]*)([x\\/\\-\\+\\^])([0-9]+\\.?[0-9]*)".toRegex()
```
This regex catches the left number, the operator and the right number. If there is a match, the two numbers are parse
into *Double* and associate according to the operator

The one for factorials *(!)* : 
```kotlin
val factorialRegex = "([0-9]+\\.?[0-9]*)!".toRegex()
```
This regex cataches the left number and verify that the calculus and with a "!". If there is a match, it computes the 
factorial of this number (here using the recursive method)

## Compute the power
### Iterative method
```kotlin
fun iterativePower(n: Double, p: Int): Double {
    var power = 1.0
    if (p == 0) {
        return 1.0
    }
    for (i in 1..p) {
        power *= n
    }
    return power
}
```
### Recursive method
```kotlin
fun recursivePower(n: Double, p: Int): Double {
    return if (p == 0) {
        1.0
    } else {
        return n * recursivePower(n, p - 1)
    }
}
```

## Compute the factorial
### Iterative method
```kotlin
fun iterativeFactorial(n: Double): Double {
    var factorial = 1.0
    for (i in 1..n.toInt()) {
        factorial *= i
    }
    return factorial
}
```
### Recursive method
```kotlin
fun recursiveFactorial(n: Double): Double {
    return if (n == 0.0) {
        1.0
    } else {
        return n * recursiveFactorial(n - 1)
    }
}
```

## Binary - Decimal
### Binary to decimal
```kotlin
fun binaryToDecimal(view: View) {
    val input = edit_text_input.text.toString()
    val binaryRegex = "([01]+)".toRegex()
    var result = 0.0
    if (binaryRegex.matches(input)) {
        for (i in input.length - 1 downTo 0) {
            val value = input[i].toString().toInt() * 2.0.pow((input.length - 1) - i)
            result += value
        }
        edit_text_input.text = result.toString()
    } else {
        edit_text_input.text = getString(R.string.error_string)
    }
}
```
In a first place, I check if the input look like a binary number (composed of only 1 and 0) thanks to a regex.
If there is a match, I get the decimal value of it

### Decimal to binary
```kotlin
fun decimalToBinary(view: View) {
    val input = edit_text_input.text.toString()
    val decimalRegex = "([0-9]+)".toRegex()
    if (decimalRegex.matches(input)) {
        var decNumber = input.toInt()
        var result = ""
        while (decNumber > 0) {
            val rem = decNumber % 2
            result += rem.toString()
            decNumber /= 2
        }
        edit_text_input.text = result.reversed()
    } else {
        edit_text_input.text = getString(R.string.error_string)
    }
}
```
In a first place, I check if the input look like an integer (without any coma) thanks to a regex.
If there is a match, I get the binary value of it