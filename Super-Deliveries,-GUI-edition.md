## Super Deliveries
Super Deliveries comes in two versions, one with an API and one for running exclusively in the terminal. This wiki page is for the version running solely in the terminal, and therefore it comes with a GUI.


![SP beginning](https://user-images.githubusercontent.com/99674687/201478450-b7041761-da14-4a33-91f2-3cbd205cda4e.png)

The program is pretty straightforward: At launch it connects to a database and loads all orders there, and each order gets a randomized delivery address.

The user can then define if there is a limiting factor, such as weight, for todays deliveries. If it is, the program uses a dynamic knapsack solution with the ability to return not only the total most valuable amount under this weight limit, but the orders where this amount comes from.
This enables us to select these orders and deliver them.

The program calculates the distance it would take to deliver them:
* One by one, going back and forth to the office
* Sorted after distance from the office
* Sorted after direction
* And finally using the program's own logic and the A* search algorithm. The logicis summarized after the final route is displayed, as can be seen below.



![SP final](https://user-images.githubusercontent.com/99674687/201478646-99ad7c86-9d85-4f3a-aa08-1b943c88dca2.png)

