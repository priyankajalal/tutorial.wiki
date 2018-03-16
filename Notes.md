## # 1.Why Constructor?
A constructor is the means of creating an instance of your class by creating an object in memory and returning a reference to it.Constructor takes the name of it's class and have no return type.
# Example:
public Bicycle(int startCadence, int startSpeed, int startGear) {
    gear = startGear;
    cadence = startCadence;
    speed = startSpeed;
}
To create a new Bicycle object called myBike, a constructor is called by the new operator:

Bicycle myBike = new Bicycle(30, 0, 8);
new Bicycle(30, 0, 8) creates space in memory for the object and initializes its fields.

Although Bicycle only has one constructor, it could have others, including a no-argument constructor:

public Bicycle() { gear = 1; cadence = 10; speed = 0; }

Bicycle yourBike = new Bicycle(); invokes the no-argument constructor to create a new Bicycle object called yourBike.

## Advance User Interactions API
WebDriver reference variable alone is NOT sufficient to automate every user action.But Selenium WebDriver provides an Advanced User Interaction API (including Actions class) which facilitate keyboard and mouse actions.
# Available actions for Keyboard and Mouse Events
* ButtonReleaseAction – Releases pressed mouse button.
* ClickAction – clicks on an element similar to WebElement.click().
* ClickAndHoldAction – holds the left mouse button.
* ContextClickAction – similar to clicking on right button contextual menu
* DoubleClickAction– similar to double clicking.
* KeyDownAction – similar to holding modifier keys like tab, shift and control
* KeyUpAction – releases modifier keys.
* MoveMouseAction – similar to moving the mouse from current location to another.
* MoveToOffsetAction – moves the mouse from one location to another using x and y offset.
* SendKeysAction – similar to WebElement.sendKey() to send keys in form of sequence of characters.
Modifier key are --- (SHIFT,Keys.ALT or Keys.CONTROL)

## Fluent Wait
The fluent wait is used to tell the web driver to wait for a condition, as well as the frequency with which we want to check the condition before throwing an "ElementNotVisibleException" exception.

Frequency: Setting up a repeat cycle with the time frame to verify/check the condition at the regular interval of time.

Let's consider a scenario where an element is loaded at different intervals of time. The element might load within 10 seconds, 20 seconds or even more then that if we declare an explicit wait of 20 seconds. It will wait till the specified time before throwing an exception. In such scenarios, the fluent wait is the ideal wait to use as this will try to find the element at different frequency until it finds it or the final timer runs out.

Wait wait = new FluentWait(WebDriver reference)
.withTimeout(timeout, SECONDS)
.pollingEvery(timeout, SECONDS)
.ignoring(Exception.class);

## Difference between Implicit Wait Vs Explicit Wait
1.Implicit Wait time is applied to all the elements in the script.
 Explicit Wait time is applied only to those elements which are intended by us.
2.In Implicit Wait, we need not specify "ExpectedConditions" on the element to be located.
 In Explicit Wait, we need to specify "ExpectedConditions" on the element to be located.
3.Implicit Wait is recommended to use when the elements are located with the time frame specified in implicit wait.
 Explicit Wait is recommended to use when the elements are taking long time to load and also for verifying the property of 
 the element like(visibilityOfElementLocated, elementToBeClickable,elementToBeSelected).

## Difference between explicit wait and Fluent wait.
In Explicit wait, you can use some set of existing precondition to wait like:
Wait till element is not visible, wait till element is not clickable, Wait till presence of element located and so on.
In Fluent wait, you can customize the apply method and you can write your own conditions based on your requirement.

